# Instrument Control Software Development Playbook

This document summarizes a complete methodology for developing scientific instrument control software in Python, covering architecture design, UX principles, error-prevention mechanisms, AI-assisted development workflows, how to let an AI agent operate an instrument safely, and how to deploy to a shared, remotely used instrument PC. It is derived from two projects:

- **iFBEM** (electromigration nanogap fabrication): one source meter, millisecond-scale real-time feedback control;
- **iMSS** (gas-sensing measurement platform): a sensor with a proprietary protocol + mass flow controllers driven by an NI DAQ + a home-built Arduino selector valve; several devices in concert, shared by several people, run remotely and operated by AI agents.

The principles apply to all instrument control software — SMUs, lock-in amplifiers, temperature controllers, translation stages, spectrometers, gas/liquid flow systems, etc.

---

## 1. Architecture Design

### 1.1 Three-Layer Separation

All instrument control software should be divided into three strictly decoupled layers:

```
┌─────────────────────────────┐
│   UI / Visualization Layer   │  ← Display data, receive user input
│   (Web / Desktop / CLI)     │
├──────────── Queue ──────────┤  ← Data queue decoupling
│   Experiment Logic Layer     │  ← Combine atomic ops into experiment flow
│   (algorithm / procedure)   │
├─────────────────────────────┤
│   Instrument Driver Layer    │  ← Pure atomic instrument operations
│   (driver)                  │
└─────────────────────────────┘
```

The **instrument driver layer** wraps only the atomic operations the instrument itself can execute. It contains no experiment logic whatsoever. The rule of thumb: if a method only needs to send/receive instrument commands, it belongs in the driver; if it needs to make decisions based on measurement results, it belongs in the experiment logic layer.

Driver layer design guidelines:
- Each method corresponds to one instrument action (set voltage, read current, query status)
- Never combine multiple instrument operations into a single method (e.g., "sweep I-V" does not belong in the driver)
- Support multi-channel instruments via a channel parameter; never hard-code channel selection
- Support Context Manager (`with` statement); guarantee output off and connection released on exit
- Include an `emergency_off()` method that puts the device into its safe state as fast as possible (for an SMU: zero output → turn off; for other devices see 1.5)
- No data processing in the driver (no resistance calculation, no averaging, no decision-making)

Experiment logic layer design guidelines:
- Implements experiment workflows by calling driver atomic operations
- Runs in a separate thread/process; must not block the UI
- Communicates with the UI layer via Queues (data_queue for pushing data, control_queue for receiving commands)
- Executes the safety check chain after every measurement point
- Supports pause/resume/abort control

UI layer design guidelines:
- Fully decoupled from experiment logic; subscribes to data via queues or events
- Can be a web frontend, desktop GUI, or pure CLI — the experiment logic must not care about the UI's form
- If the UI crashes or disconnects, the experiment logic should continue running independently or shut down safely

### 1.2 Reusable Driver Design

The driver layer should be a standalone package (its own directory, its own `__init__.py`), with zero dependencies on the experiment code. Directory structure:

```
keithley2636b/        # Named after the instrument model
├── __init__.py       # Exports the main class
├── driver.py         # Main driver class
└── constants.py      # Python mappings for instrument constants
```

This allows the same driver to be reused across completely different experiment scripts — I-V sweeps, electromigration, constant-voltage stress, pulsed measurements, etc.

### 1.3 Communication Protocol Considerations

- Confirm which protocol the instrument uses (SCPI / TSP / vendor-proprietary) — never assume
- Obtain the instrument programming manual before writing the driver; never guess command syntax from memory. If the manual isn't available yet, mark every command written from memory with `# UNVERIFIED`, and write a verification script that sends each one to the real instrument and prints the reply, so a person can confirm it before the mark is removed
- Use PyVISA for VISA communication; supports GPIB/USB/LAN/Serial (choosing the backend: see 7.9)
- Validate the format of every `query()` response (see 7.2)
- Retry automatically only for pure read queries. Never retry commands that change the instrument's state (setpoints, output on/off, "move one step", triggering a pulse): the command may already have run, and resending runs it again. On an error, read the state back to find out whether it ran
- Set reasonable communication timeouts (typically 3–10 seconds)
- Never hard-code device addresses: COM port numbers, VISA resource names and DAQ device names can all change after a replug, a device swap or a reboot. Find devices by hardware identity (USB VID:PID, serial number, `*IDN?`), and at start-up compare the devices actually detected with the configuration; on a mismatch, fail with a clear message instead of connecting to the wrong device

### 1.4 Real-Time Feedback Control Pattern

Applicable to: electromigration FBEM, PID temperature control, constant-current electrodeposition, autofocus, adaptive sampling, and any experiment requiring a measure → decide → respond closed loop.

Generic control flow:

```
Initialize instrument and parameters
Measure initial baseline

while termination conditions not met and not user-aborted:
    Set stimulus (voltage / current / position / temperature)
    Wait (if settlement time needed)
    Measure response
    
    Execute safety check chain:
        Check the limit status the device reports
        Check the reading is plausible (open / short / disagrees with setpoint)
        Check absolute safety limits
        Check communication status
        Check user control commands
    
    Push data to queue
    
    Evaluate feedback criteria:
        If triggered → execute response action (zero / adjust / log)
    
    Evaluate termination criteria:
        If met → exit loop

Cleanup: safely shut down instrument output
Push final status
```

Feedback criteria design patterns:
- **Single threshold**: Simple but potentially noise-sensitive; suitable for high-SNR scenarios
- **Dual threshold** (recommended): Hard threshold triggers immediately (catches sudden jumps); soft threshold requires N consecutive confirmations (filters noise)
- **Adaptive threshold**: Dynamically adjusts as the experiment progresses — lenient early on, sensitive near the end

The safety check chain is an ordered checklist executed immediately after every measurement point. Any triggered check takes priority over feedback criteria:
1. Limit status reported by the device: SMU compliance, a temperature controller's over-temperature flag, an MFC alarm bit
2. Plausibility of the reading: in electrical measurements, open circuit (current below the noise floor) and short circuit (anomalously low resistance); in a gas line, a flow read-back far from its setpoint; on a stage, a position that disagrees with the command
3. Absolute safety limits: stimulus beyond the maximum (hard-coded, cannot be overridden by user parameters)
4. Communication timeout / error
5. User abort command

### 1.5 Safety Layers and Emergency Stop

The software check chain runs only after each measurement point. Between two points, or when the host hangs or crashes, it protects nothing. So safety comes in three layers, the lower the more dependable:

| Layer | When it acts | Examples |
|-------|--------------|----------|
| 1. The instrument's own limits | Always, including when the host is dead | SMU compliance and source limits, interlock, output-off mode; a temperature controller's over-temperature cut-off; an MFC's full scale |
| 2. Software check chain | After every measurement point | The chain in 1.4 |
| 3. Watchdog | When the host or the service stops responding | The service sends a heartbeat; home-built firmware returns to its safe state when no heartbeat arrives for N seconds; on instruments that run scripts (e.g. TSP), run the control loop itself on the instrument |

- Set layer 1 before every run, from this run's parameters rather than the instrument's defaults. The software limits may be stricter, but never use the software layer in place of it.
- The longer a run is unattended, remote or agent-driven, the less you can do without layer 3. Detecting leftover output at start-up (2.11) only helps after a restart; it does nothing about the hours when the service is hung with the output still on.

**Each device's safe state.** `emergency_off()` doesn't always mean "switch everything off": an SMU zeroes and turns its output off; a heater turns heating off; a gas line may switch to an inert purge rather than closing every valve. Write down each device's safe state. With several devices, also write down the shutdown order (e.g. stop the sample gas, then the heating), and let the service object (1.6) carry it out in that order.

**Implementing the emergency stop.** The emergency stop must be the fastest-responding path in the system. Two implementation approaches:

**Approach A: Via control queue.** The UI sends an abort command to control_queue; the measurement loop checks it on every iteration. Pros: thread-safe. Cons: maximum latency equals one measurement cycle. Suitable when cycle time is short (<100ms).

**Approach B: threading.Event + direct instrument access.** The UI sets an Event flag, and the emergency path shuts the instrument down without waiting for the current cycle to end. Note that a PyVISA session is not thread-safe: the measurement thread may be in the read phase of a `query()` when another thread writes, and the reads and writes interleave; and since the instrument executes commands in order, the inserted command waits for the current measurement anyway. So: route all instrument access through one lock; on the emergency path call `inst.clear()` first (VISA device clear: aborts the instrument's current operation and clears its buffers), then `emergency_off()`. Suitable when cycle time is long or the sample is sensitive.

Recommendation: start with Approach A; switch to Approach B if testing reveals unacceptable response latency. Either way, a software emergency stop is only layer 2; layer 1 is what really backs you up.

### 1.6 From "a Program" to "a Service": One Source of Truth

Three-layer separation is enough for "one instrument + one UI". As soon as any of the following applies, turn the experiment-logic layer into a long-running service process:

- there are several clients: a web UI, a command line, an AI agent;
- several devices must act in concert;
- the instrument is used remotely or by several people.

```
Browser ───── WebSocket ─┐                                  ┌─ Device A driver
                         ├─→ one command dispatch ─→ service ┼─ Device B driver
CLI / AI agent ── REST ──┘                                  └─ Device C driver
        ↑                                            │
        └────────── state / data broadcast ←─────────┘
```

Design points:

- The service owns every device connection and the measurement state; it is the single source of truth. No other program touches the devices directly.
- WebSocket and REST are just two transports over the same command-dispatch function, so both behave identically.
- Every command runs under a lock inside the service object, one at a time: two clients (say, a person and an agent) never race for the same device.
- Every state change is broadcast to all connected clients: a person in the web UI sees live what the agent did, and vice versa.
- Commands may block on device I/O; run them in a thread pool so the event loop stays responsive.
- A client disconnecting does not affect the measurement; on reconnect it receives the complete current state.
- Besides "is it measuring", expose "the complete recipe now running" (resolved parameters, programs, sample/channel names), so any client can confirm what is happening on the bench.

### 1.7 Never Stall the Acquisition Thread

With high-rate streaming acquisition (e.g. hundreds of frames per second over a USB virtual serial port), the receive thread must keep draining the device. If it stops for a few hundred milliseconds, the device's transmit buffer fills up; some devices then wedge and only a power cycle recovers them.

- The receive thread does one thing: parse the data and put ready-made messages on a queue. File writing, network broadcast and computation belong to other threads.
- At high rates, file writing goes to a dedicated writer thread. Never call `fsync` on the receive thread: it waits for the physical disk and can block for tens to hundreds of milliseconds. (A plain `flush()` only hands the data to the OS cache and is cheap.)
- Thread → asyncio: the receive thread only appends to a buffer, which the event loop drains in batches for broadcast (`call_soon_threadsafe` or a timer task). The receive thread itself never awaits and never does I/O.
- On Windows, have the service raise its own process priority at start-up rather than relying on someone setting it in Task Manager (lost on every restart).
- Diagnosing "random hangs": rule causes out one by one with controlled comparisons (with vs. without disk writes, with vs. without UI, one device vs. several). Look at the software first; don't jump to hardware or EMI explanations.

### 1.8 Integrating and Coordinating Different Kinds of Hardware

The hardware on one experimental platform usually comes from three kinds of sources, each integrated differently:

| Kind | Example | How to integrate |
|------|---------|------------------|
| Standard commercial | NI DAQ, SCPI instruments | Official libraries (nidaqmx, PyVISA); write the driver from the programming manual |
| Closed / proprietary | A sensor that only ships with the vendor's GUI | Even with a protocol document, verify it: operate the instrument with the vendor software while recording all traffic (serial monitor, USB capture) and compare byte by byte; keep the recording as a test fixture for offline replay tests |
| Home-built | Arduino + servos / relays | Define a simple line-based text protocol; keep firmware and host driver in the same repository and change them together |

Protocol advice for home-built devices:

- One command per line; every command gets a definite reply, sent only once the action is complete.
- On power-up, print a boot banner with a version number, so the host can confirm it reached the right device and a matching firmware. The host sends its first command only after reading the banner (many Arduinos reset when the port is opened; see 7.8).
- Provide a command that reports the full state (e.g. `?`), so the host can restore its view after a reconnect.
- Build a watchdog into the firmware: if no command (or dedicated heartbeat) arrives from the host for N seconds, return to the safe state, and report the timeout in the next reply (layer 3 in 1.5).

Coordinating several devices:

- Only the service object (1.6) orchestrates timing across devices; drivers never call each other.
- Prefer hardware timing to software timing: e.g. let the DAQ output a flow waveform on its own hardware clock, and have the software only start it and read it back. Accumulated `sleep` error becomes obvious over a multi-hour run.
- Record data from all devices against one time base (or keep each device's timestamps plus how they align); when saved to separate files, give the files matching names. Use a monotonic clock (`time.monotonic()` / `time.perf_counter()`) for intervals and alignment, since the system clock can be adjusted (NTP sync and the like) and jump; record one wall-clock start time per file as the anchor (see 2.10).
- A preset stores the whole recipe: acquisition settings + each device's program + channel/sample names, so one load reproduces the entire experiment.
- Every device gets a simulator (see 3.6).

---

## 2. Instrument Software UX Design Principles

This is the longest section of this document. Safety (1.4–1.5) decides whether accidents happen; UX decides whether the software is pleasant to use and whether operator mistakes slip through. Users of instrument software are researchers — they care about their experimental data and results, not the software itself. Good instrument software should minimize user actions, minimize user errors, and never lose data.

### 2.1 Design Direction

**Do not follow instrument industry UI conventions.** Software from LabVIEW, Keysight, NI, R&S, etc. is universally dated and excessively dense. Instead, take visual cues from modern web products (Linear, Notion, Vercel Dashboard): clean, restrained, generous whitespace, clear information hierarchy.

**Data visualization is the protagonist.** Users spend 80% of their time looking at charts. UI controls should quietly step aside. The chart area should always be larger than the control panel.

**Light or dark theme depends on the environment.** Well-lit labs → light theme. Dark rooms / optical experiments → dark theme. Ideally support both; at minimum, support the one matching the actual environment.

**Professional but not ugly.** Monospace fonts for numerical data (JetBrains Mono, IBM Plex Mono, SF Mono, etc.); sans-serif for UI text. Restrained color palette with accent colors reserved for status differentiation (blue / green / amber / red). No decorative gradients or animations.

### 2.2 Layout

#### Universal Layout Pattern: Sidebar + Content Area

Most instrument software follows a "set parameters + observe data" model, well served by a two-column layout with controls in the left sidebar and charts in the right content area:

```
┌──── Top Bar ────────────────────────────────────────────┐
│  App Name · Instrument ID                [Status Badge] │
├── Sidebar ───────┬── Content Area ──────────────────────┤
│                  │                                      │
│  Preset Selector │  Chart Area (largest area)           │
│                  │                                      │
│  Primary Params  │  ┌─────────┐ ┌─────────┐            │
│                  │  │ Chart 1 │ │ Chart 2 │            │
│  [Advanced ▸]    │  └─────────┘ └─────────┘            │
│                  │  ┌───────────────────────┐            │
│  Derived Info    │  │ Chart 3 (full width)  │            │
│                  │  └───────────────────────┘            │
│  [▶][⏸][⏹]       │                                      │
│                  │  Event Log                            │
│  Live Stats      │                                      │
│                  │  Post-processing / Analysis           │
└──────────────────┴──────────────────────────────────────┘
```

Layout principles:

**Top bar (always visible, sticky):**
- Left: App name + instrument model / address (lets users confirm which instrument is connected — critical when multiple instruments are in use)
- Right: Global status indicator (Idle / Running / Error) — the most frequently glanced-at information; must be in the easiest-to-reach position
- Height kept minimal (48–56px); don't waste vertical space

**Sidebar (fixed width, scrollable):**
- Width 280–320px; don't make it so wide it steals chart space
- Content priority from top to bottom: Preset selector → primary parameters → advanced parameters (collapsed) → derived information → control buttons → live status values
- Group parameters into cards, each with a title and visual marker (colored dot or icon) for quick category identification
- Control buttons (Start / Pause / Abort) placed after parameters and before status — following the natural flow of "configure → execute → observe"

**Content area (fills remaining space, scrollable):**
- Charts occupy the largest area; they are the visual center of the entire interface
- With multiple charts, consider information priority: the most important chart should be large and at the top; secondary charts can be smaller or lower
- Two equally important charts side by side → equal-width columns; one dominant chart → full width
- Event log goes below charts with a fixed max-height and scroll; it's auxiliary information and shouldn't crowd the charts
- Post-processing / analysis section (e.g., curve fitting) goes at the very bottom — only relevant after the experiment ends

#### Chart Layout Strategies

Choose the layout based on chart count and importance:

**1 core chart**: Full width, upper portion of the content area. Typical: simple real-time signal monitoring.

**2–3 equally important charts**: Two-column side by side, or one row of two + one full-width row. Typical: I-V curve + resistance evolution.

**1 core + several auxiliary**: Core chart full-width at top; auxiliary charts smaller below. Typical: main signal + multiple diagnostics.

**Dashboard mode (4+ charts)**: 2×2 or 3-column grid, each chart slightly shorter. Typical: multi-channel monitoring.

Principle: prefer scrolling to view more charts over compressing all charts into a single screen where nothing is legible. Every chart should have sufficient height (at least 200–250px) for data to be readable.

#### Status Information Placement

Live status values (current measurement, cycle count, elapsed time, etc.) can be placed two ways:

**Option A: Sidebar bottom.** Compact, doesn't steal chart space. Downside: may require scrolling in the sidebar. Best when there are few status values (3–5).

**Option B: In the top bar or a strip below it.** Always visible. Downside: consumes vertical space. Best when the status values are the user's primary concern and need constant visibility.

Generally recommend Option A, with the single most critical status item (e.g., state + cycle number) embedded in the top bar's status badge; the rest goes in the sidebar.

### 2.3 Color System

#### Principle: Semantic Color

Color in instrument software is not decoration — it is **information encoding**. Every color must have a clear semantic meaning, consistent across the entire application.

#### Four-Color Status System

The entire application needs only four semantic colors, plus neutral grays. The values below are based on Tailwind's default palette and are only a starting point: when the project or team already has a design system, it takes precedence, but the semantics and the contrast requirement stay.

| Semantic | Usage | Light Theme | Dark Theme |
|----------|-------|-------------|------------|
| **Blue** | Primary actions, selection, links, info | #2563eb | #3b82f6 |
| **Green** | Ready, success, normal, connected | #047857 | #10b981 |
| **Amber** | Running, warning, attention needed | #b45309 | #f59e0b |
| **Red** | Error, danger | #dc2626 | #ef4444 |

Every color used for text needs a contrast ratio of at least 4.5:1 against its background (WCAG AA). The common light-theme green #059669 and amber #d97706 reach only 3.8 and 3.2 on white, too faint for status text, so the table uses the next shade darker, #047857 and #b45309.

Each semantic color needs three variants:
- **Normal**: for text, icons, lines
- **Tinted background**: for badge fills, validation input backgrounds
- **Border**: for bordered elements with tinted backgrounds

```
Example with green:
  Light theme: normal #047857 / tinted bg #ecfdf5 / border #a7f3d0
  Dark theme:  normal #10b981 / tinted bg rgba(16,185,129,0.15) / border rgba(16,185,129,0.25)
```

#### Background Depth

Use 2–3 levels of background color to create depth and distinguish container hierarchy:

```
Light theme:
  Page base     #f8f9fb  (deepest gray-white)
  Cards/panels  #ffffff  (pure white, lifted from base)
  Inputs        #f5f6f8  (slightly deeper than white, inset feel)

Dark theme:
  Page base     #0a0e17  (deepest)
  Cards/panels  #1a2234  (slightly lighter, lifted)
  Inputs        #0d1321  (deeper than card, inset feel)
```

Never use pure black (#000) or pure white (#fff) as large-area backgrounds — the extreme contrast causes visual fatigue over extended viewing.

#### Text Hierarchy

Three levels of text color are sufficient — no more:

| Level | Usage | Light Theme | Dark Theme |
|-------|-------|-------------|------------|
| Primary | Headings, key values | #1a1d25 | #e2e8f0 |
| Secondary | Labels, descriptions, units | #5a6175 | #8b9fc5 |
| Muted | Placeholders, auxiliary info that doesn't affect a reading | #6b7084 | #7a8cad |

All three levels reach 4.5:1 on every background level. **Never use the muted color for units**: an SI prefix is a factor of 10³ on its own, and reading n for μ is a thousandfold error, so units get at least the secondary color (see 2.4).

#### Chart Color Strategies

Chart colors depend on the data's semantics. Three common patterns:

**Temporal evolution (same variable changing over time/cycles):** Use a single hue graduating from light to dark (old data transparent → new data vivid), or a hue gradient (blue → red for early → late). Users should immediately perceive the "time direction."

**Categorical comparison (different channels/signals/conditions):** Use semantically distinct hues — blue / red / green / orange, etc. Avoid hues that are too similar (e.g., blue and cyan); colorblind users cannot distinguish them. Pair with line styles (solid / dashed / dotted) for redundant encoding.

**Polarity / direction encoding:** Positive / negative polarity, rising / falling direction — use blue / red, the most intuitive mapping (physics convention). Pair with line styles (solid / dashed) for redundant differentiation.

Neutral chart elements (grid lines, tick labels, axis titles) should be very restrained:
- Grid lines use the faintest gray (light theme #f0f1f4, dark #1e2d45) — fainter than borders
- Tick text uses muted color
- Don't add heavy borders or shadows to charts — the data itself is the visual focus

#### Don'ts

- Don't use gradient backgrounds (except subtle button hover effects)
- Don't use large areas of highly saturated color
- Don't use more than 4 semantic colors (blue / green / amber / red covers all cases)
- Don't use color as the only information encoding — always pair with text / icons / line styles for redundancy (consider colorblind users and B&W printing)
- Don't use red for routine action buttons — red is reserved for "danger"
- Tell two kinds of "irreversible" apart: stopping the stimulus (Abort, emergency stop) is the safe direction for the sample and needs no confirmation — one click stops it; deleting or overwriting data is the destructive kind that needs confirming
- During a run, keep the Abort button in one fixed place and always visible (top bar or the sidebar's control area), never somewhere that needs scrolling. Don't rely on hover to reveal its styling: operating remotely from a phone or tablet, there is no hover. It can use a neutral outline when idle and turn solid red once a run starts

### 2.4 Typography

#### Dual Font System

Instrument software needs exactly two font families:

**Monospace — for all numerical data.** Recommendations: IBM Plex Mono, JetBrains Mono, SF Mono, Fira Code.

Use cases: parameter input fields, live numerical displays, chart tick labels, event logs, instrument addresses / model numbers, any numbers that need to align.

Key advantage of monospace: digit widths are fixed, so numerical values don't cause layout jitter when they update. "1.23" and "9.99" are exactly the same width.

**Sans-serif — for all UI text.** Recommendations: Outfit, DM Sans, Inter, Plus Jakarta Sans.

Use cases: button labels, card titles, parameter labels, description text, navigation.

#### Font Size Hierarchy

Keep it to 4–5 levels — no more:

| Role | Size | Font | Use Case |
|------|------|------|----------|
| Large value | 18–22px, Bold | Mono | Key numbers in live status cards |
| Body value | 12–14px, Regular/Medium | Mono | Input fields, chart ticks, logs |
| UI heading | 13–15px, SemiBold | Sans-serif | Card titles, chart titles |
| UI body | 12–13px, Regular | Sans-serif | Parameter labels, button text |
| Auxiliary | 10–11px, Medium | Either | Section headers (uppercase), subtitles |

A unit follows the value it belongs to: the same size or one step smaller, and no fainter than the secondary color.

#### Numerical Display Stability

Values updating rapidly must not cause UI jitter. How to prevent it:

- Reserve fixed width for numerical regions (set `min-width` based on maximum possible digit count)
- Use monospace font + right-align (or decimal-point align)
- Units follow the number and may be one size smaller, but no fainter than the secondary color (one wrong SI prefix is a factor of 10³)
- Never animate/transition numerical value changes — measurement data is real-time; animation makes it feel unreliable

### 2.5 Reducing Parameter Input

Instrument software universally requires many parameters. Each additional manually-entered parameter is another opportunity for error.

**Preset system.** Provide presets for common experiment configurations: selecting a preset auto-fills all parameters with reasonable defaults. Support saving custom presets (export to JSON) and importing. Place the preset selector at the very top of the parameter panel in the most prominent position. When the user modifies parameters after selecting a preset, mark the preset name with "(modified)."

**Parameter tiering.** Divide parameters into "primary" and "advanced." Primary parameters (3–5 that are most likely adjusted each experiment) are always visible; advanced parameters (those with reasonable defaults that rarely change) are collapsed under an "Advanced" section. Rule of thumb: if a parameter uses its default value 99% of the time, it's an advanced parameter.

**Smart defaults.** Every parameter should have a reasonable default — never leave fields blank. Default value priority: Preset > last experiment's value > literature reference > engineering judgment.

**Parameter coupling.** Some parameters are linked: changing one may affect the recommended range of another. For example, switching sample types means the compliance current's valid range changes entirely. The software should surface these relationships.

### 2.6 Preventing Parameter Errors

**Three-level real-time validation.**

| Level | Visual | Effect | Typical Scenarios |
|-------|--------|--------|-------------------|
| ❌ Error | Red border + red hint text | Blocks start | Value exceeds instrument physical limits, negative values, logical contradiction (step > max) |
| ⚠️ Warning | Amber border + amber hint | Allows start but requires confirmation | Unusually large/small values, potential sample damage, likely invalid experiment |
| ℹ️ Hint | Gray small text / tooltip | Informational only | Parameter meaning, typical ranges, literature reference values |

Validation must execute **in real time** as the user types (not deferred until Start is pressed), so the user immediately sees which parameter has an issue.

**Derived information display.** After parameters are entered, automatically compute and display useful derived values to help users quickly assess reasonableness:

Common derived values:
- Steps per sweep/measurement
- Estimated time per sweep
- Maximum power / current density
- Comparison with literature typical values

These update instantly as parameters change — no mental arithmetic required.

### 2.7 Pre-Flight Check Panel

Pressing Start should not immediately begin the experiment. Instead, display a confirmation panel that integrates three functions:

**(1) Parameter summary.** List 5–6 key parameters. Highlight any that differ from the preset default, so the user can instantly see "what did I change."

**(2) Connectivity self-test.** Automatically perform a quick check (apply a tiny stimulus, read the response) and display results in the panel:
- ✅ Instrument connected, model confirmed
- ✅ Sample detected, initial resistance = XXX Ω
- ❌ Open circuit — check probe/wire connections
- ⚠️ Anomalously low resistance (possible short circuit)

If the self-test fails, the Confirm button is disabled. Make the self-test stimulus amplitude a parameter: for sensitive samples (nanogaps, biological samples), even a "tiny" stimulus can matter and must be agreed in advance.

**(3) Experiment metadata.** Required fields: sample ID, brief description. Optional fields: operator name, environmental conditions. Cannot start without filling required fields. Metadata is saved alongside data files, ensuring traceability months later.

Only when all three checks pass can the user press Confirm to actually begin the experiment.

### 2.8 Numerical Display Formatting

Instrument data spans extreme dynamic ranges (current: A → pA, 12 orders of magnitude). Numerical display must adapt automatically.

**Always use engineering notation (SI prefixes); never display scientific notation (e-notation).** 4.27 kΩ, not 4270 Ω or 4.27e3 Ω. 1.20 nA, not 1.2e-9 A.

Formatting rules:
- Choose the SI prefix that places the number in the 1.00–999 range (p n μ m · k M G)
- Maintain 3–4 significant digits — no more, no less
- Monospace font, right-aligned; value changes must not cause layout jitter
- Half-space between number and unit
- Ratios / proportions display as percentages (5.0%, not 0.05)

**Formatting is for display only.** What goes into files, to the frontend and into analysis code is the raw value at full precision (in Python `repr(x)` or `format(x, ".17g")`). Never write the output of `f"{R:.3f}"` to a CSV: once the 3–4 displayed digits are in the data file, the rest is gone for good.

Input fields should accept multiple formats:
- Plain number: "0.1"
- SI-prefixed: "100m" (= 0.1); accept `u` in place of `μ`
- Scientific notation: "1e-1" (= 0.1)
- Percentage (for ratio parameters): "5%" (= 0.05)

SI prefixes are case-sensitive: `m` = 10⁻³, `M` = 10⁶, one Shift key apart. On blur, the input field auto-normalizes and echoes the parsed value with its unit (typing "1M" shows "1.00 MΩ"), so the user sees what the software understood.

**Chart axis ticks should also adapt.** Y-axis units switch as data range changes (Ω → kΩ → MΩ); axis titles update accordingly; tick labels stay concise.

### 2.9 Runtime Considerations

**Parameter protection.** During a run, split parameters into two categories:
- Immutable (require experiment restart to change): stimulus step size, channel, wiring mode, etc.
- Runtime-mutable: thresholds, termination criteria, and other judgment parameters

Immutable parameter inputs become read-only with a grayed-out background. Mutable ones remain editable; changes take effect immediately and are logged to the operation log.

**Safeguards for unattended operation.** Experiments can last minutes to hours; users won't watch continuously.

- Audio notification for critical events (compliance hit, experiment complete, abnormal stop) — a brief chime suffices
- Browser/window title dynamically updates status (e.g., "[Cycle 42] iFBEM" or "⚠️ Completed")
- Show `beforeunload` confirmation if the user tries to close the UI during a run
- UI disconnect must not stop the experiment; the backend runs independently, and reconnecting recovers state
- Visual escalation at critical stages (e.g., when approaching target, status indicators become more prominent)

**Operation log.** Beyond experimental data, record all user actions: when parameters were changed, when pause/resume was pressed, when the experiment was aborted. Store in the event log file for post-hoc investigation.

### 2.10 Data Safety

**Never lose data.** This is the non-negotiable baseline for instrument software.

- Tell `flush()` and `fsync()` apart. `flush()` hands the data to the operating system's cache: cheap, and enough that a crash of the program loses nothing, so flushing after every point is fine (for slow measurements it is the simplest safe choice). `fsync()` waits until the data is on the physical disk and can block for tens to hundreds of milliseconds: never call it per point or on an acquisition thread. Call it once when the file is closed (or every few seconds on the writer thread, if a power cut must not cost data). At high acquisition rates, do all file writing on a dedicated writer thread (see 1.7).
- Filenames include timestamps; never overwrite existing files. On a name collision: an interactive UI may auto-append a suffix; when called by a script or an agent, refuse and say why (see 4.3), and let the caller choose a new name or an explicit overwrite.
- When several people share one instrument, each person's data goes into their own folder (given as an absolute path), never into the data root or someone else's folder.
- Automatically save a complete parameter configuration (preset name, all parameter values, metadata) as a JSON file in the same directory as the data files, ensuring reproducibility.
- Data files should be split into three: raw data (every measurement point), sweep/cycle summary (one entry per sweep), event log (threshold triggers, compliance events, user actions).
- Write values at full precision (see 2.8), with units in the column names (e.g. `I_A`, `R_ohm`) or in the file header.
- Time: local time in file names is fine for people; in metadata and event logs use ISO 8601 with the UTC offset (e.g. `2026-12-08T16:21:05+09:00`), so remote use across time zones stays unambiguous. Time columns in the data hold relative seconds from a monotonic clock, plus the start time as the anchor (see 1.8).
- File format: during acquisition use an append-only format (CSV or a simple binary append), so the part already written stays readable after a crash; HDF5 without SWMR mode can corrupt the whole file if the writer dies mid-write. If you need HDF5/Parquet, convert after the run.

**Data-parameter binding.** Data file headers or companion JSON files contain the complete experiment parameters. Downstream analysis reads parameters automatically — never require the user to manually re-enter them. This prevents the "analyzed with wrong parameters" error.

### 2.11 Crash Recovery

- On program startup, detect instrument output state; if output is still on (leftover from a previous crash), safely shut down and alert the user
- Automatic reconnection on communication loss; only report an error and safely shut down after N failed retries
- Periodically save checkpoints (current cycle, baseline values, state); on recovery, offer the choice to continue or restart

---

## 3. AI-Assisted Instrument Software Development Workflow

### 3.1 Overall Process: claude.ai Designs, Claude Code Builds

**Work out where you are first.** What splits the work is not whether you can run code but whether you can reach the project repository and the instrument. In Claude Code you can read and write the project repository, run the project's code, and test on the computer wired to the instrument. In claude.ai (web chat) you have the conversation, uploaded files and Project attachments, and you can run code in a sandbox and make the HTML prototype an artifact directly, but you cannot reach the project repository or the instrument. A project moves between the two:

| Step | Where | What comes out |
|---|---|---|
| 1. Discuss the architecture; gather papers, instrument manuals, protocol documents, existing scripts | claude.ai | Decisions: hardware configuration, sample parameters, algorithm, safety conditions |
| 2. Write the documents | claude.ai | Spec (3.2), CLAUDE.md (3.3), development checklist |
| 3. Build the backend module by module from the Spec (3.4) | Claude Code | Drivers, simulators, logic, storage, service, tests |
| 4. Meanwhile, polish the frontend (3.5) | claude.ai (+ Claude Design) | Design brief + HTML prototype with mock data (can be an artifact) |
| 5. Implement the frontend from the prototype and integrate it | Claude Code | A working UI wired to the service |
| 6. Test communication and safety on the real instrument | Claude Code + a person | Drivers confirmed on hardware |

**In claude.ai:**
- Produce documents and prototypes, not production code. Short code run in the sandbox to check an algorithm, a data format or a derived value is fine, but it is not a deliverable.
- Write each document as a file ready to drop into the repo, and say where it goes (`CLAUDE.md`, `docs/spec.md`, `docs/design-brief.md`, `prototype/index.html`).
- The prototype's mock data follows the Spec's data and message formats, so wiring it to the real service changes no field names.
- When a decision changes, update the Spec, not only the conversation: Claude Code reads the files, not the chat.

**In Claude Code:**
- Start from CLAUDE.md, the Spec and the manuals; check that they exist before writing code.
- Do not redesign the architecture on your own. If the Spec is wrong or incomplete, stop, explain, and propose the change for the user to approve.
- Keep the Spec in step with the code.
- When the frontend work in claude.ai needs the backend as it now is, write a short handover (endpoints, message formats, state fields) for the user to take back.

With only one of the two, run the whole flow there, in the same order.

### 3.2 Writing the Project Spec

The Spec is the central document of the entire development process. Its quality directly determines code quality. It should contain:

- **File structure**: responsibilities of each file
- **Class/function interfaces**: method signatures + docstring descriptions, not implementations
- **Algorithm pseudocode**: complete control flow including all branches and safety checks
- **Data formats**: concrete field definitions for CSV/JSON files
- **Instrument command reference**: syntax examples for key commands (but note "defer to the manual for accuracy")
- **Parameter definitions**: meaning, units, valid range, and default value for every parameter

### 3.3 The Role of CLAUDE.md

- Points to the Spec file and instrument manual locations
- Lists the development-order checklist (check off as completed)
- States critical technical constraints (e.g., "2636B uses TSP, not SCPI")
- Kept brief; detailed content lives in the Spec

### 3.4 Module Development Order

Recommended order (from independent to dependent):

1. Instrument driver (can be tested independently for communication)
2. Configuration / parameters (simple dataclass + validation + presets)
3. Safety checks (pure logic functions)
4. Core algorithm (test with MockDriver first to verify logic correctness)
5. Data storage
6. Data analysis / post-processing
7. Backend server (if using a web architecture)
8. Frontend UI
9. Integration entry point

Test each module independently before proceeding to the next. The driver layer must be manually tested on real instrument hardware — never rely solely on AI running mocks. Whenever a device driver is finished, write its simulator alongside it (see 3.6).

Tests come in two kinds:
- **Simulator tests** need no instrument; Claude Code can run them after every change.
- **Hardware tests** are kept apart by a marker (e.g. `pytest -m hardware`) and run by a person on the computer wired to the instrument. Write a hardware smoke script for each device: connect, identify, read once, set a small safe value and read it back, trigger `emergency_off()` once, and print a report. The person runs it and hands the report to Claude Code. That turns "drivers must be tested on real hardware" from a reminder into a step that repeats after every driver change.

### 3.5 Frontend Development Strategy

This runs in claude.ai while Claude Code builds the backend (3.1); only the last step happens in Claude Code.

- First, have AI generate a design brief (color system, typography, layout, component specs, interaction details)
- Then have AI generate an HTML prototype with mock data
- Use Claude Design / design tools to refine visual details
- Finally, hand the approved design to Claude Code for implementation as a working interactive frontend

Both the design brief and the HTML prototype are essential: the brief describes intent and rules; the prototype shows the visual result.

### 3.6 A "Fake Instrument" for Every Device

- Write a simulator for every device, with the same interface as the real driver; one server flag (e.g. `--mock`) runs the whole stack on simulators, with exactly the same message format as on real hardware.
- Uses: frontend development, automated tests, demos, and letting an AI agent practise — none of which ties up the real instrument or can break anything.
- The simulator's data may be synthetic, but its state machine must be real: connect/disconnect, start/stop, error flags, refusing invalid requests.
- Document how the simulator differs from the real device and how to tell which one you are talking to (e.g. the version endpoint returns `mock: true`), so simulator behaviour is never mistaken for the instrument's.
- For proprietary-protocol devices, use traffic recorded on the real device for replay tests (see 1.8): the parser must decode it exactly, and every change must pass this first.

### 3.7 Develop While Using: Write the Lessons Back

Once the software is in use, development and use alternate.

- When use exposes a problem, fix it and write down *why*: in code comments and docs; in the agent's operating skill (see 4.6); in the development skill if it concerns how the code is changed (see 3.8); and — if it is general — back into this playbook.
- Every fix gets a test, to prevent regressions.
- CLAUDE.md describes the current state only. A CLAUDE.md written during early development tends to go stale quickly, and stale guidance is worse than none: rewrite or delete it promptly, and move what stays true into the skill or the docs. Update the places that point to CLAUDE.md too (the README, for one), so they don't point to a file that no longer exists.

### 3.8 Write a Development Skill for the Project

The operating skill in 4.6 is for "an agent using the instrument"; a development skill is for "Claude Code changing this project". Once a project settles, the mistakes come from the change procedures that recur, have many steps, and don't fail right away when a step is missed.

A project's guidance for AI comes in three layers:

| | Who reads it | Contents | Where it lives |
|---|---|---|---|
| CLAUDE.md | Claude Code, every time it enters the repo | Project map, hard constraints (e.g. "2636B uses TSP"), where the real device disagrees with the manual, current state | Repo root |
| Development skill | Claude Code while changing this project | Checklists for adding a device, adding an endpoint, releasing, chasing hangs | `.claude/skills/<project>-dev/` in the repo |
| Operating skill | Agents using the instrument | State checks, command cheat sheet, recovery rules (4.6) | `skills/<name>/` in the repo, released with the software |

CLAUDE.md is loaded every time, so it holds only the facts needed every time; the development skill loads on demand, so it can spell a procedure out in full. Point to the development skill from CLAUDE.md in one line.

**When to write it.** When the same procedure comes up for the second or third time, or after one "a step was missed" incident. Not early in the project: the procedures haven't settled yet, and what you write goes stale fast (see 3.7).

**What goes in.** One checklist per procedure, listing in order every place to change and how to confirm it's done. Typical procedures:

- **Adding a device**: driver → simulator (same state machine as the real device, 3.6) → replay fixtures for a proprietary protocol (1.8) → configuration and hardware identity → safe state and shutdown order (1.5) → hardware smoke script (3.4) → operating skill and site rules.
- **Adding a command or endpoint**: command dispatch (shared by WebSocket and REST, 1.6) → service guardrails and the operation log (4.3, 4.4) → the CLI's JSON output → new capabilities that need detecting go into `version`'s `features` (4.1) → every document that describes the endpoint → the operating skill's cheat sheet and references → tests.
- **Releasing**: bump the version (single source) → build (rebuild the CLI's exe after changing the CLI, or the install script leaves the stale exe out) → package → deploy (5.2) → confirm the software and skill versions on the remote PC.
- **Chasing "random hangs"** (1.7): the steps of the controlled comparisons, and the causes already ruled out with their evidence, so nobody starts from scratch each time.

Two rules:

- Every procedure that changes outward behavior (a new command, a new device, a new kind of error) has an "update the operating skill" item in its checklist. Two skills drifting apart is exactly where 4.6's "same version" breaks down.
- Don't write the same interface description in several places (the operating skill's references, the repo docs, a README generated at packaging). Where one copy isn't achievable, list every copy's location in the development skill and update them all when the interface changes.

---

## 4. Letting an AI Agent Operate the Instrument

Once there is a service interface (1.6), an AI agent can operate the instrument like a lab member: start runs, monitor them, read data, analyse it and decide what to do next. But mistakes on a real instrument are costly (samples, gas lines, someone else's run), so the interface must be designed for callers that are not people.

### 4.1 Output Conventions for the Command-Line Tool

- Each command prints exactly one JSON document on stdout (pure ASCII when piped); notes and progress go to stderr. An agent can parse the output directly, unpolluted by messages.
- Every reply has an `ok` field. `ok: false` means **this command was refused**, with the reason in `error`; it does not mean the device is disconnected. Only `connected` in the status reply says that.
- Mark replies that timed out (e.g. `timed_out: true`): the command may well have succeeded, so check the state instead of resending.
- Better still, make resending itself safe: the client generates a request ID for every state-changing command; the service remembers the IDs it has recently executed and, on a repeated ID, returns the earlier result instead of running the command again.
- Let an environment variable select the server, and say on stderr which server is in use (a local simulator or the real instrument remotely). Default to the local simulator; state-changing commands against the real instrument need an explicit flag (e.g. `--live`) or environment variable. Every reply carries a `mock` field. That way an agent practising or testing can't operate the real instrument by accident.
- Also document the REST API, so an agent can call it directly when the CLI is unavailable.
- Make new capabilities detectable: `version` returns a `features` list (e.g. `dry_run`), and the CLI checks it before sending; if the server lacks the feature, the CLI refuses and says why. Older servers ignore fields they don't know: a server that doesn't know `dry_run` treats a dry run as a real start.

### 4.2 Endpoints Built for Agents

| Endpoint | Purpose |
|----------|---------|
| `version` | Software version, and whether this is a simulator |
| `status` | Connected, measuring, error flags |
| `active` | The complete recipe now running, not just "measuring" |
| `peek` | Snapshot of the latest frame: per-channel readings, elapsed time, seconds since the last frame (is data still flowing?) |
| `start --dry-run` | Runs exactly the checks a real start runs and returns duration, file name and warnings, without touching the devices. Distinguishes "the request itself is wrong" from "it can't start right now" (e.g. someone else is measuring) |
| `wait` | Blocks until the measurement or job queue ends, then prints one summary: outcome, files written, the last device events. Exit codes distinguish normal end, link lost and timeout. Run in the background, it replaces polling |
| `activity` | The operation log (see 4.4) |

### 4.3 Guardrails Live in the Service

- Refuse out-of-range values; never silently clip them or substitute the "nearest valid value". Changing a parameter changes the experiment, and that decision belongs to a person.
- Refuse a file-name collision; never rename automatically. Overwriting needs an explicit flag.
- While a measurement runs, lock the operations that would alter it: rewriting a device program, switching the sample channel, disconnecting a device.
- Validate programs and recipes in the service, and also ship an offline validator (total duration, limit checks). Before any long unattended run: validate offline, then dry-run.
- These rules apply equally to the web UI and to agents. Put guardrails in the service, not only in the agent's prompt.

### 4.4 Traceability

- One operation log: every command (source — web UI or REST — who sent it (see 5.3), parameters, success or refusal) and every device event (connect, start, end, error) on a single timeline, persisted to a file. When something unexpected happens, read it first.
- Every measurement writes a metadata file by default (configuration, device programs, sample/channel names, operator, run summary), named after the data file and stored next to it.

### 4.5 Long Jobs Belong on the Server

- Run batches through a server-side job queue: each job carries its own device programs and duration, and the server runs them in order. Allow appending jobs and removing jobs that have not started while the queue runs.
- Don't chain runs with a client-side script that "waits for one to end, then starts the next": when the client drops, is killed or is started twice, it races the server to start a measurement.

### 4.6 Write an Operating Skill for the Agent

Write an agent-facing skill for the instrument. In practice, an operating skill that works well is organized like this (loaded on demand; the body holds only what every session needs):

| Location | Contents |
|----------|----------|
| `SKILL.md` | Find the tools and check the state (always first) → command cheat sheet → the typical flow (write a program → validate offline → dry run → start → confirm it really started → `wait` in the background) → what to use for monitoring and what never to do → where the data goes → rules the instrument enforces and what each error means → recovery rules → etiquette on a shared instrument |
| `references/` | Program/recipe formats (read before writing any program), the full REST API (for when the CLI is unavailable or a field isn't printed) |
| `scripts/` | Offline validator (run time, limit checks), the CLI itself |

Key points:

- **The skill carries its own CLI.** Copy the stdlib-only CLI into the skill's `scripts/`, plus a single-file exe for PCs without Python. The installed skill is then self-contained, its commands and documentation always the same version, and it can drive a remote server from another PC. Leave the exe out when it is older than the CLI source: an agent would trust it, and a stale exe lacks the newest commands. Say in the skill how to fall back to REST when an older CLI is in use (argparse says "invalid choice").
- **Spell out how the simulator differs from the real device**: what it doesn't execute, which readings are synthetic. Otherwise an agent takes an expected oddity on the simulator for a fault, or takes "works on the simulator" to mean it works on the instrument.
- **Say which instrument a command will move.** When the server address comes from an environment variable, it usually points at a real instrument in another room, possibly in use by someone you can't see.
- **Name the harmless-looking actions that hurt an experiment.** For example, reading the data file that is being written during a run once wedged the device's USB link until a power cycle. Unless this is written down, an agent assumes "just reading it" is risk-free.
- **Monitor with `wait`, not polling**: run `wait` in the background and the agent gets a summary when the run ends; for a progress check mid-run, one `peek` is enough.
- **Put in the description what users actually say**, in the languages they say it, including requests that only name the software or the device and never say "skill". Otherwise an agent won't think to load it.

Release and installation:

- Keep the skill's source in the software repository (e.g. `skills/<name>/`), changed and committed together with the code.
- An install script copies the skill, together with the latest CLI, into the agent's skills directory. Since it deletes the destination first, have it refuse any destination that isn't the skill's own folder name.
- Put the skill in the release bundle; the deploy script (5.2) installs it after the software is deployed and has passed the version check, so agents on the remote PC run the same version as the app. A failed skill install is reported, not rolled back: the software has already been verified.

Spell out recovery rules:
  1. Read `error` first. A refused request gets the same refusal on every retry; change the request or the state it names.
  2. Reconnect only when the status says the link is down, and only the device that dropped.
  3. Never operate one device to "fix" another (e.g. toggling valves over a sensor problem interrupts gas flow to the sample).
  4. Never put a recovery sequence in a retry loop: try once; if it doesn't clear, stop and report `error`, the status and the operation log.
- Real incidents written into the skill, with the date and the consequence (e.g. "one day a client-side script raced the server's job queue to start a run, and a run was lost"), work better than abstract rules: the agent can see why a rule exists, and is less likely to argue its way around it.

### 4.7 Several People, One Instrument

Put site rules on the instrument PC (e.g. that machine's CLAUDE.md), which every agent working on that PC, or connecting to it remotely, must follow:

- Data ownership: one data folder per person, given as an absolute path; never write into, move or delete other people's files; when unsure whose data a run is, ask.
- If a measurement or job queue is running, report who is running what; don't stop, restart or change anything. Even if someone else's run looks abnormal, handling it is the job of the service's safety layers (1.5); the agent reports it to a person and does not stop other people's runs, unless the site rules explicitly allow it.
- What is specific to this PC: how the software starts, which device is on which port, the order in which to troubleshoot.

### 4.8 Letting the Agent Make Experimental Decisions

- One experimental loop: design → offline validation + dry run → run → `wait` → analyse → decide the next step.
- Authorize in advance with explicit rules, e.g. "if a channel has not reached steady state within the exposure window (fitted t95 longer than the window), extend the exposure to t95 and rerun without asking". Anything not authorized (changing samples or concentrations, touching other people's data) must be asked first.
- Every autonomous decision leaves a note: the evidence (data and criterion), what changed, whether the result now passes — for a person to review.
- Schedule a routine control sample (e.g. first in every batch) and have the agent compare it with history automatically, to confirm the instrument has not changed before interpreting sample data.

---

## 5. Deployment and Remote Operation

### 5.1 Packaging and Start-Up

- Package as an executable (e.g. PyInstaller) with a small launcher window, so PCs without Python can run it. Driver runtimes such as NI-VISA and NI-DAQmx still have to be installed separately on the instrument PC; put their versions in the deployment notes.
- On instrument PCs prefer onedir (one folder) to onefile (a single exe): onefile unpacks to a temporary folder on every start, starts slowly, and is more often flagged and blocked by institutional antivirus. When it is blocked, ask IT to allow-list it; don't have users switch their antivirus off.
- Keep the version number in one place (e.g. a VERSION file) and stamp it into the app and the frontend at build time.
- On an unattended instrument PC, start the service at logon with a scheduled task. If the port is already taken, don't start a second instance.

### 5.2 Updating Safely

A deploy script should:

- refuse to update while a measurement or job queue is running;
- back up the current version first, confirm through the version endpoint that the new version is running, and roll back automatically on failure;
- replace program files only, never data, presets or user files;
- install the agent skill that matches the new version (see 4.6).

### 5.3 Remote Access

- Use an overlay network such as Tailscale (mesh VPN) to put the instrument PC and its users' computers on one private network, without changing the institutional network or opening ports.
- Let the service listen on 127.0.0.1 only and expose it to the private network alone, e.g. with `tailscale serve`.
- A private network is not a permission: by default every device on the tailnet can reach the port, and so can control the instrument. Restrict who and which devices can reach it with Tailscale ACLs. Requests forwarded by `tailscale serve` carry the requester's identity headers (`Tailscale-User-Login`, `Tailscale-User-Name`); write them into the operation log (4.4), so with shared use you know who sent each command. The headers can be trusted only while the service listens on localhost alone (otherwise someone could bypass serve, connect to the port directly and forge them); requests from tagged devices (e.g. a computer dedicated to running agents) carry no identity headers, so log those by device name.
- Share the data folder read-only with the analysis computers; maintain the PC over SSH with key login.
- Keep an unattended instrument PC from sleeping or restarting on its own: disable sleep/hibernate and USB power saving, and pause automatic OS updates during long campaigns.
- Troubleshoot remotely in order, each step once: is the network reachable → is the service process there → does the API answer. If the process is there but the API doesn't answer, don't just kill it: someone may be measuring.

---

## 6. Technical Checklist

Quick reference checklist for instrument control software development:

### Communication Layer
- [ ] Confirm communication protocol (SCPI / TSP / other)
- [ ] Obtain instrument programming manual; without it, mark commands written from memory `UNVERIFIED` and add a verification script
- [ ] Implement connect / disconnect / reset / identify
- [ ] Implement emergency_off (into that device's safe state)
- [ ] Communication timeouts; retry pure read queries only, read state back after a failed write
- [ ] Implement error queue query
- [ ] Context Manager support (`with` statement for safe exit)
- [ ] All instrument access through one lock (when multithreaded)

### Safety
- [ ] Layer 1: before each run, set the instrument's own limits (compliance, source limit, interlock, …) from this run's parameters
- [ ] Layer 2: software check chain (device limit status / plausibility / absolute limits / communication / user abort)
- [ ] Layer 3: watchdog (service heartbeat; home-built firmware returns to its safe state on timeout)
- [ ] Each device's safe state and the multi-device shutdown order written down
- [ ] Emergency stop acts on one click, no confirmation
- [ ] Handle instrument output state on program crash
- [ ] Detect leftover output state on startup

### Data
- [ ] `flush()` after every point (cheap, OS cache only); `fsync()` only at close or periodically on the writer thread, never per point or on an acquisition thread
- [ ] Full precision on disk; units in column names or the file header
- [ ] Filenames include timestamps, never overwrite
- [ ] Times in metadata carry the UTC offset; data columns use a monotonic clock plus an anchor
- [ ] Append-only format during acquisition; convert to HDF5/Parquet after the run if needed
- [ ] Parameter config saved alongside data files
- [ ] Metadata (sample ID, description) embedded in data files
- [ ] Separate files for raw data / cycle summary / event log
- [ ] Hardware smoke tests (`pytest -m hardware`) kept apart from simulator tests

### UX
- [ ] Preset system (built-in + custom + import/export)
- [ ] Parameter tiering (primary visible / advanced collapsed)
- [ ] Three-level real-time validation (error / warning / hint)
- [ ] Derived information computed in real-time
- [ ] Pre-flight check panel (parameter summary + self-test + metadata)
- [ ] Engineering notation display (SI prefixes, 3–4 significant digits)
- [ ] Flexible numerical input parsing (SI prefix, percentage, scientific notation), parsed value echoed with its unit on blur
- [ ] Text contrast ≥ 4.5:1; units never in the muted color
- [ ] Abort fixed and visible during a run, never hover-dependent
- [ ] Runtime parameter protection (read-only vs. mutable)
- [ ] Critical event notifications (audio / title / push)
- [ ] UI disconnect doesn't stop experiment
- [ ] Operation logging

### Multiple Devices & Service
- [ ] Long-running service as the single source of truth; commands serialized under a lock
- [ ] Web UI (WebSocket) and CLI/agent (REST) share one command dispatch
- [ ] State changes broadcast to all clients
- [ ] Receive thread only parses and enqueues; disk writes on a separate thread
- [ ] Devices found by hardware identity and checked against the configuration at start-up
- [ ] Hardware timing wherever possible
- [ ] A simulator for every device; one flag switches the whole stack to simulation

### Agent Interface
- [ ] One JSON document on stdout; `ok: false` = refused, not disconnected
- [ ] State-changing commands carry a request ID, so resending is safe
- [ ] Simulator by default; writes to the real instrument need an explicit `--live`
- [ ] Dry run
- [ ] `wait`: block until the end and print a summary
- [ ] `peek` / `active` snapshots
- [ ] Refuse out-of-range values (no clipping); refuse name collisions (no renaming)
- [ ] Lock critical operations during a measurement
- [ ] One operation log (with source and sender) + a metadata file per measurement
- [ ] Server-side job queue (append/remove while running)
- [ ] New capabilities detectable (`features` in `version`); the CLI checks before sending
- [ ] Operating skill released with the software (including recovery rules), carrying its own CLI, installed on deploy
- [ ] Project development skill: checklists for adding devices/endpoints and releasing, each with "update the operating skill"
- [ ] Site rules for shared use

### Deployment & Remote
- [ ] Executable (onedir preferred) + auto-start; driver runtime versions in the deployment notes
- [ ] Deploy script: refuse while busy, back up, roll back
- [ ] Service listens locally, exposed only over the private network
- [ ] Tailscale ACLs restrict access; identity headers written to the operation log
- [ ] Data shared read-only
- [ ] No sleep, no automatic restarts

---

## 7. Common Pitfalls & Debugging Notes

Real bugs encountered repeatedly during instrument control software development, organized by category.

### 7.1 Special Float Values (inf / nan / -0.0)

Instrument measurements frequently produce special float values: open-circuit resistance = `float('inf')` (voltage ÷ zero current), possible `nan` from short circuits, negative zero `-0.0`, etc. These work fine within Python arithmetic but cause cascading issues during serialization and transmission.

**JSON serialization.** `json.dumps(float('inf'))` outputs `Infinity` by default — this is not valid JSON, and `JSON.parse()` on the frontend will throw. `float('nan')` similarly outputs `NaN`.

```python
# ❌ Will break
json.dumps({"R": float('inf')})  # Outputs '{"R": Infinity}' — non-standard JSON

# ❌ A custom JSONEncoder.default() does not help
class SafeJSONEncoder(json.JSONEncoder):
    def default(self, obj):  # only called for types json doesn't know;
        ...                  # it knows float, so inf/nan never reach default()
json.dumps({"R": float('inf')}, cls=SafeJSONEncoder)  # still '{"R": Infinity}'

# ✅ Sanitize recursively + allow_nan=False
import json, math

def sanitize(obj):
    """Replace inf/nan with None, including inside nested dicts, lists and tuples"""
    if isinstance(obj, float):
        return obj if math.isfinite(obj) else None
    if isinstance(obj, dict):
        return {k: sanitize(v) for k, v in obj.items()}
    if isinstance(obj, (list, tuple)):
        return [sanitize(v) for v in obj]
    return obj

def to_json(obj):
    # allow_nan=False: any inf/nan that slips through raises ValueError
    # instead of silently producing invalid JSON
    return json.dumps(sanitize(obj), allow_nan=False)
```

Convert numpy data to Python types first: `.tolist()` for arrays, `.item()` for scalars. `np.float64` subclasses `float` and is handled above; `np.float32` and `np.int64` don't, and `json.dumps` raises `TypeError` on them.

Replacing with `None` loses the difference between "open circuit" and "bad data", so pair it with the root-cause solution below: record the reason in a separate flag field.

**WebSocket push.** If using FastAPI's WebSocket to send JSON, it typically calls `json.dumps` internally. Data must be sanitized before pushing; otherwise the frontend receives invalid JSON and the connection drops.

**CSV writing.** Python's `csv.writer` writes `float('inf')` as the string `"inf"`. Reading it back with `float("inf")` correctly parses to `inf`, so the CSV layer is mostly fine — but note that Excel and other tools may not recognize `inf`.

**Root-cause solution.** Handle special values at the data source:

```python
# Defend at the point of resistance calculation
I, V = smu.measure_iv()
if abs(I) < config.noise_floor_current:
    R = float('inf')  # Explicitly mark as open circuit
    data["open_circuit"] = True
else:
    R = abs(V / I)
    data["open_circuit"] = False
```

Then handle `inf`/`nan` uniformly in the serialization layer, rather than scattering handling logic across every consumer of the data.

### 7.2 Instrument Response Parsing

Instrument response strings frequently deviate from expectations:

```python
# Keithley 2636B's measure.iv() returns tab-separated values
result = inst.query("print(smua.measure.iv())")
# Expected: "1.234e-03\t5.000e-01"
# Actual might be: "1.234e-03\t5.000e-01\n"  (trailing newline)
# Or: "1.234e-03  5.000e-01"  (multiple spaces)
# Or: "+1.234000E-03\t+5.000000E-01"  (different precision format)

# ❌ Fragile parsing
I, V = result.split('\t')  # Breaks if not tab-separated

# ✅ Robust parsing
parts = result.strip().split()  # Split on any whitespace, strip edges
I, V = float(parts[0]), float(parts[1])
```

**Boolean returns.** Querying compliance status returns different formats across instruments:

```python
# Might return "true", "false", "1", "0", "1.0", "0.0"
result = inst.query("print(smua.source.compliance)")

# ❌ 
is_compliance = result == "true"  # Misses "1.0"

# ✅ 
is_compliance = result.strip().lower() in ("true", "1", "1.0")
```

### 7.3 Inter-Thread Data Races

When the measurement thread and UI thread (or WebSocket handler) share data:

```python
# ❌ Directly sharing mutable objects
class Experiment:
    def __init__(self):
        self.current_data = {}  # Measurement thread writes, UI thread reads
    
    def measure_loop(self):
        self.current_data["R"] = new_R  # Write
    
    def get_status(self):
        return self.current_data  # Read — may see an inconsistent state: R from the new point, V from the previous one

# ✅ Pass immutable copies via Queue
data_queue.put({"R": new_R, "V": V, "I": I, "t": t})  # New dict each time
```

`queue.Queue` is thread-safe, but be careful not to pass references to mutable objects through the queue — if you keep modifying the original after putting it in the queue, the receiver sees the mutations too. Build a new dict each time, or use frozen dataclasses / namedtuples. Note that a shallow copy copies one level only: lists nested inside the dict are still shared, so use `copy.deepcopy` for nested structures, or put only immutable values (numbers, strings, tuples) in them.

### 7.4 VISA Communication Timing

A TSP instrument executes commands in order, so the measurement can't start before the output is on; the real issue is the settling time after the output turns on. Leave that to the instrument.

```python
# ❌ Making up settling time with a host-side sleep
inst.write("smua.source.levelv = 0.5")
inst.write("smua.source.output = smua.OUTPUT_ON")
time.sleep(0.01)
inst.write("waitcomplete()")  # sent with write, the host doesn't wait for it; nor is there an overlapped operation to wait for
result = inst.query("print(smua.measure.iv())")

# ✅ Let the instrument handle settling (attribute names: check the manual)
inst.write("smua.measure.delay = 0.01")   # wait 10 ms before each measurement
inst.write("smua.measure.nplc = 1")
inst.write("smua.source.levelv = 0.5")
inst.write("smua.source.output = smua.OUTPUT_ON")
result = inst.query("print(smua.measure.iv())")

# ✅ To confirm earlier commands have completed, synchronize with a query
inst.query("waitcomplete() print(1)")   # TSP
inst.query("*OPC?")                     # SCPI
```

This is the same principle as "prefer hardware timing to software timing" in 1.8. Also, before Python 3.11, `time.sleep` on Windows has a resolution of about 15.6 ms, so `sleep(0.01)` actually sleeps longer.

Additionally, incorrect VISA timeout settings are the most common source of communication errors. `inst.timeout` too short → false timeouts during legitimate long operations; too long → excessive hang time when something is actually wrong. Recommend 5 seconds as default; temporarily increase for long operations (e.g., large buffer reads).

### 7.5 File Handle Leaks

```python
# ❌ Manual open: an exception mid-run leaves the file unclosed
csv_file = open("data.csv", "w", newline="")
writer = csv.writer(csv_file)
# ... experiment runs ...

# ✅ with statement + flush every row
import csv, os

with open(path, "w", newline="") as f:
    writer = csv.writer(f)
    for point in run_experiment():
        writer.writerow(point)
        f.flush()              # cheap: only reaches the OS cache
    os.fsync(f.fileno())       # once before closing: waits for the physical disk (see 2.10)
```

Tell the kinds of "crash" apart:
- **A Python exception**: `with` closes the file.
- **The process is killed** (End task in Task Manager, `taskkill /F`) **or a C driver segfaults**: `with`, `atexit` and `__del__` never run. What saves the data then is the per-row `flush()` alone, because the data is already in the operating system's hands.
- **A power cut**: whatever is still in the OS cache and not yet on disk is lost; only a periodic `fsync()` on the writer thread helps.

Don't rely on `__del__` to close files: Python doesn't guarantee it is ever called.

### 7.6 Frontend Numerical Precision

JavaScript's Number type is IEEE 754 double-precision float, sufficient in most cases. But watch out:

```javascript
// ❌ Float comparison
if (resistance === 4.27) { ... }  // Almost never true

// ❌ Absolute tolerance: across 12 decades, 1e-10 is far too loose for pA-level
//    currents (it equals 100 pA) and far too strict for MΩ-level resistances
if (Math.abs(resistance - 4.27) < 1e-10) { ... }

// ✅ Relative tolerance
function isClose(a, b, rel = 1e-9, abs = 0) {
    return Math.abs(a - b) <= Math.max(rel * Math.max(Math.abs(a), Math.abs(b)), abs);
}
if (isClose(resistance, 4.27)) { ... }

// ❌ Display via raw toString
element.textContent = resistance;  // May show 4.269999999999999

// ✅ Use formatting function
element.textContent = formatValue(resistance, "Ω");
```

### 7.7 Chart.js Performance

Chart.js slows down with large real-time datasets:

```javascript
// ❌ Call chart.update() on every data point
ws.onmessage = (msg) => {
    chart.data.datasets[0].data.push(newPoint);
    chart.update();  // Redraw per point → stuttering
};

// ✅ Batch updates with requestAnimationFrame
let pendingPoints = [];
ws.onmessage = (msg) => {
    pendingPoints.push(newPoint);
};

function renderLoop() {
    if (pendingPoints.length > 0) {
        chart.data.datasets[0].data.push(...pendingPoints);
        pendingPoints = [];
        chart.update('none');  // 'none' skips animation, faster
    }
    requestAnimationFrame(renderLoop);
}
requestAnimationFrame(renderLoop);

// ✅ Cap the displayed point count (display only; the full data is on disk)
const MAX_POINTS = 2000;
if (chart.data.datasets[0].data.length > MAX_POINTS) {
    chart.data.datasets[0].data.splice(0, chart.data.datasets[0].data.length - MAX_POINTS);
}
```

Dropping old points loses the early trend, so it only suits a rolling "recent window" chart. For a chart of the whole run, decimate instead of truncating: Chart.js has a built-in decimation plugin (LTTB; requires a line chart, a linear or time axis, and `parsing: false`). For very large data (hundreds of frames per second over hours), consider a library built for it, such as uPlot.

### 7.8 Serial Ports and Home-Built Devices

- **Arduinos reset when the port opens.** On most Arduino boards, opening the serial port toggles DTR and resets the board, and commands sent in the next second or two are lost. Don't wait with a fixed `sleep`: send the first command only after reading the boot banner (1.8), and check the firmware version from it at the same time.
- **Line endings**: agree between firmware and host on `\n` or `\r\n`. pyserial's `readline()` ends at `\n`, and always set a `timeout`, or it blocks forever when the device doesn't answer.
- **USB selective suspend**: Windows can put a long-idle USB serial port into power saving, which shows up as the device suddenly not answering. Turn it off on instrument PCs (see 5.3).

### 7.9 VISA Backends

- With several VISA implementations on one PC (NI-VISA, Keysight IO Libraries, pyvisa-py), which one `pyvisa.ResourceManager()` loads depends on what is installed and may not be what you expect: a different resource list, or an interface that isn't supported. Choose explicitly (`ResourceManager("@ivi")` or `ResourceManager("@py")`) and print the library actually loaded (`rm.visalib`) in the start-up log.
- pyvisa-py needs no vendor VISA but has limited support for GPIB and some USBTMC devices. Put which backend and version the instrument PC uses in the deployment notes (see 5.1).

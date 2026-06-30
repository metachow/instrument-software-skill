# Instrument Control Software Development Playbook

This document summarizes a complete methodology for developing scientific instrument control software in Python, covering architecture design, UX principles, error-prevention mechanisms, and AI-assisted development workflows. Derived from the development of an iFBEM (electromigration nanogap fabrication) control application, but the principles apply to all instrument control software — SMUs, lock-in amplifiers, temperature controllers, translation stages, spectrometers, etc.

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
- Include an `emergency_off()` method for the fastest possible safe shutdown (zero output → turn off)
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
- Obtain the instrument programming manual before writing the driver; never guess command syntax from memory
- Use PyVISA for VISA communication; supports GPIB/USB/LAN/Serial
- Validate the format of every `query()` response; add retry logic
- Set reasonable communication timeouts (typically 3–10 seconds)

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
        Check compliance / limits
        Check open circuit / short circuit / anomalies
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
1. Instrument compliance / limit status
2. Open circuit detection (current below noise floor)
3. Short circuit detection (anomalously low resistance)
4. Absolute safety limits (stimulus exceeds maximum)
5. Communication timeout / error
6. User abort command

### 1.5 Emergency Stop

The emergency stop must be the fastest-responding path in the system. Two implementation approaches:

**Approach A: Via control queue.** The UI sends an abort command to control_queue; the measurement loop checks it on every iteration. Pros: thread-safe. Cons: maximum latency equals one measurement cycle. Suitable when cycle time is short (<100ms).

**Approach B: threading.Event + direct call.** The UI sets an Event flag and simultaneously calls `smu.emergency_off()` directly across threads. Pros: near-instantaneous response. Cons: cross-thread instrument access; requires emergency_off to be thread-safe (usually is, since it only sends one command). Suitable when cycle time is long or the sample is sensitive.

Recommendation: start with Approach A; switch to Approach B if testing reveals unacceptable response latency.

---

## 2. Instrument Software UX Design Principles

This is the most important section of this document. Users of instrument software are researchers — they care about their experimental data and results, not the software itself. Good instrument software should minimize user actions, minimize user errors, and never lose data.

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

The entire application needs only four semantic colors, plus neutral grays:

| Semantic | Usage | Light Theme | Dark Theme |
|----------|-------|-------------|------------|
| **Blue** | Primary actions, selection, links, info | #2563eb | #3b82f6 |
| **Green** | Ready, success, normal, connected | #059669 | #10b981 |
| **Amber** | Running, warning, attention needed | #d97706 | #f59e0b |
| **Red** | Error, danger, emergency stop | #dc2626 | #ef4444 |

Each semantic color needs three variants:
- **Normal**: for text, icons, lines
- **Tinted background**: for badge fills, validation input backgrounds
- **Border**: for bordered elements with tinted backgrounds

```
Example with green:
  Light theme: normal #059669 / tinted bg #ecfdf5 / border #a7f3d0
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
| Secondary | Labels, descriptions | #5a6175 | #8b9fc5 |
| Muted | Units, placeholders, tertiary info | #8c91a3 | #4a5f85 |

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
- Don't use red for routine action buttons — red is reserved for "dangerous / irreversible" actions (e.g., Abort)
- Don't make the Abort button prominent by default — it should sit quietly and only turn red on hover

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
| Auxiliary | 10–11px, Medium | Either | Units, section headers (uppercase), subtitles |

#### Numerical Display Stability

Values updating rapidly must not cause UI jitter. How to prevent it:

- Reserve fixed width for numerical regions (set `min-width` based on maximum possible digit count)
- Use monospace font + right-align (or decimal-point align)
- Units follow the number but are visually muted (smaller size, lighter color)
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

If the self-test fails, the Confirm button is disabled.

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

Input fields should accept multiple formats:
- Plain number: "0.1"
- SI-prefixed: "100m" (= 0.1)
- Scientific notation: "1e-1" (= 0.1)
- Percentage (for ratio parameters): "5%" (= 0.05)

On blur, the input field auto-normalizes to a standard format.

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

- Flush data to disk periodically (e.g., every N points or every few seconds) rather than per-point. Per-point flushing at high acquisition rates causes excessive disk writes that can trigger I/O errors. Choose a flush interval appropriate to your acquisition rate; a crash loses at most the data points since the last flush.
- Filenames include timestamps; never overwrite existing files. On name collision, auto-append a suffix.
- Automatically save a complete parameter configuration (preset name, all parameter values, metadata) as a JSON file in the same directory as the data files, ensuring reproducibility.
- Data files should be split into three: raw data (every measurement point), sweep/cycle summary (one entry per sweep), event log (threshold triggers, compliance events, user actions).

**Data-parameter binding.** Data file headers or companion JSON files contain the complete experiment parameters. Downstream analysis reads parameters automatically — never require the user to manually re-enter them. This prevents the "analyzed with wrong parameters" error.

### 2.11 Crash Recovery

- On program startup, detect instrument output state; if output is still on (leftover from a previous crash), safely shut down and alert the user
- Automatic reconnection on communication loss; only report an error and safely shut down after N failed retries
- Periodically save checkpoints (current cycle, baseline values, state); on recovery, offer the choice to continue or restart

---

## 3. AI-Assisted Instrument Software Development Workflow

### 3.1 Overall Process

**When used in Chat (claude.ai web):** Output documentation only — CLAUDE.md, project Spec (module interfaces, algorithm pseudocode, data formats), design briefs. Do not output code; leave implementation to Claude Code.

**When used in Claude Code:** Follow this development flow:

```
1. Read reference papers / instrument manuals → extract experiment algorithms and instrument commands
2. Discuss and confirm with AI: hardware configuration, sample parameters, algorithm details, safety conditions
3. AI generates a complete project Spec (module interfaces, algorithm pseudocode, data formats)
4. Write CLAUDE.md pointing to Spec + instrument manuals
5. Develop module by module using Claude Code; test each module independently
6. Frontend design: AI produces design brief + HTML prototype → Claude Design refines high-fidelity mockup
7. Claude Code implements the frontend from the approved design
8. Manually test instrument communication and safety logic on real hardware
```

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

Test each module independently before proceeding to the next. The driver layer must be manually tested on real instrument hardware — never rely solely on AI running mocks.

### 3.5 Frontend Development Strategy

- First, have AI generate a design brief (color system, typography, layout, component specs, interaction details)
- Then have AI generate an HTML prototype with mock data
- Use Claude Design / design tools to refine visual details
- Finally, hand the approved design to Claude Code for implementation as a working interactive frontend

Both the design brief and the HTML prototype are essential: the brief describes intent and rules; the prototype shows the visual result.

---

## 4. Technical Checklist

Quick reference checklist for instrument control software development:

### Communication Layer
- [ ] Confirm communication protocol (SCPI / TSP / other)
- [ ] Obtain instrument programming manual
- [ ] Implement connect / disconnect / reset / identify
- [ ] Implement emergency_off (zero → output off)
- [ ] Add communication timeout and retry logic
- [ ] Implement error queue query
- [ ] Context Manager support (`with` statement for safe exit)

### Safety
- [ ] Compliance / limit detection
- [ ] Open circuit detection
- [ ] Short circuit detection
- [ ] Absolute safety limits (hard-coded, cannot be overridden by user parameters)
- [ ] Communication timeout handling
- [ ] User abort response
- [ ] Handle instrument output state on program crash
- [ ] Detect leftover output state on startup

### Data
- [ ] Periodic flush (every N points or every few seconds; avoid per-point flush to prevent I/O errors)
- [ ] Filenames include timestamps, never overwrite
- [ ] Parameter config saved alongside data files
- [ ] Metadata (sample ID, description) embedded in data files
- [ ] Separate files for raw data / cycle summary / event log

### UX
- [ ] Preset system (built-in + custom + import/export)
- [ ] Parameter tiering (primary visible / advanced collapsed)
- [ ] Three-level real-time validation (error / warning / hint)
- [ ] Derived information computed in real-time
- [ ] Pre-flight check panel (parameter summary + self-test + metadata)
- [ ] Engineering notation display (SI prefixes, 3–4 significant digits)
- [ ] Flexible numerical input parsing (SI prefix, percentage, scientific notation)
- [ ] Runtime parameter protection (read-only vs. mutable)
- [ ] Critical event notifications (audio / title / push)
- [ ] UI disconnect doesn't stop experiment
- [ ] Operation logging

---

## 5. Common Pitfalls & Debugging Notes

Real bugs encountered repeatedly during instrument control software development, organized by category.

### 5.1 Special Float Values (inf / nan / -0.0)

Instrument measurements frequently produce special float values: open-circuit resistance = `float('inf')` (voltage ÷ zero current), possible `nan` from short circuits, negative zero `-0.0`, etc. These work fine within Python arithmetic but cause cascading issues during serialization and transmission.

**JSON serialization.** `json.dumps(float('inf'))` outputs `Infinity` by default — this is not valid JSON, and `JSON.parse()` on the frontend will throw. `float('nan')` similarly outputs `NaN`.

```python
# ❌ Will break
json.dumps({"R": float('inf')})  # Outputs '{"R": Infinity}' — non-standard JSON

# ✅ Approach 1: Sanitize before serialization
def sanitize_for_json(value):
    """Replace inf/nan with None or string for safe serialization"""
    if isinstance(value, float):
        if math.isinf(value):
            return None  # or "Infinity" as a string
        if math.isnan(value):
            return None
    return value

# ✅ Approach 2: Custom JSON encoder
class SafeJSONEncoder(json.JSONEncoder):
    def default(self, obj):
        if isinstance(obj, float):
            if math.isinf(obj) or math.isnan(obj):
                return None
        return super().default(obj)

# ✅ Approach 3: Sanitize entire dict
def sanitize_dict(d):
    return {k: sanitize_for_json(v) if isinstance(v, (int, float)) else v 
            for k, v in d.items()}
```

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

### 5.2 Instrument Response Parsing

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

### 5.3 Inter-Thread Data Races

When the measurement thread and UI thread (or WebSocket handler) share data:

```python
# ❌ Directly sharing mutable objects
class Experiment:
    def __init__(self):
        self.current_data = {}  # Measurement thread writes, UI thread reads
    
    def measure_loop(self):
        self.current_data["R"] = new_R  # Write
    
    def get_status(self):
        return self.current_data  # Read — may see a half-written state

# ✅ Pass immutable copies via Queue
data_queue.put({"R": new_R, "V": V, "I": I, "t": t})  # New dict each time
```

`queue.Queue` is thread-safe, but be careful not to pass references to mutable objects through the queue — if you keep modifying the original after putting it in the queue, the receiver sees the mutations too. Pass shallow copies of dicts, or use dataclasses / namedtuples.

### 5.4 VISA Communication Timing

```python
# ❌ Sending commands without waiting
inst.write("smua.source.levelv = 0.5")
inst.write("smua.source.output = smua.OUTPUT_ON")
result = inst.query("print(smua.measure.iv())")
# Instrument may not have settled voltage before measuring

# ✅ Add short delay or use OPC after critical operations
inst.write("smua.source.levelv = 0.5")
inst.write("smua.source.output = smua.OUTPUT_ON")
time.sleep(0.01)  # Give the instrument settling time
inst.write("waitcomplete()")  # TSP wait command
result = inst.query("print(smua.measure.iv())")
```

Additionally, incorrect VISA timeout settings are the most common source of communication errors. `inst.timeout` too short → false timeouts during legitimate long operations; too long → excessive hang time when something is actually wrong. Recommend 5 seconds as default; temporarily increase for long operations (e.g., large buffer reads).

### 5.5 File Handle Leaks

```python
# ❌ Crash mid-experiment leaves CSV unclosed
csv_file = open("data.csv", "w")
writer = csv.writer(csv_file)
# ... experiment runs ...
# Crash → csv_file never closed → data may be lost

# ✅ Approach 1: Periodic flush (not per-row, to avoid I/O errors at high acquisition rates)
writer.writerow(data)
if row_count % flush_interval == 0:
    csv_file.flush()  # Periodically ensure written to disk

# ✅ Approach 2: Register cleanup with atexit
import atexit
atexit.register(csv_file.close)

# ✅ Approach 3: Close in DataStorage.__del__
```

### 5.6 Frontend Numerical Precision

JavaScript's Number type is IEEE 754 double-precision float, sufficient in most cases. But watch out:

```javascript
// ❌ Float comparison
if (resistance === 4.27) { ... }  // Almost never true

// ✅ 
if (Math.abs(resistance - 4.27) < 1e-10) { ... }

// ❌ Display via raw toString
element.textContent = resistance;  // May show 4.269999999999999

// ✅ Use formatting function
element.textContent = formatValue(resistance, "Ω");
```

### 5.7 Chart.js Performance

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

// ✅ Cap data point count
const MAX_POINTS = 2000;
if (chart.data.datasets[0].data.length > MAX_POINTS) {
    chart.data.datasets[0].data.splice(0, chart.data.datasets[0].data.length - MAX_POINTS);
}
```

---
name: instrument-software
description: Use this skill whenever the user wants to develop, design, or discuss control software for scientific instruments (SMU, lock-in amplifier, temperature controller, stage, spectrometer, etc.), Python programs communicating with instruments via GPIB/USB/LAN/Serial/PyVISA/SCPI/TSP, experiment automation with real-time feedback control (electromigration, PID, adaptive measurement), UI/UX design for instrument software, coordinating several devices (NI-DAQmx, mass flow controllers, Arduino and other home-built hardware, proprietary devices that only ship with vendor software), letting an AI agent operate an instrument safely through REST/CLI, or packaging, deploying and remotely operating (Tailscale) instrument software. Also trigger when the user mentions LabVIEW replacement, instrument driver, source meter programming, data acquisition software, reverse-engineering a proprietary protocol, or lab automation, even if they don't explicitly say "instrument software."
---

# Skill: Instrument Control Software Development

## Trigger Conditions

Trigger when the user requests development, design, or discussion of:
- Control software for scientific instruments (SMU, lock-in amplifier, temperature controller, stage, spectrometer, etc.)
- Python programs communicating with instruments via GPIB/USB/LAN/Serial
- Experiment automation requiring real-time feedback control (electromigration, PID control, adaptive measurement, etc.)
- UI/UX design for instrument software
- Instrument communication using PyVISA, SCPI, TSP
- Coordinating devices from different sources (commercial DAQ, proprietary-protocol devices, home-built Arduino hardware)
- Letting an AI agent operate an instrument: REST/CLI interface, dry run, waiting for completion, operation log, an agent-facing skill
- Packaging, deployment, remote access and shared use of instrument software

## Detailed Reference

See `instrument_software_playbook.md` (same directory) for the full methodology. Below is a quick-reference summary of core principles.

## Architecture: Three-Layer Separation

```
UI Layer (Web / Desktop / CLI)
    ↕ Queue decoupling
Experiment Logic Layer (algorithm)
    ↕ Method calls
Instrument Driver Layer (driver) — standalone reusable package
```

- **Driver layer**: Wraps only atomic instrument operations (set voltage, read current, query status). Contains no experiment logic. Named after the instrument model as an independent package, reusable across projects.
- **Experiment logic layer**: Combines driver atomic operations to implement experiment workflows. Runs in a separate thread. Executes safety check chain after every measurement point.
- **UI layer**: Subscribes to data via Queue, fully decoupled from experiment logic. UI crashes must not affect the running experiment.

## Safety Check Chain (executed after every measurement point)

1. Compliance / limit status
2. Open circuit detection
3. Short circuit detection
4. Absolute safety limits (hard-coded)
5. Communication timeout / errors
6. User abort command

Must implement `emergency_off()`: zero output → turn off, as the fastest safe shutdown path.

## Several Clients / Several Devices: Make It a Service (playbook 1.6–1.8)

- With several clients (web + CLI + agent), several devices, or remote use, turn the experiment-logic layer into a long-running service: the single source of truth, commands serialized under a lock; the web UI uses WebSocket, CLI/agents use REST, both through one command dispatch; state changes broadcast to every client.
- The receive thread only parses and enqueues; at high rates disk writes go to a dedicated writer thread — never fsync on the receive thread. On Windows the service raises its own process priority.
- Three kinds of hardware: commercial devices via official libraries; proprietary devices by recording the vendor software's traffic, checking it against the spec and replay-testing; home-built devices with a line-based text protocol (a reply for every command, a versioned boot banner, `?` for full state).
- Find devices by hardware identity (VID:PID, serial number, `*IDN?`), not hard-coded COM ports or device names; check them against the configuration at start-up.
- Prefer hardware timing to software timing; presets store the whole recipe; every device has a simulator (`--mock`).

## Letting an AI Agent Operate the Instrument (playbook section 4)

- CLI: one JSON document on stdout, notes on stderr; `ok: false` = the command was refused, not a lost connection; on a timed-out reply, check the state, don't resend.
- Endpoints: `status`, `active` (full recipe), `peek` (latest frame), `start --dry-run`, `wait` (block until done and summarize, instead of polling), `activity` (operation log), `version` (including whether it is a simulator).
- Guardrails in the service: refuse out-of-range values (no clipping); refuse name collisions (no renaming); lock programs and channel switching during a run.
- Traceability: one operation log (web vs. REST source + device events); a metadata file for every measurement.
- Batches run in a server-side job queue (append/remove while running), never chained by client-side scripts.
- Write an agent-facing operating skill, released with the software at the same version, with recovery rules: read `error` first, reconnect only the device that dropped, don't touch unrelated devices, never retry in a loop.
- Shared use: site rules (data ownership, never interrupt others); autonomous decisions: rules authorized in advance + boundaries + human review.

## Deployment & Remote Operation (playbook section 5)

- Single-file executable + launcher + auto-start via a scheduled task; one source for the version number.
- Deploy script: refuse while busy, back up first, roll back on failure, install the matching agent skill.
- A private network such as Tailscale: the service listens locally and is exposed only over it; data shared read-only; SSH key login for maintenance; no sleep and no update-driven restarts.

## UX Core Principles

**Design direction**: Follow modern web product aesthetics (Linear / Notion / Vercel), not instrument industry UI. Data charts are the protagonist.

### Layout

Sidebar (280–320px) + content area, two-column layout. Top bar for instrument identity and global status.

```
Sidebar top-to-bottom: Preset → Primary params → Advanced (collapsed) → Derived info → Control buttons → Live stats
Content top-to-bottom: Charts (largest area) → Event log → Post-processing / analysis
```

- Chart area must occupy more space than the control panel — it is the visual center
- Each chart at least 200–250px tall; prefer scrolling over compressing charts
- Two charts side by side use equal-width columns; the most important chart goes full-width
- Top bar height kept minimal (48–56px), don't waste vertical space

### Color System

Four-color semantic system, globally consistent:

| Semantic | Usage |
|----------|-------|
| **Blue** | Primary actions, selection, information |
| **Green** | Ready, success, connected |
| **Amber** | Running, warning, attention needed |
| **Red** | Error, danger, emergency (reserved for irreversible / dangerous actions) |

Each color has three variants: normal (text / lines) + tinted background (status badge fill) + border.

Use 2–3 levels of background gray to create depth (page base → card → input). Never use pure black #000 or pure white #fff as large-area backgrounds. Three text levels: primary / secondary / muted.

Chart colors follow data semantics: time evolution uses single-hue light→dark or blue→red gradient; categorical comparison uses distinct hues + redundant line styles; polarity uses blue (+) / red (−). Grid lines stay very faint — don't compete with data.

Color must never be the sole encoding — always pair with text / icons / line styles for redundancy (colorblind-friendly).

### Typography

Dual font system: monospace (IBM Plex Mono / JetBrains Mono) for all numerical data; sans-serif (Outfit / Inter / DM Sans) for UI text. Reserve fixed width + right-align for numerical displays so they don't jitter on update.

### Reducing Input & Preventing Errors

| Mechanism | Purpose |
|-----------|---------|
| **Preset system** | Select preset to auto-fill parameters; supports save / import JSON |
| **Parameter tiering** | 3–5 primary params always visible; advanced params collapsed |
| **Three-level validation** | ❌ Error (blocks start) ⚠️ Warning (requires confirmation) ℹ️ Hint (tooltip) |
| **Derived info** | Auto-compute steps / time / power to help users judge reasonableness |
| **Pre-flight check panel** | Parameter summary + connectivity self-test + mandatory metadata, all-in-one |

### Numerical Display

- Always use engineering notation (SI prefixes): 4.27 kΩ, never 4270 Ω or 4.27e3
- 3–4 significant digits, monospace font, right-aligned
- Input fields accept multiple formats: "100m" / "1e-1" / "0.1" / "5%"
- Chart Y-axis units adapt to data range automatically

### Runtime Safeguards

- Parameters split into read-only (cannot change during run) and mutable categories
- Audio / title notifications for critical events
- UI disconnect must not stop the experiment; reconnect recovers state
- Operation log records all user actions

## Data Safety

- `flush()` after every point is cheap (OS cache only) and survives a program crash; `fsync()` waits for the disk, so call it only at close (or periodically on the writer thread), never per point or on an acquisition thread
- Filenames include timestamps, never overwrite; when called by a script or agent, refuse a name collision outright
- With shared use, one data folder per person
- Parameter JSON saved alongside data files
- Metadata (sample ID, description) stored with data
- On startup, detect and safely handle leftover instrument output state

## AI-Assisted Development Workflow

**Work out where you are first.** In Claude Code you can read and write the project's files and run commands. In claude.ai (web chat) you only have the conversation, uploaded files and Project attachments: you cannot run code or reach the instrument. The two split the work:

```
claude.ai     discuss architecture, gather papers/manuals → Spec + CLAUDE.md
Claude Code   build the backend from the Spec, module by module, testing each
claude.ai     meanwhile: design brief + HTML prototype for the frontend
Claude Code   implement the frontend from the prototype, integrate, test on the instrument
```

- **In claude.ai:** produce documents and prototypes, not production code: the Spec (module interfaces, pseudocode, data formats, the API and message formats between service and UI), CLAUDE.md, the design brief, and an HTML prototype whose mock data follows the Spec's formats. Write each as a file ready to drop into the repo and say where it goes (e.g. `docs/spec.md`). When a decision changes, update the Spec, not only the chat.
- **In Claude Code:** start from CLAUDE.md, the Spec and the manuals. Don't redesign the architecture on your own: if the Spec is wrong or incomplete, stop and propose the change. Keep the Spec in step with the code. When the frontend work in claude.ai needs the backend as it now is, write a short handover (endpoints, message formats, state fields) for the user to take back.
- With only one of the two, run the whole flow there, in the same order.

Development order: Driver → Config → Safety → Algorithm (Mock first) → Storage → Analysis → UI → Integration. Every driver gets a simulator.

Develop while using: when use exposes a problem, fix it and write the lesson into comments, docs and the agent skill — and, if it is general, back into the playbook; rewrite or delete a stale CLAUDE.md.

**Critical**: The driver layer must be manually tested on real hardware. Communication protocol (SCPI / TSP / proprietary) must be confirmed and referenced from the manual before writing the driver.

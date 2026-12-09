---
name: instrument-software
description: Use this skill whenever the user wants to develop, design, or discuss control software for scientific instruments (SMU, lock-in amplifier, temperature controller, stage, spectrometer, etc.), Python programs communicating with instruments via GPIB/USB/LAN/Serial/PyVISA/SCPI/TSP, experiment automation with real-time feedback control (electromigration, PID, adaptive measurement), UI/UX design for instrument software, coordinating several devices (NI-DAQmx, mass flow controllers, Arduino and other home-built hardware, proprietary devices that only ship with vendor software), letting an AI agent operate an instrument safely through REST/CLI, or packaging, deploying and remotely operating (Tailscale) instrument software. Also trigger when the user mentions LabVIEW replacement, instrument driver, source meter programming, data acquisition software, reverse-engineering a proprietary protocol, or lab automation, even if they don't explicitly say "instrument software." 中文 - 仪器控制软件、仪器驱动、源表、数据采集、实验自动化。
---

# Skill: Instrument Control Software Development

The full methodology is in `instrument_software_playbook.md` (same directory). This file holds only the rules to follow, a table of which playbook sections to read for each task, and the key points of each part.

## Rules to Follow

1. **Never write instrument commands from memory.** Before writing a driver, confirm the protocol (SCPI / TSP / proprietary) and check the programming manual. If the manual isn't available yet, mark every command written from memory with `# UNVERIFIED`, and write a verification script that sends each one to the real instrument and prints the reply, so a person can confirm it before the mark is removed.
2. **Safety has three layers; software is only the middle one.** ① The instrument's own limits (compliance, source limit, interlock), set before every run from this run's parameters, act at all times; ② the software check chain runs after every measurement point; ③ a watchdog acts when the host or service stops responding. For unattended, remote or agent-driven runs, layer ③ is not optional.
3. **Never auto-retry a state-changing command.** It may already have run; on an error or timeout, read the state back first. Only pure read queries may be retried.
4. **The driver layer must be tested on the real instrument by a person.** Simulator tests don't replace this.
5. **Work out where you are first** (see "AI-Assisted Development Workflow" at the end): whether you can reach the project repository and the instrument decides what you should deliver.

## Which Playbook Sections to Read

| Task | Playbook sections |
|------|-------------------|
| Writing or changing an instrument driver | 1.1–1.3, 7.2, 7.4, 7.8 (serial / Arduino), 7.9 (VISA backends) |
| Experiment flow, feedback control, safety, emergency stop | 1.4–1.5, 7.3 |
| Several clients or devices, turning it into a service | 1.6–1.8, 3.6 (simulators) |
| UI design and frontend | 2.1–2.9, 7.6, 7.7 |
| Data storage and crash recovery | 2.10–2.11, 7.1, 7.5 |
| Letting an AI agent operate the instrument, writing the operating skill | Section 4 (operating skill: 4.6) |
| Packaging, deployment, remote access | Section 5 |
| Development process, Spec, CLAUDE.md, testing | Section 3 |
| Writing a project development skill (checklists for adding devices/endpoints, releasing) | 3.8 |
| Self-check before delivering | Section 6 checklist |

## Architecture: Three-Layer Separation

```
UI Layer (Web / Desktop / CLI)
    ↕ Queue decoupling
Experiment Logic Layer (algorithm)
    ↕ Method calls
Instrument Driver Layer (driver) — standalone reusable package
```

- **Driver layer**: Wraps only atomic instrument operations (set voltage, read current, query status). Contains no experiment logic. Named after the instrument model as an independent package, reusable across projects.
- **Experiment logic layer**: Combines driver atomic operations to implement experiment workflows. Runs in a separate thread. Executes the safety check chain after every measurement point.
- **UI layer**: Subscribes to data via Queue, fully decoupled from experiment logic. UI crashes must not affect the running experiment.

## Safety

Software check chain (after every measurement point, ahead of the feedback criteria):

1. Limit status reported by the device (compliance, over-temperature, MFC alarm)
2. Plausibility of the reading (open circuit, short circuit, read-back disagrees with setpoint, position disagrees with command)
3. Absolute safety limits (hard-coded)
4. Communication timeout / error
5. User abort command

- `emergency_off()` puts the device into **its own** safe state as fast as possible: an SMU zeroes and turns its output off, a heater turns heating off, a gas line may switch to an inert purge. With several devices, write down the shutdown order and let the service carry it out.
- Cross-thread emergency stop: a PyVISA session is not thread-safe. Route all instrument access through one lock; on the emergency path call `inst.clear()`, then `emergency_off()`.
- Stopping is the safe direction: one click stops it, no confirmation.

## Several Clients / Several Devices: Make It a Service (playbook 1.6–1.8)

- With several clients (web + CLI + agent), several devices, or remote use, turn the experiment-logic layer into a long-running service: the single source of truth, commands serialized under a lock; the web UI uses WebSocket, CLI/agents use REST, both through one command dispatch; state changes broadcast to every client.
- The receive thread only parses and enqueues; at high rates disk writes go to a dedicated writer thread — never fsync on the receive thread. On Windows the service raises its own process priority.
- Three kinds of hardware: commercial devices via official libraries; proprietary devices by recording the vendor software's traffic, checking it against the spec and replay-testing; home-built devices with a line-based text protocol (a reply for every command, a versioned boot banner, `?` for full state, a firmware watchdog).
- Find devices by hardware identity (VID:PID, serial number, `*IDN?`), not hard-coded COM ports or device names; check them against the configuration at start-up.
- Prefer hardware timing to software timing (including the instrument's own measure delay instead of a host-side sleep); presets store the whole recipe; every device has a simulator (`--mock`).

## Letting an AI Agent Operate the Instrument (playbook section 4)

- CLI: one JSON document on stdout, notes on stderr; `ok: false` = the command was refused, not a lost connection; on a timed-out reply, check the state, don't resend. State-changing commands carry a request ID, so resending is safe.
- Simulator by default; writes to the real instrument need an explicit `--live`; every reply carries a `mock` field.
- New capabilities must be detectable: `version` returns `features`, and the CLI checks before sending (an older server ignores an unknown `dry_run` and treats the dry run as a real start).
- Endpoints: `status`, `active` (full recipe), `peek` (latest frame), `start --dry-run`, `wait` (block until done and summarize, instead of polling), `activity` (operation log), `version` (including whether it is a simulator).
- Guardrails in the service: refuse out-of-range values (no clipping); refuse name collisions (no renaming); lock programs and channel switching during a run.
- Traceability: one operation log (source + sender + device events); a metadata file for every measurement.
- Batches run in a server-side job queue (append/remove while running), never chained by client-side scripts.
- Write an agent-facing operating skill: `SKILL.md` (state check first, cheat sheet, typical flow, monitoring, error meanings, recovery rules, etiquette) + `references/` (program formats, REST API) + `scripts/` (offline validator, the CLI itself). The skill carries its own CLI, is released with the software, installed on deploy, same version. Spell out simulator vs. real device, harmless-looking actions that hurt a run, and dated real incidents. Recovery rules: read `error` first, reconnect only the device that dropped, don't touch unrelated devices, never retry in a loop.
- Shared use: site rules (data ownership, never interrupt others' runs); autonomous decisions: rules authorized in advance + boundaries + human review.

## Deployment & Remote Operation (playbook section 5)

- Executable (onedir preferred on instrument PCs; onefile is often blocked by antivirus) + launcher + auto-start via a scheduled task; one source for the version number; driver runtimes (NI-VISA, NI-DAQmx) installed separately, versions documented.
- Deploy script: refuse while busy, back up first, roll back on failure, install the matching agent skill.
- A private network such as Tailscale: the service listens locally and is exposed only over it; ACLs restrict who can reach it; `tailscale serve` identity headers go into the operation log; data shared read-only; SSH key login for maintenance; no sleep and no update-driven restarts.

## Data Safety

- `flush()` after every point is cheap (OS cache only) and keeps every written row even if the process is killed; `fsync()` waits for the disk, so call it only at close (or periodically on the writer thread), never per point or on an acquisition thread.
- Write at full precision (the 3–4 displayed digits never go into data files), with units in column names or the file header.
- Filenames include timestamps, never overwrite; when called by a script or agent, refuse a name collision outright. With shared use, one data folder per person.
- Times in metadata carry the UTC offset; data columns use a monotonic clock plus a start-time anchor.
- Append-only format (e.g. CSV) during acquisition; convert to HDF5/Parquet after the run if needed.
- Parameter JSON and metadata (sample ID, description) stored next to the data files.
- On startup, detect and safely handle leftover instrument output state.
- Before serializing, sanitize inf/nan recursively and use `json.dumps(..., allow_nan=False)` (a custom `JSONEncoder.default()` cannot catch inf/nan; see 7.1).

## UX Key Points (details in playbook section 2)

- Follow modern web products (Linear / Notion / Vercel), not instrument industry UI; charts are the visual center. Sidebar (Preset → primary params → Advanced → derived info → controls → status) + content area (charts → log → analysis).
- Four semantic colors (blue = action/info, green = ready, amber = running/warning, red = danger); a project's own design system takes precedence. Color is never the only encoding.
- All text at contrast ≥ 4.5:1. **Never use the muted color for units**: one wrong SI prefix is a factor of 10³.
- Numbers: engineering notation (4.27 kΩ), 3–4 significant digits, monospace, right-aligned. Inputs accept "100m" / "1e-1" / "5%"; `m` and `M` are case-sensitive, and the parsed value is echoed with its unit on blur.
- Error prevention: presets, parameter tiering, three-level real-time validation (error / warning / hint), derived info, pre-flight check panel (parameter summary + self-test + mandatory metadata).
- Abort stays fixed and visible during a run, never hover-dependent (there is no hover on a phone or tablet used remotely).
- During a run: read-only vs. mutable parameters; notifications for critical events; UI disconnect doesn't stop the run; operation log.

## AI-Assisted Development Workflow

**Work out where you are first.** What splits the work is whether you can reach the project repository and the instrument. In Claude Code you can read and write the project repository, run the project's code, and test on the computer wired to the instrument. In claude.ai (web chat) you have the conversation, uploaded files and Project attachments, and you can run code in a sandbox and make the HTML prototype an artifact directly, but you cannot reach the project repository or the instrument. The two split the work:

```
claude.ai     discuss architecture, gather papers/manuals → Spec + CLAUDE.md
Claude Code   build the backend from the Spec, module by module, testing each
claude.ai     meanwhile: design brief + HTML prototype for the frontend
Claude Code   implement the frontend from the prototype, integrate, test on the instrument
```

- **In claude.ai:** produce documents and prototypes, not production code: the Spec (module interfaces, pseudocode, data formats, the API and message formats between service and UI), CLAUDE.md, the design brief, and an HTML prototype whose mock data follows the Spec's formats. Short code run in the sandbox to check an algorithm or a data format is fine, but it is not a deliverable. Write each document as a file ready to drop into the repo and say where it goes (e.g. `docs/spec.md`). When a decision changes, update the Spec, not only the chat.
- **In Claude Code:** start from CLAUDE.md, the Spec and the manuals. Don't redesign the architecture on your own: if the Spec is wrong or incomplete, stop and propose the change. Keep the Spec in step with the code. When the frontend work in claude.ai needs the backend as it now is, write a short handover (endpoints, message formats, state fields) for the user to take back.
- With only one of the two, run the whole flow there, in the same order.

Development order: Driver → Config → Safety → Algorithm (Mock first) → Storage → Analysis → UI → Integration. Every driver gets a simulator. Tests split into simulator tests (run after every change) and hardware tests (`pytest -m hardware`: a person runs the hardware smoke script and hands the report back).

Once the project settles, give it a development skill (`.claude/skills/<project>-dev/`): checklists for adding a device, adding an endpoint, releasing; every procedure that changes outward behavior includes "update the operating skill" (playbook 3.8).

Develop while using: when use exposes a problem, fix it and write the lesson into comments, docs, the operating skill or the development skill — and, if it is general, back into the playbook; rewrite or delete a stale CLAUDE.md.

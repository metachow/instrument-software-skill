# Instrument Software Development Skill for Claude

A skill for Claude (Claude Code and claude.ai) that provides architecture guidelines, UX design principles, safety patterns, an AI-assisted workflow, and patterns for letting AI agents operate instruments, for developing scientific instrument control software in Python.

Covers: SMU, lock-in amplifier, temperature controller, translation stage, spectrometer, NI DAQ / mass flow controllers, home-built Arduino hardware, proprietary devices that only ship with vendor software, and any instrument communicating via GPIB/USB/LAN/Serial using PyVISA/SCPI/TSP.

Distilled from two projects: a single-SMU electromigration control app (iFBEM) and a multi-device gas-sensing platform shared by several people, run remotely and operated by AI agents (iMSS).

## Install

You don't need to copy files yourself. Give Claude the link and say which language you want:

> Install the skill from https://github.com/metachow/instrument-software-skill — English version.

> 帮我安装这个 skill：https://github.com/metachow/instrument-software-skill ，用中文版。

- **Claude Code** clones the repository and copies the skill into `~/.claude/skills/instrument-software/`, so it works in all your projects. Add "for this project only" to put it in the project's `.claude/skills/` instead. If it doesn't show up right away, start a new session.
- **claude.ai** packages the skill (`SKILL.md` plus the playbook) and shows it as a card you can save, if your organization allows saving skills. If Claude can't reach GitHub in your chat, download the repository (**Code → Download ZIP**), attach the zip, and ask Claude to turn it into a skill.

Install one language only: both versions use the same name, `instrument-software`.

The recommended workflow uses both places: discuss the architecture and write the Spec in claude.ai, build in Claude Code, and polish the frontend in claude.ai meanwhile. Install the skill in both; it tells each one its role.

### Update

Ask the same way:

> Update my instrument-software skill from https://github.com/metachow/instrument-software-skill.

Claude compares your installed version with the repository, tells you what changed, and replaces it.

<details>
<summary>Manual installation</summary>

**Claude Code.** Copy the skill folder of your chosen language into your personal skills folder (all projects) or into a project:

```bash
# all projects (use cn/ for 中文)
mkdir -p ~/.claude/skills
cp -r en/.claude/skills/instrument-software ~/.claude/skills/

# one project
cp -r en/.claude/ /path/to/your/project/
```

On Windows (PowerShell):

```powershell
# all projects (use cn\ for 中文)
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse en\.claude\skills\instrument-software "$HOME\.claude\skills\"

# one project
Copy-Item -Recurse en\.claude\ C:\path\to\your\project\
```

**claude.ai.**

1. Zip the skill folder, so that `SKILL.md` and `instrument_software_playbook.md` travel together:

   ```bash
   cd en/.claude/skills && zip -r instrument-software.zip instrument-software   # use cn/ for 中文
   ```

   On Windows (PowerShell): `Compress-Archive en\.claude\skills\instrument-software instrument-software.zip`
2. In the chat input bar, click **+** → **Skills** → **Manage skills**.
3. On the Customize page, click **+** → **Create skill** → **Upload a skill**, and upload the zip.

If you earlier uploaded only `SKILL.md` and put the playbook in a Project, upload the zip instead: the skill expects the playbook in its own folder.

</details>

## Usage

Just describe what you're working on; you don't have to name the skill. Claude loads it when the conversation is about instrument control software. You can also ask for it by name ("use the instrument-software skill").

Things you might say:

- "Help me write a driver for a Keithley 2636B."
- "Design the UI for an electromigration control app."
- "Set up the safety layers for my SMU experiment."
- "My sensor only works with the vendor's software. How do I talk to it from Python?"
- "Write the Spec and CLAUDE.md for a gas-sensing rig with two MFCs and a selector valve."
- "I want Claude to run overnight measurements on my rig safely."
- "Write an operating skill for my instrument, so agents can use it."
- "Write a development skill for this repository."

## What's included

- **Three-layer architecture** (Driver → Experiment Logic → UI) with queue decoupling
- **Safety in three layers** — the instrument's own limits, a software check chain after every measurement point, and a watchdog; a defined safe state and shutdown order for every device
- **UX design system** — layout, color (with contrast requirements), typography, validation, and numerical display conventions
- **Data safety** — `flush()` every point (cheap), `fsync()` only at close and never on an acquisition thread, full-precision storage, unambiguous timestamps, append-only formats during acquisition, parameter binding
- **Common pitfalls** — float serialization, VISA timing and backends, thread safety, file handling across kinds of crash, serial ports and Arduino resets, Chart.js performance
- **Service architecture** — one long-running service as the single source of truth for web UI, CLI and AI agents; acquisition threads that never stall
- **Multi-device integration** — commercial, proprietary (reverse-engineered) and home-built hardware under one coordinator; a simulator for every device
- **AI agent operation** — agent-friendly CLI/REST conventions, request IDs for safe resends, capability detection, simulator by default, dry run, `wait`, server-side guardrails, operation log, job queue, an operating skill shipped with the app (and how to structure it), shared-use rules, autonomous experimental decisions within agreed bounds
- **Deployment & remote operation** — packaged executable, safe deploys with rollback, Tailscale with access control and per-user identity, unattended instrument PCs
- **AI-assisted development workflow** — claude.ai for architecture, the Spec and the frontend prototype; Claude Code for implementation and integration, with handovers in both directions; a development skill for each project once it settles; writing lessons back as the software is used

## Languages

| Directory | Language | Description |
|-----------|----------|-------------|
| `en/` | English | Full playbook in English |
| `cn/` | 中文 | 完整中文版 playbook |

Both versions are identical in content. Pick the one that matches your working language.

## License

MIT

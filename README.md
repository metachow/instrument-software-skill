# Instrument Software Development Skill for Claude Code

A Claude Code custom skill that provides architecture guidelines, UX design principles, safety patterns, AI-assisted workflow, and patterns for letting AI agents operate instruments, for developing scientific instrument control software in Python.

Covers: SMU, lock-in amplifier, temperature controller, translation stage, spectrometer, NI DAQ / mass flow controllers, home-built Arduino hardware, proprietary devices that only ship with vendor software, and any instrument communicating via GPIB/USB/LAN/Serial using PyVISA/SCPI/TSP.

Distilled from two projects: a single-SMU electromigration control app (iFBEM) and a multi-device gas-sensing platform shared by several people, run remotely and operated by AI agents (iMSS).

## What's included

- **Three-layer architecture** (Driver → Experiment Logic → UI) with queue decoupling
- **Safety check chain** executed after every measurement point
- **UX design system** — layout, color, typography, validation, and numerical display conventions
- **Data safety** — `flush()` every point (cheap), `fsync()` only at close and never on an acquisition thread, timestamped files, parameter binding
- **Common pitfalls** — float serialization, VISA timing, thread safety, Chart.js performance
- **Service architecture** — one long-running service as the single source of truth for web UI, CLI and AI agents; acquisition threads that never stall
- **Multi-device integration** — commercial, proprietary (reverse-engineered) and home-built hardware under one coordinator; a simulator for every device
- **AI agent operation** — agent-friendly CLI/REST conventions, dry run, `wait`, server-side guardrails, operation log, job queue, an operating skill shipped with the app, shared-use rules, autonomous experimental decisions within agreed bounds
- **Deployment & remote operation** — single-file executable, safe deploys with rollback, Tailscale, unattended instrument PCs
- **AI-assisted development workflow** — claude.ai for architecture, the Spec and the frontend prototype; Claude Code for implementation and integration, with handovers in both directions; writing lessons back as the software is used

## Installation

Choose one language version (`en/` or `cn/`), then follow the instructions for your environment.

The recommended workflow uses both: discuss the architecture and write the Spec in claude.ai, build in Claude Code, and polish the frontend in claude.ai meanwhile. Install the skill in both; it tells each one its role.

### Claude Code (CLI / Desktop / Web App)

Copy the `.claude/` directory into your project root:

```bash
# English
cp -r en/.claude/ /path/to/your/project/

# 中文
cp -r cn/.claude/ /path/to/your/project/
```

On Windows (PowerShell):

```powershell
# English
Copy-Item -Recurse en\.claude\ C:\path\to\your\project\

# 中文
Copy-Item -Recurse cn\.claude\ C:\path\to\your\project\
```

The skill will be available automatically when you use Claude Code in that project.

### Claude.ai (Web Chat)

If you're using Claude on [claude.ai](https://claude.ai) (not Claude Code):

1. In the chat input bar, click the **+** icon → **Skills** → **Manage skills**
2. On the Customize page, click **+** → **Create skill** → **Upload a skill**
3. Upload the `SKILL.md` file from your chosen language version
4. Create a **Project**, and upload `instrument_software_playbook.md` as a **Project Attachment**

The skill will be available across conversations; the playbook provides the detailed reference within the project context.

## Usage

In Claude Code, the skill triggers automatically when you discuss instrument control software topics. In claude.ai web chat, type `/instrument-software` to invoke the skill. Example prompts:

- "Help me write a driver for Keithley 2636B"
- "Design the UI for an electromigration control app"
- "Set up the safety check chain for my SMU experiment"
- "What's the best way to handle real-time data from a lock-in amplifier?"
- "Let Claude run overnight measurements on my rig safely"
- "My sensor only works with the vendor's software — how do I talk to it from Python?"

## Languages

| Directory | Language | Description |
|-----------|----------|-------------|
| `en/` | English | Full playbook in English |
| `cn/` | 中文 | 完整中文版 playbook |

Both versions are identical in content. Pick the one that matches your working language.

## License

MIT

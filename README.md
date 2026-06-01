# Instrument Software Development Skill for Claude Code

A Claude Code custom skill that provides architecture guidelines, UX design principles, safety patterns, and AI-assisted workflow for developing scientific instrument control software in Python.

Covers: SMU, lock-in amplifier, temperature controller, translation stage, spectrometer, and any instrument communicating via GPIB/USB/LAN/Serial using PyVISA/SCPI/TSP.

## What's included

- **Three-layer architecture** (Driver → Experiment Logic → UI) with queue decoupling
- **Safety check chain** executed after every measurement point
- **UX design system** — layout, color, typography, validation, and numerical display conventions
- **Data safety** — per-point flush, timestamped files, parameter binding
- **Common pitfalls** — float serialization, VISA timing, thread safety, Chart.js performance
- **AI-assisted development workflow** — from spec to implementation

## Installation

Choose one language version (`en/` or `cn/`), then follow the instructions for your environment.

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

## Languages

| Directory | Language | Description |
|-----------|----------|-------------|
| `en/` | English | Full playbook in English |
| `cn/` | 中文 | 完整中文版 playbook |

Both versions are identical in content. Pick the one that matches your working language.

## License

MIT

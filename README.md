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

Choose one language version. Copy the `.claude/` directory into your project root:

### English

```bash
cp -r en/.claude/ /path/to/your/project/
```

### 中文

```bash
cp -r cn/.claude/ /path/to/your/project/
```

On Windows:

```powershell
# English
Copy-Item -Recurse en\.claude\ C:\path\to\your\project\

# 中文
Copy-Item -Recurse cn\.claude\ C:\path\to\your\project\
```

After copying, the skill will be available automatically when you use Claude Code in that project.

## Usage

The skill triggers automatically when you discuss instrument control software topics with Claude Code — no slash command needed. Example prompts:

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

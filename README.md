# GSD Skill for Cortex Code (Coco)

A **Get Shit Done** spec-driven development skill for [Cortex Code](https://docs.snowflake.com/user-guide/snowflake-cortex/cortex-agents).

Based on [gsd-build/get-shit-done](https://github.com/gsd-build/get-shit-done).

## Features

- **Claude Compatible** - Uses `.planning/` directory, works alongside Claude's GSD
- **Spec-driven development** - Question → Research → Plan → Execute
- **Context rot prevention** - Fresh context per task execution
- **Atomic plans** - Each plan fits in context window, results in clean commit

## Installation

Copy to your Cortex Code skills directory:

```bash
cp -r gsd ~/.snowflake/cortex/skills/
```

Or clone directly:

```bash
git clone https://github.com/mlileng/coco-gsd-skill.git ~/.snowflake/cortex/skills/gsd
```

## Commands

| Command | Description |
|---------|-------------|
| `gsd status` | Show current project state and progress |
| `gsd new-project` | Initialize new project |
| `gsd map-codebase` | Analyze existing codebase |
| `gsd discuss-phase N` | Capture preferences before planning |
| `gsd plan-phase N` | Create atomic task plans |
| `gsd execute-phase N` | Execute plans with fresh context |

## Usage

```bash
# Start new project
gsd new-project in /path/to/project

# Check status
gsd status

# Map existing codebase
gsd map-codebase in /path/to/project

# Plan and execute phases
gsd plan-phase 1
gsd execute-phase 1
```

## File Structure

GSD creates/uses `.planning/` directory (compatible with Claude's GSD):

```
.planning/
├── PROJECT.md        # Vision, core value, requirements
├── REQUIREMENTS.md   # Detailed requirements
├── ROADMAP.md        # Phases with plans
├── STATE.md          # Current position, metrics
├── codebase/         # Codebase analysis
├── phases/           # Phase plans and context
└── research/         # Research findings
```

## Workflow

```
┌─────────────────────────────────────────────────────────────┐
│  [map-codebase] ──→ [new-project] ──→ [discuss-phase 1]     │
│       ↑                   │                  │               │
│   (existing code)         │                  ↓               │
│                           │           [plan-phase 1]         │
│                           │                  │               │
│                           │                  ↓               │
│                           │          [execute-phase 1]       │
│                           │                  │               │
│                           └──────────→ [next phase] ...      │
└─────────────────────────────────────────────────────────────┘
```

## License

MIT

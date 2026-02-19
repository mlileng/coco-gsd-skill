---
name: gsd
description: "**[REQUIRED]** Get Shit Done - spec-driven development system. Use for: new project, start project, map codebase, analyze codebase, discuss phase, plan phase, execute phase, run phase, build feature, implement feature. Solves context rot through structured phases and fresh context per task."
---

# Get Shit Done (GSD)

A spec-driven development system for Cortex Code. Compatible with Claude's GSD implementation.
Solves context rot through structured questioning, research, planning, and execution with fresh context per task.

## Project Directory

GSD stores project data in `.planning/` directory (compatible with Claude's GSD).

### Specifying Project Directory

Users can specify the project directory in several ways:

```
"gsd new-project in /path/to/project"
"gsd status for ~/projects/my-app"
"gsd plan-phase 1 --project /path/to/project"
```

**Patterns to detect:**
- `in /path/to/project`
- `for /path/to/project`
- `at /path/to/project`
- `--project /path/to/project`
- `-p /path/to/project`

### Project Detection (when not specified)

When user doesn't specify a directory, detect automatically:

```
1. Check if `.planning/` exists in current working directory → use cwd
2. Walk UP directory tree looking for `.planning/` → use that directory
3. Walk UP directory tree looking for `.git/` → use that as project root
4. Ask user: "Where is your project located?"
```

### IMPORTANT: All File Operations

**All GSD file operations MUST use the resolved project path:**

```
{PROJECT_PATH}/.planning/PROJECT.md
{PROJECT_PATH}/.planning/ROADMAP.md
{PROJECT_PATH}/.planning/STATE.md
{PROJECT_PATH}/.planning/phases/01-01-PLAN.md
```

When launching sub-agents (Task tool), ALWAYS include:
```
Project directory: {PROJECT_PATH}
All .planning/ files are relative to this path.
```

## Intent Detection

| Intent | Triggers | Action |
|--------|----------|--------|
| NEW | "new project", "start project", "initialize", "gsd init" | Load `new-project/SKILL.md` |
| MAP | "map codebase", "analyze codebase", "understand codebase" | Load `map-codebase/SKILL.md` |
| DISCUSS | "discuss phase", "discuss phase N" | Load `discuss-phase/SKILL.md` |
| PLAN | "plan phase", "plan phase N", "create plan" | Load `plan-phase/SKILL.md` |
| EXECUTE | "execute phase", "run phase", "execute phase N", "build phase" | Load `execute-phase/SKILL.md` |
| STATUS | "gsd status", "project status", "where am I", "progress" | Show current state from `.planning/STATE.md` |

## Quick Reference

```
gsd new-project    → Question → Research → Requirements → Roadmap
gsd map-codebase   → Analyze existing code before new-project
gsd discuss-phase  → Capture preferences before planning
gsd plan-phase N   → Research → Create atomic task plans
gsd execute-phase N → Run plans in waves with fresh context
gsd status         → Show current project state
```

## File Structure (Compatible with Claude's GSD)

```
.planning/
├── PROJECT.md        # Vision, core value, requirements, constraints
├── REQUIREMENTS.md   # Detailed requirements (validated, active, out of scope)
├── ROADMAP.md        # Phases with plans and success criteria
├── STATE.md          # Current position, metrics, session continuity
├── config.json       # GSD configuration
├── codebase/         # Codebase analysis files
│   ├── architecture.md
│   ├── conventions.md
│   ├── stack.md
│   └── ...
├── phases/           # Phase-specific files
│   ├── 01-CONTEXT.md     # Phase 1 context/decisions
│   ├── 01-01-PLAN.md     # Phase 1, Plan 1
│   ├── 01-02-PLAN.md     # Phase 1, Plan 2
│   └── ...
└── research/         # Research findings
```

## Workflow Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    GSD WORKFLOW                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  [map-codebase] ──→ [new-project] ──→ [discuss-phase 1]     │
│       ↑                   │                  │               │
│   (existing code)         │                  ↓               │
│                           │           [plan-phase 1]         │
│                           │                  │               │
│                           │                  ↓               │
│                           │          [execute-phase 1]       │
│                           │                  │               │
│                           │                  ↓               │
│                           │           [discuss-phase 2]      │
│                           │                  │               │
│                           └──────────────────┴─→ ...         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Commands

When user invokes GSD, detect intent and route:

**If NEW project:**
→ Load `new-project/SKILL.md`

**If MAP codebase:**
→ Load `map-codebase/SKILL.md`

**If DISCUSS phase:**
→ Load `discuss-phase/SKILL.md`

**If PLAN phase:**
→ Load `plan-phase/SKILL.md`

**If EXECUTE phase:**
→ Load `execute-phase/SKILL.md`

**If STATUS:**
→ Read and summarize `.planning/STATE.md`

## Core Principles

1. **Question deeply** - Ask until you understand completely
2. **Research before planning** - Use Explore agents to investigate
3. **Atomic plans** - Each plan fits in fresh context window
4. **Wave execution** - Parallel where possible, sequential when dependent
5. **Commit per task** - Clean git history with atomic commits
6. **Fresh context** - Each execution gets full 200k tokens

## Stopping Points

- ⚠️ After questioning in new-project (approve requirements)
- ⚠️ After roadmap creation (approve phases)
- ⚠️ After discuss-phase (approve context decisions)
- ⚠️ After plan-phase (approve plans before execution)
- ⚠️ After each phase execution (review before next phase)

## Claude Compatibility

This skill is designed to be compatible with Claude's GSD implementation:
- Uses `.planning/` directory (same as Claude)
- Same file naming conventions (PROJECT.md, ROADMAP.md, STATE.md)
- Same plan naming: `{phase}-{plan}-PLAN.md` (e.g., `01-02-PLAN.md`)
- Can read and continue projects started with Claude's GSD

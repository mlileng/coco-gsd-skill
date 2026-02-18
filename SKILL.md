---
name: gsd
description: "**[REQUIRED]** Get Shit Done - spec-driven development system. Use for: new project, start project, map codebase, analyze codebase, discuss phase, plan phase, execute phase, run phase, build feature, implement feature. Solves context rot through structured phases and fresh context per task."
---

# Get Shit Done (GSD)

A spec-driven development system for Cortex Code. Solves context rot through structured questioning, research, planning, and execution with fresh context per task.

## Intent Detection

| Intent | Triggers | Action |
|--------|----------|--------|
| NEW | "new project", "start project", "initialize", "gsd init" | Load `new-project/SKILL.md` |
| MAP | "map codebase", "analyze codebase", "understand codebase" | Load `map-codebase/SKILL.md` |
| DISCUSS | "discuss phase", "discuss phase N" | Load `discuss-phase/SKILL.md` |
| PLAN | "plan phase", "plan phase N", "create plan" | Load `plan-phase/SKILL.md` |
| EXECUTE | "execute phase", "run phase", "execute phase N", "build phase" | Load `execute-phase/SKILL.md` |
| STATUS | "gsd status", "project status", "where am I" | Show current state from `.gsd/STATE.md` |

## Quick Reference

```
gsd new-project    → Question → Research → Requirements → Roadmap
gsd map-codebase   → Analyze existing code before new-project
gsd discuss-phase  → Capture preferences before planning
gsd plan-phase N   → Research → Create atomic task plans
gsd execute-phase N → Run plans in waves with fresh context
```

## File Structure

GSD creates these files in `.gsd/` directory:

```
.gsd/
├── PROJECT.md        # Vision, goals, constraints
├── REQUIREMENTS.md   # What's in v1, v2, out of scope
├── ROADMAP.md        # Phases mapped to requirements
├── STATE.md          # Current phase, completed tasks
├── phases/
│   ├── 01-CONTEXT.md   # User preferences for phase 1
│   ├── 01-RESEARCH.md  # Research findings
│   ├── 01-01-PLAN.md   # First atomic plan
│   ├── 01-02-PLAN.md   # Second atomic plan
│   └── ...
└── research/         # Domain research from new-project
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
→ Read and summarize `.gsd/STATE.md`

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

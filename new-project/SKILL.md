---
name: gsd-new-project
description: "Initialize a new GSD project with questioning, research, requirements, and roadmap"
parent_skill: gsd
---

# GSD: New Project

Initialize a new project through deep questioning, optional research, requirements extraction, and roadmap creation.

## Prerequisites

- If existing codebase, run `map-codebase` first
- User has a project idea to describe

## Workflow

### Step 0: Resolve Project Directory

**Goal:** Determine where to create `.planning/` files.

**Detection order:**
1. Check if user specified path: `in /path`, `for /path`, `at /path`, `--project /path`
2. Check if `.planning/` exists in cwd → use cwd
3. Check if `.git/` exists in cwd → use cwd
4. Walk UP from cwd looking for `.planning/` or `.git/`
5. **Ask user:** "Where should I create the project? (provide absolute path or use current directory)"

**Once resolved:**
- Store as `PROJECT_PATH` for all subsequent operations
- All file paths become `{PROJECT_PATH}/.planning/...`
- Create `.planning/` directory if it doesn't exist

**Confirm with user:**
```
Project directory: {PROJECT_PATH}
GSD files will be created in: {PROJECT_PATH}/.planning/

Is this correct?
```

---

### Step 1: Deep Questioning

**Goal:** Understand the project completely before any planning.

**Ask iteratively until you have clarity on:**

1. **Vision** - What is this? What problem does it solve?
2. **Users** - Who uses it? What are their needs?
3. **Core Features** - What MUST v1 have to be useful?
4. **Tech Preferences** - Languages, frameworks, hosting, constraints?
5. **Scope Boundaries** - What is explicitly OUT of scope?
6. **Success Criteria** - How do you know when it's done?

**Questioning Pattern:**
```
Ask 2-3 focused questions at a time.
Wait for response.
Ask follow-up questions based on gaps.
Continue until no ambiguity remains.
```

**⚠️ MANDATORY STOPPING POINT**: Do not proceed until user confirms understanding is complete.

Ask: "I think I understand your project. Should I summarize what I've gathered, or do you have more to add?"

---

### Step 2: Optional Research

**Goal:** Investigate domain, patterns, and approaches.

**Ask user:**
```
Would you like me to research before creating requirements?

Research can cover:
1. Similar projects/patterns in the codebase (if mapped)
2. Best practices for [identified tech stack]
3. Common pitfalls in [domain]
4. Library/framework recommendations

Options:
- Yes, research all relevant areas
- Yes, but only [specific areas]
- No, skip research and proceed to requirements
```

**If research requested:**

Launch parallel Explore agents for each research area:

```
Use Task tool with subagent_type=Explore for each area:
- "Research best practices for [tech/domain]"
- "Find similar patterns in codebase for [feature type]"
- "Investigate libraries for [requirement]"
```

Compile findings into `.planning/research/` directory.

---

### Step 3: Extract Requirements

**Goal:** Categorize everything into v1, v2, and out-of-scope.

Based on questioning and research, create:

```markdown
# Requirements

## V1 (Must Have)
- [ ] REQ-001: [Requirement]
- [ ] REQ-002: [Requirement]
...

## V2 (Nice to Have)
- [ ] REQ-101: [Requirement]
...

## Out of Scope
- [Explicit exclusion]
...

## Technical Constraints
- [Constraint from user preferences]
...
```

**⚠️ MANDATORY STOPPING POINT**: Present requirements to user.

Ask: "Here are the extracted requirements. Please review and let me know if anything should move between categories or is missing."

---

### Step 4: Create Roadmap

**Goal:** Break v1 requirements into sequential phases.

**Phase Design Principles:**
- Each phase delivers working functionality
- Phases build on each other
- 2-5 requirements per phase typically
- First phase should be foundational (setup, core models, basic UI)

Create roadmap:

```markdown
# Roadmap

## Phase 1: [Name]
**Goal:** [What this phase delivers]
**Requirements:** REQ-001, REQ-002
**Depends on:** None

## Phase 2: [Name]
**Goal:** [What this phase delivers]
**Requirements:** REQ-003, REQ-004
**Depends on:** Phase 1

...
```

**⚠️ MANDATORY STOPPING POINT**: Present roadmap to user.

Ask: "Here's the proposed roadmap. Does this sequence make sense? Any phases you'd reorder or split?"

---

### Step 5: Initialize Files

**Goal:** Create GSD tracking files.

Create `.planning/` directory with:

1. **PROJECT.md** - Vision, goals, users, tech stack
2. **REQUIREMENTS.md** - Categorized requirements
3. **ROADMAP.md** - Phased delivery plan
4. **STATE.md** - Current state tracker

**STATE.md format:**
```markdown
# GSD State

## Current Phase
Phase: 1
Status: NOT_STARTED

## Completed Phases
(none yet)

## Next Action
Run: discuss-phase 1
```

---

## Output

```
.planning/
├── PROJECT.md
├── REQUIREMENTS.md
├── ROADMAP.md
├── STATE.md
└── research/
    └── [research files if requested]
```

## Next Step

Tell user:
```
Project initialized! Your roadmap has [N] phases.

Next steps:
1. Run 'discuss-phase 1' to capture your preferences for Phase 1
2. Then 'plan-phase 1' to create implementation plans
3. Finally 'execute-phase 1' to build it

Ready to discuss Phase 1?
```

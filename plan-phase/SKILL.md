---
name: gsd-plan-phase
description: "Research and create atomic task plans for a phase"
parent_skill: gsd
---

# GSD: Plan Phase

Research the implementation approach and create atomic task plans that can each execute in fresh context.

## Prerequisites

- `.planning/phases/{NN}-CONTEXT.md` exists (from discuss-phase)
- Or user explicitly wants to skip context discussion

## Why Atomic Plans?

Context rot happens when the context window fills with conversation history, causing quality degradation. Each plan should:

- Fit in ~50k tokens of instructions
- Execute independently with fresh context
- Complete 1-3 related tasks
- Result in atomic git commits

## Workflow

### Step 0: Resolve Project Directory

**Goal:** Find the GSD project to work with.

**Detection order:**
1. Check if user specified path: `in /path`, `for /path`, `at /path`, `--project /path`
2. Check if `.planning/STATE.md` exists in cwd → read and use PROJECT_PATH from it
3. Walk UP from cwd looking for `.planning/STATE.md` → read PROJECT_PATH
4. **Error:** "No GSD project found. Run 'gsd new-project' first or specify path."

**Once resolved:**
- Verify `{PROJECT_PATH}/.planning/ROADMAP.md` exists
- All file operations use `{PROJECT_PATH}/.planning/...`

---

### Step 1: Load Context

**Actions:**

1. Read `.planning/ROADMAP.md` for phase goals
2. Read `.planning/phases/{NN}-CONTEXT.md` for decisions
3. Read `.planning/REQUIREMENTS.md` for acceptance criteria
4. Read `.planning/CODEBASE.md` for patterns (if exists)

**Identify:**
- What needs to be built
- What decisions are locked (from CONTEXT.md)
- What still needs research (open questions)

---

### Step 2: Research

**Goal:** Investigate HOW to implement, guided by CONTEXT decisions.

**Launch parallel Explore agents:**

```
For each open question or implementation area:

Task tool (subagent_type=Explore):
"Research [specific topic] for implementing [feature].
Context: User decided [relevant decision from CONTEXT.md].
Find: [specific patterns, libraries, approaches]"
```

**Research Areas:**
- Library/package selection (if not decided)
- Implementation patterns for decided approaches
- Integration points with existing code
- Edge cases and error handling

**Compile findings into `.planning/phases/{NN}-RESEARCH.md`**

---

### Step 3: Design Task Breakdown

**Goal:** Split phase into atomic, executable plans.

**Task Sizing Guidelines:**

| Size | Description | Example |
|------|-------------|---------|
| **Too small** | Single function, trivial change | "Add null check" |
| **Right size** | Complete feature slice, 1-3 files | "User authentication API" |
| **Too large** | Multiple features, many files | "Full user management" |

**Dependency Analysis:**

```
Identify which tasks:
- Can run in parallel (no dependencies)
- Must run sequentially (dependencies)

Group into waves:
- Wave 1: Independent foundation tasks
- Wave 2: Tasks depending on Wave 1
- Wave 3: Tasks depending on Wave 2
```

---

### Step 4: Create Task Plans

**Goal:** Write detailed plan for each task.

For each task, create `.planning/phases/{NN}-{MM}-PLAN.md`:

```markdown
# Plan: [Task Name]

## Metadata
- **Phase:** [N]
- **Plan:** [M]
- **Wave:** [W]
- **Depends on:** [Plan X, Plan Y] or "None"
- **Requirements:** [REQ-XXX]

## Objective
[What this plan accomplishes - 1-2 sentences]

## Context
[Key decisions from CONTEXT.md relevant to this task]
[Patterns to follow from CODEBASE.md]

## Tasks

### Task 1: [Name]
**Goal:** [Specific outcome]

**Steps:**
1. [Specific action]
2. [Specific action]
3. [Specific action]

**Files to create/modify:**
- `path/to/file.py` - [what changes]

**Verification:**
- [ ] [How to verify task is complete]

### Task 2: [Name]
...

## Acceptance Criteria
- [ ] [Criterion 1 from requirements]
- [ ] [Criterion 2]

## Commit Message
```
[type]: [description]

[body explaining what and why]
```

## Notes
- [Any caveats or warnings]
- [Edge cases to handle]
```

---

### Step 5: Validate Plans

**Goal:** Ensure plans cover all requirements and are executable.

**Validation Checklist:**

- [ ] All phase requirements have at least one plan
- [ ] Dependencies form valid DAG (no cycles)
- [ ] Each plan is atomic (can execute independently)
- [ ] Acceptance criteria are testable
- [ ] Patterns match CODEBASE.md conventions

**⚠️ MANDATORY STOPPING POINT**

Present plan summary:
```
Phase [N] Plans:

Wave 1 (parallel):
- Plan 01: [Name] - [Brief description]
- Plan 02: [Name] - [Brief description]

Wave 2 (after Wave 1):
- Plan 03: [Name] - [Brief description] (depends on: 01)

Wave 3 (after Wave 2):
- Plan 04: [Name] - [Brief description] (depends on: 03)

Total: [N] plans in [W] waves
Estimated commits: [N]

Review the plans? Or ready to execute?
```

---

## Output

```
.planning/phases/
├── {NN}-CONTEXT.md      # (from discuss-phase)
├── {NN}-RESEARCH.md     # Research findings
├── {NN}-01-PLAN.md      # First task plan
├── {NN}-02-PLAN.md      # Second task plan
└── ...
```

## Next Step

Update `.planning/STATE.md`:
```markdown
## Current Phase
Phase: [N]
Status: PLANNED
Plans: [list of plan files]
Waves: [wave structure]

## Next Action
Run: execute-phase [N]
```

Tell user:
```
Phase [N] planned!

Created [X] plans in [Y] waves:
[Wave breakdown]

Next: Run 'execute-phase [N]' to build.

Each plan will:
1. Execute in fresh context (full 200k tokens)
2. Create atomic git commit
3. Verify against acceptance criteria

Ready to execute?
```

---
name: gsd-discuss-phase
description: "Capture user preferences and decisions before planning a phase"
parent_skill: gsd
---

# GSD: Discuss Phase

Capture user preferences for a phase BEFORE research and planning. This shapes what gets researched and how plans are written.

## Prerequisites

- `.gsd/ROADMAP.md` exists
- Phase number specified or inferred from STATE.md

## Why This Step Matters

The roadmap has 1-2 sentences per phase. That's not enough context to build what you imagine. This step:

1. Identifies gray areas based on what's being built
2. Asks your preferences for each area
3. Creates CONTEXT.md that guides research and planning

**Skip it** → reasonable defaults
**Use it** → your vision implemented

## Workflow

### Step 1: Load Phase Context

**Actions:**

1. Read `.gsd/ROADMAP.md` to get phase details
2. Read `.gsd/REQUIREMENTS.md` for requirement details
3. Read `.gsd/CODEBASE.md` if exists (for patterns to follow)
4. Identify the phase number (ask if not specified)

---

### Step 2: Identify Gray Areas

**Goal:** Find decisions that aren't specified but matter.

**Analyze phase requirements and identify gray areas by category:**

| Feature Type | Gray Areas to Explore |
|--------------|----------------------|
| **UI/Visual** | Layout, density, spacing, colors, empty states, loading states, responsive behavior |
| **Forms** | Validation timing, error display, field order, required vs optional, defaults |
| **Lists/Tables** | Pagination vs infinite scroll, sorting options, filtering, empty state, bulk actions |
| **API/Backend** | Response format, error codes, rate limiting, authentication, versioning |
| **CLI** | Flag names, output format, verbosity levels, error messages |
| **Data** | Schema decisions, indexing, relationships, constraints, defaults |
| **Content** | Tone, structure, length, formatting, organization |
| **Integration** | Protocol choice, retry behavior, timeout handling, fallbacks |

**Select 3-5 most relevant categories for this phase.**

---

### Step 3: Question Each Area

**Goal:** Capture explicit decisions.

For each gray area category:

```
**[Category Name]**

For [specific feature], I need to decide:

1. [Decision 1]?
   - Option A: [description]
   - Option B: [description]
   - Option C: [description]

2. [Decision 2]?
   ...

What are your preferences?
```

**Questioning Rules:**
- Present 2-4 options per decision
- Include "no preference / you decide" as valid option
- Ask one category at a time
- Capture reasoning, not just choice

**⚠️ STOPPING POINT** after each category - wait for user response.

---

### Step 4: Create Context Document

**Goal:** Document all decisions for planning.

Create `.gsd/phases/{NN}-CONTEXT.md`:

```markdown
# Phase [N] Context

## Overview
**Phase:** [Name]
**Requirements:** [REQ-XXX, REQ-YYY]
**Goal:** [From roadmap]

## Decisions

### [Category 1]
**Decision:** [What was decided]
**Rationale:** [Why user chose this]
**Implications:** [What this means for implementation]

### [Category 2]
...

## Constraints
- [Any constraints identified]

## Open Questions
- [Anything still undecided - planner should research]

## Patterns to Follow
- [From CODEBASE.md if applicable]
```

---

### Step 5: Confirm and Proceed

**⚠️ MANDATORY STOPPING POINT**

Present summary:
```
Phase [N] context captured:

Decisions made:
- [Category 1]: [summary]
- [Category 2]: [summary]
...

Open questions for research:
- [Question 1]
...

Does this capture your preferences? Ready to proceed to planning?
```

---

## Output

```
.gsd/phases/
└── {NN}-CONTEXT.md    # Decisions for phase N
```

## Next Step

Update `.gsd/STATE.md`:
```markdown
## Current Phase
Phase: [N]
Status: CONTEXT_COMPLETE

## Next Action
Run: plan-phase [N]
```

Tell user:
```
Context captured for Phase [N]!

Next: Run 'plan-phase [N]' to research and create implementation plans.

The planner will:
1. Research based on your decisions
2. Create 2-4 atomic task plans
3. Validate plans against requirements

Ready to plan?
```

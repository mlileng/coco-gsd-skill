---
name: gsd-execute-phase
description: "Execute planned tasks in waves with fresh context per task"
parent_skill: gsd
---

# GSD: Execute Phase

Execute planned tasks with fresh context for each plan. Maximizes quality by avoiding context rot.

## Prerequisites

- `.planning/phases/{NN}-*-PLAN.md` files exist (from plan-phase)
- Phase number specified or inferred from STATE.md

## Why Fresh Context?

After ~100k tokens of conversation, quality degrades:
- Forgetting earlier instructions
- Inconsistent patterns
- Missing requirements

**Solution:** Each plan executes in fresh context with:
- Full 200k token budget
- All relevant files loaded fresh
- No stale conversation history

## Workflow

### Step 0: Resolve Project Directory

**Goal:** Find the GSD project to work with.

**Detection order:**
1. Check if user specified path: `in /path`, `for /path`, `at /path`, `--project /path`
2. Check if `.planning/STATE.md` exists in cwd → read and use PROJECT_PATH from it
3. Walk UP from cwd looking for `.planning/STATE.md` → read PROJECT_PATH
4. **Error:** "No GSD project found. Run 'gsd new-project' first or specify path."

**Once resolved:**
- Verify `{PROJECT_PATH}/.planning/phases/{NN}-*-PLAN.md` files exist
- All file operations use `{PROJECT_PATH}/.planning/...`
- When launching sub-agents, ALWAYS include: `Project directory: {PROJECT_PATH}`

---

### Step 1: Load Execution Context

**Actions:**

1. Read `.planning/STATE.md` to get current phase
2. List `.planning/phases/{NN}-*-PLAN.md` files
3. Identify wave structure from plan metadata
4. Determine which plans are completed (check git history)

**Build execution queue:**
```
Wave 1: [Plans with no dependencies]
Wave 2: [Plans depending on Wave 1]
Wave 3: [Plans depending on Wave 2]
```

---

### Step 2: Execute Wave

**For each wave:**

**If wave has single plan:**
→ Execute directly in current context

**If wave has multiple plans:**
→ Launch parallel Task agents, one per plan

**Parallel Execution Pattern:**

```
For each plan in wave (parallel):

Task tool (subagent_type=general-purpose):
prompt: |
  Execute this GSD plan with fresh context.
  
  ## Plan
  [Full content of {NN}-{MM}-PLAN.md]
  
  ## Codebase Context
  [Relevant content from CODEBASE.md]
  
  ## Requirements
  [Relevant requirements from REQUIREMENTS.md]
  
  ## Instructions
  1. Read all files mentioned in the plan
  2. Implement each task in order
  3. Verify against acceptance criteria
  4. Create atomic commit with message from plan
  5. Report completion status
  
  ## Important
  - Follow patterns exactly as specified
  - If blocked, document WHY and return
  - Do not modify files outside plan scope
  - Commit message MUST match plan template
```

---

### Step 3: Verify Wave Completion

**After each wave:**

1. **Check agent results:**
   - Did all plans complete?
   - Any plans blocked? Why?
   - Any plans with errors?

2. **Verify git state:**
   - Expected commits present?
   - No uncommitted changes?

3. **Run tests (if applicable):**
   ```
   If project has tests:
   - Run test suite
   - Report any failures
   - Determine if failures block next wave
   ```

**If plan failed:**
```
Plan [NN-MM] failed:
- Reason: [why it failed]
- Blocker: [what's blocking]

Options:
1. Fix blocker and retry plan
2. Skip plan and note as incomplete
3. Abort phase execution

How would you like to proceed?
```

**⚠️ STOPPING POINT if failures occur**

---

### Step 4: Progress to Next Wave

**Only after all plans in current wave complete:**

```
Wave [W] complete!
- [X] plans executed
- [Y] commits created
- Tests: [PASS/FAIL/SKIPPED]

Proceeding to Wave [W+1]...
```

Repeat Steps 2-4 for each wave.

---

### Step 5: Phase Completion

**After all waves complete:**

1. **Update STATE.md:**
   ```markdown
   ## Current Phase
   Phase: [N]
   Status: COMPLETE
   
   ## Completed Phases
   - Phase [N]: [date] - [summary]
   
   ## Next Action
   Run: discuss-phase [N+1]
   ```

2. **Generate summary:**
   ```
   Phase [N] Complete!
   
   Executed: [X] plans in [Y] waves
   Commits: [list of commit hashes with messages]
   
   Files changed:
   - [file1]: [what changed]
   - [file2]: [what changed]
   
   Requirements satisfied:
   - [x] REQ-XXX: [name]
   - [x] REQ-YYY: [name]
   
   Tests: [PASS/FAIL/SKIPPED]
   ```

**⚠️ MANDATORY STOPPING POINT**

Ask:
```
Phase [N] complete! Ready for Phase [N+1]?

Options:
1. Run 'discuss-phase [N+1]' to continue
2. Review what was built first
3. Run tests/verification
4. Stop here for now
```

---

## Execution Modes

### Interactive Mode (Default)
- Pause after each wave
- Show progress updates
- Allow intervention on failures

### Autonomous Mode
- Execute all waves without pausing
- Only stop on failures
- Compile full report at end

**Ask user which mode:**
```
Execute Phase [N]:
- [X] plans in [Y] waves

Mode:
1. Interactive - Pause after each wave (recommended)
2. Autonomous - Run all waves, stop only on failure

Which mode?
```

---

## Error Handling

### Build Errors
```
1. Capture full error output
2. Identify which plan caused error
3. Present options:
   - Fix error in current context
   - Create new plan for fix
   - Abort and rollback
```

### Test Failures
```
1. Identify which tests failed
2. Determine if failure is:
   - Expected (test needs update)
   - Bug in implementation
   - Environmental issue
3. Present options:
   - Fix in current wave
   - Add fix to next wave
   - Abort phase
```

### Git Conflicts
```
1. Do NOT proceed with conflicts
2. Show conflict details
3. Options:
   - Resolve conflicts manually
   - Abort and reset
```

---

## Output

**During execution:**
- Progress updates per wave
- Commit confirmations
- Test results

**After completion:**
- Updated `.planning/STATE.md`
- Summary of all changes
- Next steps

---

## Next Step

```
Phase [N] execution complete!

What's next:
1. 'discuss-phase [N+1]' - Start next phase
2. 'gsd status' - Review overall progress
3. Manual review - Test the implementation

Your choice?
```

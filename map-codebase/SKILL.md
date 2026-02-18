---
name: gsd-map-codebase
description: "Analyze existing codebase before starting GSD project"
parent_skill: gsd
---

# GSD: Map Codebase

Analyze an existing codebase to understand architecture, patterns, conventions, and concerns before adding new features.

## When to Use

- Before `new-project` when adding to existing code
- When you need to understand unfamiliar codebase
- Before major refactoring

## Workflow

### Step 1: Structural Analysis

**Goal:** Understand project layout and tech stack.

**Actions:**

1. **Explore directory structure:**
   ```
   Use Glob tool to find key files:
   - package.json, pyproject.toml, Cargo.toml (dependencies)
   - docker-compose.yml, Dockerfile (infrastructure)
   - .env.example, config/ (configuration)
   - README.md, docs/ (documentation)
   ```

2. **Identify tech stack:**
   - Languages used
   - Frameworks
   - Databases
   - External services

3. **Map directory purposes:**
   ```
   src/           → [purpose]
   lib/           → [purpose]
   tests/         → [purpose]
   scripts/       → [purpose]
   ```

---

### Step 2: Architecture Analysis

**Goal:** Understand how components connect.

**Launch parallel Explore agents:**

```
Agent 1: "Find all API endpoints and their handlers"
Agent 2: "Find database models and schemas"
Agent 3: "Find main entry points and initialization"
Agent 4: "Find configuration and environment handling"
```

**Document:**
- Entry points
- Data flow
- Service boundaries
- External integrations

---

### Step 3: Convention Analysis

**Goal:** Extract coding patterns to follow.

**Analyze:**

1. **Naming conventions:**
   - File naming (kebab-case, snake_case, PascalCase)
   - Function/method naming
   - Variable naming

2. **Code organization:**
   - How are modules structured?
   - Where do tests live?
   - How is configuration handled?

3. **Patterns used:**
   - Error handling approach
   - Logging conventions
   - Authentication patterns
   - State management

---

### Step 4: Concern Mapping

**Goal:** Identify areas that need careful handling.

**Look for:**

1. **Technical debt:**
   - TODO/FIXME comments
   - Deprecated patterns
   - Known issues in docs

2. **Sensitive areas:**
   - Security-critical code
   - Performance-critical paths
   - Complex business logic

3. **Integration points:**
   - External API calls
   - Database operations
   - Third-party services

---

### Step 5: Create Codebase Map

**Goal:** Produce reference document for planning.

Create `.gsd/CODEBASE.md`:

```markdown
# Codebase Map

## Tech Stack
- **Language:** [language] [version]
- **Framework:** [framework]
- **Database:** [database]
- **Infrastructure:** [docker/k8s/serverless]

## Directory Structure
```
[annotated tree]
```

## Architecture
[Component diagram or description]

## Key Patterns
### Error Handling
[How errors are handled]

### Authentication
[Auth approach]

### Data Access
[ORM/query patterns]

## Conventions
### Naming
- Files: [convention]
- Functions: [convention]
- Variables: [convention]

### Code Organization
[How code is organized]

## Concerns
### Technical Debt
- [Issue 1]
- [Issue 2]

### Sensitive Areas
- [Area 1]: [why sensitive]

## Entry Points
- [Entry 1]: [purpose]
- [Entry 2]: [purpose]
```

---

## Output

```
.gsd/
└── CODEBASE.md    # Complete codebase analysis
```

## Next Step

Tell user:
```
Codebase mapped! Key findings:
- Tech stack: [summary]
- Architecture: [summary]
- [N] patterns identified
- [N] areas of concern noted

This context will inform planning. Ready to run 'new-project'?
```

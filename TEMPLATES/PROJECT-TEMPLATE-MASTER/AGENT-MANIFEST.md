# AGENT-MANIFEST: [PROJECT-SPECIFIC - Your Project]

**Version:** 2.0
**Status:** Orchestrator-Driven Selection
**Purpose:** List orchestrators and agents that can help your project

---

## ORCHESTRATOR METHODOLOGY

Instead of a static agent list, use intelligent orchestrators to SELECT agents based on each task.

**Primary Orchestrators (Always Active):**

**1. Context Manager Agent**

- **Role:** Load memory graph + historical context
- **Activation:** Every session start
- **Tasks:** Execute memory queries, load entities/relations, prevent drift

**2. Task Decomposition Expert Agent**

- **Role:** Break down tasks, identify which agents help
- **Activation:** Before major work
- **Tasks:** Analyze task, decompose into steps, propose agent sequence

---

## SUB-AGENTS AVAILABLE (Optional - Orchestrators Activate as Needed)

[PROJECT-SPECIFIC - Remove agents you don't have. Keep only what's available.]

### Pattern Recognition Agents

- [ ] **Pattern Recognition Agent** — Find repeating patterns/themes

  - When used: Analyzing feedback, identifying trends, finding common issues
  - Your project need: [Does your project need this? Yes/No/Maybe]

- [ ] **Error Detective Agent** — Find inconsistencies, contradictions
  - When used: Quality checking, finding duplicates, catching conflicts
  - Your project need: [Does your project need this? Yes/No/Maybe]

### Document & Format Agents

- [ ] **Document Formatter Agent** — Markdown consistency, formatting

  - When used: Every file update, ensuring consistency
  - Your project need: [Does your project need this? Yes/No/Maybe]

- [ ] **Timeline/Timestamp Manager Agent** — Date/time tracking
  - When used: Chronological ordering, timezone handling, deadline tracking
  - Your project need: [Does your project need this? Yes/No/Maybe]

### Analysis & Verification Agents

- [ ] **Source Analysis Agent** — Check completeness, find gaps

  - When used: Before finalizing documents, quality verification
  - Your project need: [Does your project need this? Yes/No/Maybe]

- [ ] **Session Resume Agent** — Load context after `/compact`
  - When used: After conversations auto-compact
  - Your project need: [Does your project need this? Yes/No/Maybe]

### Custom Agents (Your Team)

[PROJECT-SPECIFIC - List any custom agents your team has]

- [ ] **[Custom Agent Name]** — [What it does]
  - When used: [When would you activate this?]
  - Your project need: [Yes/No/Maybe]

---

## ORCHESTRATOR DECISION TREE

When a task arrives, orchestrators follow this path:

```
Task Input: [What needs to be done?]
     ↓
[Context Manager] Load memory graph
     ↓
[Task Decomposition] Break into steps
     ↓
[Propose]: "I'll activate: [Agents]. Ready?"
     ↓
[User]: Approve
     ↓
[Agents] Execute in sequence
     ↓
Result
```

---

## ORCHESTRATOR RULES (Locked In)

1. **Context Manager ALWAYS runs first** — Load memory before work
2. **Task Decomposition ALWAYS comes second** — Plan before executing
3. **Sub-agents ONLY run with orchestrator approval** — Never rogue activation
4. **Approval gates ALWAYS respected** — Pause for user confirmation
5. **SESSION-STATE ALWAYS updated** — Checkpoint saves progress

---

## WHAT ORCHESTRATORS SHOULD NEVER DO

❌ Activate agents without proposing first
❌ Skip approval gates
❌ Proceed without user confirmation
❌ Modify files without asking
❌ Share with external parties without permission

---

## TESTING ORCHESTRATORS

After setting this up, test:

- [ ] Does Context Manager load all memory queries?
- [ ] Does Task Decomposition break tasks correctly?
- [ ] Do agents run in right order?
- [ ] Do approval gates work?

If any test fails, update this file and re-test.

---

## AGENT ACTIVATION LOG

Track which agents have been used:

| Date   | Task   | Agents Activated | Result   | Notes   |
| ------ | ------ | ---------------- | -------- | ------- |
| [DATE] | [Task] | [Agents]         | [Result] | [Notes] |

---

**Created by:** [You or Claude Code]
**For:** [Your Project Name]
**Canonical Location:** `/[your-project]/bootstrap/AGENT-MANIFEST.md`

**Key Principle:** Orchestrators decide. Users approve. Agents execute.

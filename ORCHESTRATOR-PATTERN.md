# ORCHESTRATOR PATTERN - How Smart Agent Selection Works

**Version:** 2.0
**Purpose:** Understand how orchestrators intelligently select helper agents
**Status:** Conceptual + practical reference
**For:** Teams using or designing agent workflows

---

## Core Concept: Orchestrator Intelligence

**Problem:** You have 20+ agents available but don't know which ones to use for your project.

**Solution:** Two **orchestrators** intelligently decide which agents help, based on the task.

---

## The Two Primary Orchestrators

### Orchestrator 1: Context Manager

**Role:** Load historical context, prevent drift

**Questions it asks:**

- What happened in previous sessions?
- What knowledge do we need to remember?
- What entities/relations are in our memory graph?

**What it does:**

1. Execute 5 memory queries (you define these)
2. Load all historical knowledge sources
3. Build entity map (people, timeline, patterns, evidence)
4. Display context to user: "Context loaded: 7 entities, 11 relations, X patterns"

**Example in Action:**

```
Task: "Consolidate today's feedback into the design timeline"

Context Manager:
- Query 1: Load previous stakeholder feedback
- Query 2: Load design iteration history
- Query 3: Load approval log
- Query 4: Load brand guidelines
- Query 5: Load key dates/deadlines
→ Result: "Context loaded. 5 stakeholder meetings, 3 design versions, 2 approvals."
```

---

### Orchestrator 2: Task Decomposition Expert

**Role:** Break work into steps, identify which helpers are needed

**Questions it asks:**

- What steps does this task require?
- Which agents specialize in each step?
- In what order should agents run?

**What it does:**

1. Analyze incoming task
2. Break into 3-5 sub-steps
3. Identify which agents could help each step
4. Propose agent sequence
5. Wait for user approval before running

**Example in Action:**

```
Task: "Consolidate feedback and cross-reference with brand guidelines"

Task Decomposition Expert breaks it down:
- Step 1: Parse feedback (extract key points)
  → Agent: Document Formatter (organize text)
- Step 2: Identify patterns (what themes repeat?)
  → Agent: Pattern Recognition (find recurring feedback)
- Step 3: Cross-reference with guidelines (does it match brand?)
  → Agent: Source Analysis (check for consistency)
- Step 4: Update timeline (add to knowledge source)
  → Agent: Document Formatter (markdown consistency)

Proposes: "Activating: Document Formatter → Pattern Recognition → Source Analysis → Document Formatter"
```

---

## The Decision Tree

When a task arrives, orchestrators follow this path:

```
Task Input: "Consolidate Jan feedback and check against brand"
     ↓
[Context Manager]
"What context do I need?"
→ Execute 5 memory queries
→ Load stakeholder feedback history
→ Load brand guidelines reference
→ Load previous design iterations
→ Load approval log
     ↓
[Task Decomposition Expert]
"What steps are needed?"
→ Step 1: Parse feedback (Document Formatter)
→ Step 2: Find patterns (Pattern Recognition)
→ Step 3: Check brand match (Source Analysis)
→ Step 4: Update files (Document Formatter)
     ↓
[Claude to User]
"I'll activate: Document Formatter → Pattern Recognition → Source Analysis
Ready to proceed?"
     ↓
[User Approval]
"Yes, go ahead"
     ↓
[Agents Execute in Sequence]
Document Formatter → Pattern Recognition → Source Analysis → Document Formatter
     ↓
[Result]
"Feedback consolidated. 3 patterns found. 2 brand mismatches identified. Ready to review?"
```

---

## Sub-Agents Available for Selection

These agents can be activated by orchestrators as needed:

| Agent                   | Function                                 | When Used           |
| ----------------------- | ---------------------------------------- | ------------------- |
| **Document Formatter**  | Markdown consistency, formatting cleanup | Every file update   |
| **Pattern Recognition** | Find repeating patterns, frameworks      | Analysis tasks      |
| **Error Detective**     | Find inconsistencies, contradictions     | Quality checks      |
| **Source Analysis**     | Document gaps, completeness checks       | Before finalizing   |
| **Timeline Manager**    | Date/time consistency, ordering          | Chronological tasks |
| **Session Resume**      | Load context after interruption          | After `/compact`    |
| **Custom Agents**       | Project-specific (your team's agents)    | As defined by team  |

---

## How Orchestrators Choose Agents

### Rule 1: Context Manager Always Runs First

**Why?** Can't act on a task without knowing project history.
**Never skip:** Load memory queries before anything else.

### Rule 2: Task Decomposition Always Comes Second

**Why?** Need to plan before executing.
**Never skip:** Break task into steps before activating agents.

### Rule 3: Specialized Agents Only Run with Approval

**Why?** Prevent accidental agent activation.
**Never do:** Activate agents without user knowing.

### Rule 4: Approval Gates Respected Between Agents

**Why?** User needs to approve at critical moments.
**Never skip:** If a gate is triggered, pause for user confirmation.

---

## Example: Design Project Workflow

**Task:** "Review stakeholder feedback and prepare design direction recommendation"

```
INPUT: User provides feedback from 3 stakeholder meetings

[Context Manager]
→ Query 1: Previous stakeholder feedback (5 meetings total)
→ Query 2: Design iteration history (3 versions shown)
→ Query 3: Brand guidelines (what's required)
→ Query 4: Approval decisions (what's been approved)
→ Query 5: Key dates (deadline in 10 days)
RESULT: "Context loaded. 8 total feedback items, 3 design versions, 2 approved directions."

[Task Decomposition Expert]
→ Step 1: Parse new feedback (3 meetings, ~15 comments)
→ Step 2: Compare to brand (match/mismatch check)
→ Step 3: Consolidate insights (themes + patterns)
→ Step 4: Prepare recommendation (what should we do?)
→ Step 5: Update knowledge sources (add to feedback log)

AGENTS NEEDED: Document Formatter (step 1+5), Pattern Recognition (step 3), Source Analysis (step 2)

PROPOSES: "I'll consolidate feedback → check brand alignment → find themes → prepare recommendation. Ready?"

[User]: "Yes, go ahead"

[Document Formatter] Parses feedback into structured format
→ [Pattern Recognition] Identifies themes: "3 want modern, 1 wants traditional, 2 neutral"
→ [Source Analysis] Checks brand alignment: "Modern aligns with brand. Traditional doesn't."
→ [Document Formatter] Updates STAKEHOLDER-FEEDBACK.md

[Gate Check] "Before recommending design direction, show summary for approval?"
[User]: "Looks good. Recommend modern direction."

[Result Delivered]
"Consolidation complete:
- 3 modern preference, 1 traditional, 2 neutral
- Modern aligns with brand guidelines
- Recommendation: Proceed with modern direction
- Added to STAKEHOLDER-FEEDBACK.md
- Ready for design team?"
```

---

## Example: Tech Project Workflow

**Task:** "Review code changes and verify API integration completeness"

```
INPUT: User has new code changes to consolidate

[Context Manager]
→ Query 1: Requirements (what was spec'd?)
→ Query 2: Code quality standards (what's required?)
→ Query 3: API specifications (what's the endpoint?)
→ Query 4: Previous integration notes (what worked/failed?)
→ Query 5: Testing requirements (what needs testing?)
RESULT: "Context loaded. 8 requirements, 5 code quality rules, 3 API endpoints, 2 previous issues."

[Task Decomposition Expert]
→ Step 1: Review code changes (are they complete?)
→ Step 2: Check requirements match (do changes meet spec?)
→ Step 3: Verify API integration (endpoints correct?)
→ Step 4: Identify quality issues (code quality OK?)
→ Step 5: Note integration status (what's complete? what's pending?)

AGENTS NEEDED: Source Analysis (steps 2+4), Error Detective (step 3), Document Formatter (step 5)

[Source Analysis] Checks requirements against code changes
→ [Error Detective] Finds API mismatches: "Endpoint 1 matches, Endpoint 2 missing, Endpoint 3 wrong format"
→ [Source Analysis] Verifies code quality: "2 quality issues found"
→ [Document Formatter] Updates INTEGRATION-LOG.md

[Gate Check] "Before marking integration complete, verify all endpoints are correct?"
[User]: "Actually, Endpoint 2 was deferred. Mark as in-progress, not complete."

[Result Delivered]
"Integration review complete:
- 3 requirements met
- 1 requirement deferred (Endpoint 2)
- 2 code quality issues flagged (need cleanup)
- Updated INTEGRATION-LOG.md
- Next: Code review before merge. Ready?"
```

---

## Orchestrator Rules (Locked In)

1. **Context Manager ALWAYS runs first** — Load memory before any work
2. **Task Decomposition ALWAYS comes second** — Plan before executing
3. **Specialized agents ONLY run with orchestrator approval** — No rogue activation
4. **Approval gates ALWAYS respected** — User must confirm at critical moments
5. **SESSION-STATE ALWAYS updated** — Checkpoint saves progress

---

## Why This Pattern Works

### Problem It Solves

- ❌ Without orchestrators: "Which agent should I use? I have 20 available."
- ✅ With orchestrators: "I'll analyze, decide, and propose which agents help."

### Result

- **Intelligent selection** — Right agents for right task
- **Transparent process** — User sees why agents are chosen
- **Flexible application** — Works across all project types (design, tech, operations)
- **Easy to extend** — Add new agents, orchestrators automatically consider them

---

## Customizing Orchestrators for Your Project

### Step 1: Define Your Memory Queries

**What does Context Manager need to know about YOUR project?**

- Design: Stakeholder feedback history? Brand guidelines?
- Tech: Requirements? Previous issues? Test results?
- Operations: Task history? People involved? Deadlines?

### Step 2: Define Your Task Patterns

**What kinds of tasks does your project typically have?**

- Design: "Consolidate feedback", "Prepare mockup", "Get approval"
- Tech: "Integrate API", "Fix bug", "Optimize performance"
- Operations: "Complete task", "Document process", "Prepare report"

### Step 3: Map Agents to Steps

**Which agents help each task pattern?**

- Every design consolidation: Document Formatter + Pattern Recognition
- Every code review: Source Analysis + Error Detective
- Every report: Document Formatter + Timeline Manager

### Step 4: Set Approval Gates

**Where do orchestrators need user approval?**

- Before specialist agents run? (Yes)
- Before sharing results externally? (Yes)
- After each step? (Maybe, depends on risk)

---

## Testing Orchestrators

After setting them up:

1. **Does Context Manager load all memory queries?** (Test it)
2. **Does Task Decomposition break tasks correctly?** (Test it)
3. **Do agents run in the right order?** (Test it)
4. **Does user approval work at gates?** (Test it)

**If something's wrong:** Update the agent definitions and test again.

---

## Orchestrator Anti-Patterns (Avoid These)

❌ **Anti-Pattern 1:** Context Manager loads unnecessary context

- **Fix:** Only query what's actually needed for the project

❌ **Anti-Pattern 2:** Task Decomposition creates too many steps (5+)

- **Fix:** Keep steps to 3-5 maximum

❌ **Anti-Pattern 3:** Agents activate without user knowing

- **Fix:** Always show "I'll activate: [agents]" and wait for approval

❌ **Anti-Pattern 4:** Approval gates ignored

- **Fix:** Orchestrators PAUSE at every gate, never skip

---

**Version:** 2.0
**For:** Understanding and customizing orchestrator workflows
**Canonical Location:** `PROJECT-BOOTSTRAP-SYSTEM-v2/ORCHESTRATOR-PATTERN.md`

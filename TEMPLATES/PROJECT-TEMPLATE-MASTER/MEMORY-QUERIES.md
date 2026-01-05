# MEMORY-QUERIES: [PROJECT-SPECIFIC - Your Project]

**Version:** 2.0
**Purpose:** 3-5 queries to load your project context every session
**Status:** Execute these queries automatically after BOOTSTRAP-PROTOCOL loads

---

## HOW THIS WORKS

Every session, Context Manager Agent executes these queries to load project history.

You define what needs to be remembered. Claude executes the queries.

Result: Full project context loads automatically (zero drift).

---

## QUERY 1: [PROJECT-SPECIFIC - Timeline Query]

**Purpose:** When did things happen? Establish chronological foundation.

**What to Query:**
[PROJECT-SPECIFIC - What timeline information matters?]

**Examples:**

- Design: "All stakeholder meetings + feedback dates + approval dates"
- Tech: "All integration milestones + completed endpoints + pending work"
- Operations: "All task completions + phase transitions + deadline tracking"

**Expected Result:**
[PROJECT-SPECIFIC - What should be loaded?]

**Example:**

```
Timeline loaded:
- Jan 5: Sarah gave feedback (modern preference)
- Jan 8: Design direction approved (modern)
- Jan 10: Design kickoff scheduled
- Jan 20: Design deadline
```

**Files That Contain This:**
[PROJECT-SPECIFIC - Which knowledge source files?]

**Verification Check:**
[PROJECT-SPECIFIC - How do you know this loaded correctly?]

---

## QUERY 2: [PROJECT-SPECIFIC - Pattern/Analysis Query]

**Purpose:** What patterns, themes, or trends have emerged?

**What to Query:**
[PROJECT-SPECIFIC - What patterns matter in your project?]

**Examples:**

- Design: "Stakeholder preferences (modern vs. traditional), brand alignment"
- Tech: "Common bugs, performance bottlenecks, integration issues"
- Operations: "Process bottlenecks, recurring delays, common blockers"

**Expected Result:**
[PROJECT-SPECIFIC - What should be identified?]

**Example:**

```
Patterns identified:
- Stakeholder preference: 3 want modern, 1 traditional, 2 neutral
- Brand alignment: Modern aligns with brand, traditional doesn't
- Common feedback: "Too corporate" appears in 3 meetings
```

**Files That Contain This:**
[PROJECT-SPECIFIC - Which knowledge source files?]

**Verification Check:**
[PROJECT-SPECIFIC - How do you know these patterns are real?]

---

## QUERY 3: [PROJECT-SPECIFIC - Evidence/Artifacts Query]

**Purpose:** What proof, deliverables, or supporting materials exist?

**What to Query:**
[PROJECT-SPECIFIC - What evidence matters?]

**Examples:**

- Design: "Design files, mockup versions, approved assets"
- Tech: "Code commits, test results, deployment logs"
- Operations: "Documentation, process flows, sign-offs"

**Expected Result:**
[PROJECT-SPECIFIC - What should be cataloged?]

**Example:**

```
Evidence/Artifacts:
- Mockup v1: Location [path], status: Draft
- Mockup v2: Location [path], status: Approved by Sarah
- Design guidelines: Location [path], reference document
```

**Files That Contain This:**
[PROJECT-SPECIFIC - Which knowledge source files?]

**Verification Check:**
[PROJECT-SPECIFIC - How do you know artifacts are tracked?]

---

## QUERY 4: [PROJECT-SPECIFIC - People/Approvals Query]

**Purpose:** Who's involved? Who approved what?

**What to Query:**
[PROJECT-SPECIFIC - What about people matters?]

**Examples:**

- Design: "Who's involved (stakeholders, designers), who approved what"
- Tech: "Who reviewed code, who approved merges, who deployed"
- Operations: "Who completed tasks, who gave approvals, contact info"

**Expected Result:**
[PROJECT-SPECIFIC - What should be loaded?]

**Example:**

```
People & Approvals:
- Sarah (Stakeholder): Provided feedback, approved modern direction
- Mike (Designer): Creating mockups based on Sarah's feedback
- You (Project Lead): Coordinating between Sarah and Mike

Approval chain:
- Jan 5: Sarah approved modern direction
- Jan 10: Ready for design kickoff
```

**Files That Contain This:**
[PROJECT-SPECIFIC - Which knowledge source files?]

**Verification Check:**
[PROJECT-SPECIFIC - How do you know approvals are tracked?]

---

## OPTIONAL QUERY 5: [PROJECT-SPECIFIC - Custom Query]

**Purpose:** [PROJECT-SPECIFIC - What else matters for your project?]

**What to Query:**
[PROJECT-SPECIFIC - Describe your custom query]

**Expected Result:**
[PROJECT-SPECIFIC - What should be loaded?]

**Files That Contain This:**
[PROJECT-SPECIFIC - Which knowledge source files?]

**Verification Check:**
[PROJECT-SPECIFIC - How do you know this loaded correctly?]

---

## QUERY EXECUTION CHECKLIST

Every session, Context Manager executes these in order:

- [ ] Query 1: [Name] → Loaded [X] items
- [ ] Query 2: [Name] → Loaded [X] items
- [ ] Query 3: [Name] → Loaded [X] items
- [ ] Query 4: [Name] → Loaded [X] items
- [ ] Query 5 (Optional): [Name] → Loaded [X] items

**Result:** Full context loaded. Ready to prevent drift.

---

## WHAT CONTEXT MANAGER DISPLAYS AFTER QUERIES

After executing all queries, Context Manager shows:

```
✅ Knowledge Graph Loaded:
  - [Query 1 result summary]
  - [Query 2 result summary]
  - [Query 3 result summary]
  - [Query 4 result summary]
  - [Query 5 result summary]

📍 Current Status: [Last checkpoint from SESSION-STATE]

Ready to proceed? (Y/N/Modify)
```

---

## IF A QUERY FAILS

If a query doesn't return expected results:

1. **Check:** Is the knowledge source file updated? (Claude maintains it)
2. **Check:** Is the file named correctly? (Matches CLAUDE.md reference)
3. **Check:** Is the query description accurate? (Does it match actual content?)
4. **Fix:** Update the query description to match what's actually in files

---

**Created by:** [You or Claude Code]
**For:** [Your Project Name]
**Canonical Location:** `/[your-project]/bootstrap/MEMORY-QUERIES.md`

**Remember:** Queries = Context. Context = No drift. No drift = Accurate work.

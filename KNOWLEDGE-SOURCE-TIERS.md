# KNOWLEDGE SOURCE TIERS - Which Files You Need to Maintain

**Version:** 2.0
**Purpose:** Choose which knowledge sources your project needs
**Status:** Framework + decision guide
**How to Use:** Pick tiers 1-4, create those files, let Claude maintain them

---

## What Are Knowledge Sources?

Knowledge sources are the **files Claude maintains** to remember your project.

Instead of relying on Claude's memory, these files are your **source of truth.**

Bootstrap requires you maintain them; Claude reads them every session.

---

## The Four Tiers (Pick What You Need)

### 🟢 TIER 1: TIMELINE (Almost All Projects)

**Question:** Do you need to track what's happened over time?

**Answer:** YES (almost always)

**What it tracks:**

- When things happened (dates, times, sequence)
- What you did (actions taken, decisions made)
- Who was involved (people, roles)
- Status (complete, pending, blocked)

**File name ideas:**

- DAILY-TIMELINE.md (projects with daily updates)
- PROJECT-LOG.md (projects with phases)
- TASK-HISTORY.md (projects with task completion)
- INCIDENT-LOG.md (projects tracking incidents)

**What gets stored:**

```markdown
## [Date] - [Incident/Task/Phase]

**What happened:** [Brief description]
**People involved:** [Who was involved?]
**Status:** [Complete/Pending/Blocked]
**Next:** [What's next?]
```

**Example entries:**

- **Design project:** "Jan 5 - Stakeholder meeting: Approved modern direction"
- **Tech project:** "Jan 5 - API Endpoint 1 integration complete"
- **Operations:** "Jan 5 - Process documentation finalized"

✅ **Include TIER 1 if:** You have any time-based tracking

---

### 🟡 TIER 2: PATTERNS/ANALYSIS (Depends on Project)

**Question:** Do you need to identify patterns, themes, or repeating behaviors?

**Answer:** MAYBE (yes if analysis matters)

**When you need it:**

- Design: Stakeholder preferences (what do they like?)
- Tech: Common bugs (what breaks repeatedly?)
- Operations: Bottlenecks (what slows things down?)
- E-commerce: Sales patterns (what drives orders?)

**File name ideas:**

- PATTERN-ANALYSIS.md (analyzing frameworks)
- STAKEHOLDER-PREFERENCES.md (what stakeholders want)
- CODE-QUALITY-ISSUES.md (recurring bugs)
- PROCESS-BOTTLENECKS.md (what slows down work)

**What gets stored:**

```markdown
## [Pattern Name]

**Instances:** [How many times has this happened?]
**Examples:** [Specific examples of pattern]
**Impact:** [Why does this matter?]
**Counter-measures:** [How do we address it?]
```

**Example entries:**

- **Design:** "Stakeholders prefer modern. Instances: 3/4 meetings. Impact: Guides direction."
- **Tech:** "API timeout on endpoint 2. Instances: 2 bugs. Impact: Production risk."
- **Operations:** "Documentation approval delays. Instances: Every release. Impact: 2 day delay."

✅ **Include TIER 2 if:** Your project benefits from pattern recognition

---

### 🟠 TIER 3: EVIDENCE/ARTIFACTS (High-Risk Projects)

**Question:** Do you need to track proof, documents, or supporting materials?

**Answer:** MAYBE (yes if accuracy/proof matters)

**When you need it:**

- E-commerce: Product listings, order history, metrics (proof)
- Design: Design files, mockups, versions (deliverables)
- Tech: Code commits, test results, deployment logs (evidence)
- Financial: Receipts, invoices, agreements (proof)

**File name ideas:**

- EVIDENCE-INDEX.md (catalog of proof)
- ARTIFACT-LIBRARY.md (catalog of deliverables)
- REFERENCE-LOG.md (where to find things)
- DELIVERABLE-TRACKER.md (what's been created)

**What gets stored:**

```markdown
## [Artifact Type] - [Item Name]

**Date:** [When created/received]
**Location:** [Where to find it]
**Purpose:** [What does it prove/show?]
**Status:** [Cataloged/Reviewed/Shared/Archived]
```

**Example entries:**

- **E-commerce:** "Amazon Analytics Jan 3: Shows ACOS trend. Proves performance metric. Location: [path]. Status: Cataloged"
- **Design:** "Mockup v3: Approved by stakeholder. Location: [path]. Status: Current"
- **Tech:** "Test results: 95% coverage. Location: [path]. Status: Verified"

✅ **Include TIER 3 if:** Proof/documentation is critical

---

### 🔴 TIER 4: STAKEHOLDERS/APPROVALS (Team/Business Projects)

**Question:** Do you need to track who approved what, or who needs to be consulted?

**Answer:** MAYBE (yes if approvals/sign-offs matter)

**When you need it:**

- Design: Stakeholder approvals (who signed off?)
- Tech: Code review sign-offs (who reviewed?)
- E-commerce: Vendor approvals (who authorized?)
- Operations: Manager approvals (who authorized?)

**File name ideas:**

- APPROVAL-LOG.md (who approved what)
- STAKEHOLDER-CONTACT-LOG.md (conversations with people)
- DECISION-LOG.md (major decisions and who made them)
- SIGN-OFF-TRACKER.md (who has signed off)

**What gets stored:**

```markdown
## [Decision/Approval] - [Date]

**Item:** [What was approved?]
**Approver:** [Who approved it?]
**Status:** [Approved/Pending/Conditional]
**Notes:** [Any conditions or feedback]
```

**Example entries:**

- **Design:** "Design direction modern - Stakeholder Sarah - Approved Jan 5"
- **Tech:** "Code review PR-23 - Reviewer Mike - Approved with 2 minor fixes"
- **E-commerce:** "Product audit list - QA Manager - Approved pending review"

✅ **Include TIER 4 if:** Approval chains matter

---

## Quick Decision Matrix

| Project Type   | TIER 1 | TIER 2   | TIER 3   | TIER 4   |
| -------------- | ------ | -------- | -------- | -------- |
| **Design**     | ✅ Yes | ✅ Yes   | ✅ Maybe | ✅ Yes   |
| **Tech**       | ✅ Yes | ✅ Maybe | ✅ Maybe | ✅ Maybe |
| **Operations** | ✅ Yes | 🟡 Maybe | ❌ No    | ❌ No    |
| **E-commerce** | ✅ Yes | ✅ Yes   | ✅ Yes   | ✅ Yes   |
| **Financial**  | ✅ Yes | ✅ Maybe | ✅ Yes   | ✅ Yes   |
| **Marketing**  | ✅ Yes | ✅ Yes   | 🟡 Maybe | 🟡 Maybe |

---

## Building Your Knowledge Source Set

### Step 1: Choose Your Tiers

- [ ] TIER 1: Timeline (almost always)
- [ ] TIER 2: Patterns (if analysis matters)
- [ ] TIER 3: Evidence (if proof matters)
- [ ] TIER 4: Stakeholders (if approvals matter)

### Step 2: Name Your Files

- [ ] Tier 1 file: \***\*\_\_\_\_\*\***
- [ ] Tier 2 file: \***\*\_\_\_\_\*\***
- [ ] Tier 3 file: \***\*\_\_\_\_\*\***
- [ ] Tier 4 file: \***\*\_\_\_\_\*\***

### Step 3: Create the Files

- [ ] Create file 1 in your project folder
- [ ] Create file 2 in your project folder
- [ ] (etc.)

### Step 4: Seed with Initial Data

- [ ] Add first entries to each file
- [ ] Show Claude so it knows what format to use
- [ ] Lock in the structure

### Step 5: Update CLAUDE.md

- [ ] List your knowledge sources in CLAUDE.md
- [ ] Explain what each file tracks
- [ ] Set expectations for maintenance

---

## Content Format Guidelines

All knowledge source files should use **consistent markdown:**

```markdown
# [File Title]

**Purpose:** [What this file tracks]
**Last Updated:** [Date]

---

## [Entry/Section 1]

**[Key Info]:** [Value]
**[Key Info]:** [Value]

---

## [Entry/Section 2]

**[Key Info]:** [Value]
**[Key Info]:** [Value]
```

**Why consistent format?** Claude can maintain it easily, and you can quickly scan it.

---

## Examples: Complete Knowledge Source Sets

### Example 1: Design Project (Medium Risk)

**Tier 1:** STAKEHOLDER-FEEDBACK.md

- Feedback from meetings
- What stakeholders said they wanted

**Tier 2:** DESIGN-PREFERENCES.md

- Patterns in feedback (modern vs. traditional)
- Recurring themes (what they consistently value)

**Tier 3:** DESIGN-VERSIONS.md

- Mockup files and where they're stored
- Which version is current/approved

**Tier 4:** APPROVAL-LOG.md

- Who approved which designs
- When approvals happened
- Any conditions attached

---

### Example 2: Tech Project (Medium Risk)

**Tier 1:** INTEGRATION-LOG.md

- What's been completed
- What's pending
- Timeline of progress

**Tier 2:** CODE-ISSUES.md

- Common bugs found
- Performance patterns
- Recurring quality issues

**Tier 3:** TEST-RESULTS.md

- Test coverage %
- Which tests passed/failed
- Performance benchmarks

**Tier 4:** REVIEW-LOG.md

- Code review approvals
- Who reviewed what
- Conditions for merge

---

### Example 3: Operations Project (Low Risk)

**Tier 1:** TASK-LOG.md

- Tasks completed
- When they were done
- Who did them

_That's it. Low-risk operations doesn't need other tiers._

---

## How to Maintain Knowledge Sources

### Claude's Job

- [ ] Read knowledge sources at session start
- [ ] Update them with new information
- [ ] Keep format consistent
- [ ] Cross-reference between files

### Your Job

- [ ] Provide input (new feedback, data, decisions)
- [ ] Approve updates at approval gates
- [ ] Verify accuracy of entries
- [ ] Maintain file structure

### Joint Job

- [ ] Decide when files need deep cleanup/reorganization
- [ ] Decide if new files should be added/removed
- [ ] Review completeness at major milestones

---

## When to Add/Remove Tiers

### Add a Tier If:

- ✅ You find yourself asking the same question repeatedly
- ✅ A new stakeholder or requirement arrives
- ✅ The project scope expands

### Remove a Tier If:

- ✅ You've stopped using a file
- ✅ That information is redundant (already tracked elsewhere)
- ✅ The file is never referenced

---

## Advanced: Custom Tiers

The 4 tiers above are templates. You can customize:

**Example 1: Design Project Adds Custom Tier**

- Tier 1: Timeline ✅
- Tier 2: Patterns ✅
- Tier 3: Evidence ✅
- Tier 4: Approvals ✅
- **Custom:** BUDGET-TRACKING.md (new tier for cost management)

**Example 2: Tech Project Adds Custom Tier**

- Tier 1: Timeline ✅
- Tier 2: Issues ✅
- Tier 3: Evidence ✅
- Tier 4: Reviews ✅
- **Custom:** DEPENDENCY-MAP.md (new tier for API/service dependencies)

---

## Knowledge Source Best Practices

✅ **Do:**

- Keep files focused (each file has one purpose)
- Update regularly (at least weekly)
- Use consistent format (same structure each entry)
- Cross-reference between files (link related entries)
- Archive old entries (when phases complete)

❌ **Don't:**

- Mix unrelated data in one file (creates confusion)
- Let files grow to 1000+ lines (becomes unmaintainable)
- Change format mid-project (breaks consistency)
- Duplicate information across files (wastes space)
- Keep entries that are no longer relevant (cleans up)

---

**Version:** 2.0
**For:** Choosing and maintaining knowledge sources for your project
**Canonical Location:** `PROJECT-BOOTSTRAP-SYSTEM-v2/KNOWLEDGE-SOURCE-TIERS.md`

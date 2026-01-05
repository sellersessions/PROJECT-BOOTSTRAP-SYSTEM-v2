# Knowledge-Source-Selector: Which Information Tiers Do You Need?

**Purpose:** Identify which knowledge source tiers your project needs (from KNOWLEDGE-SOURCE-TIERS.md). Build your knowledge structure before project starts.

**Prerequisites:** Know your project scope and risk profile

**Time:** ~10 minutes

---

## WHAT ARE KNOWLEDGE SOURCE TIERS?

From KNOWLEDGE-SOURCE-TIERS.md, there are 4 tiers of information:

| Tier                               | Purpose                       | Contains                                | Used For                                 |
| ---------------------------------- | ----------------------------- | --------------------------------------- | ---------------------------------------- |
| **Tier 1: Timeline**               | Track sequence of events      | Dates, milestones, dependencies         | Prevent repeating work, know what's done |
| **Tier 2: Patterns/Analysis**      | Understand themes & decisions | Decision log, rationale, tradeoffs      | Avoid revisiting rejected ideas          |
| **Tier 3: Evidence/Artifacts**     | Have proof & materials        | Source docs, approvals, designs         | Accurate decisions, audit trail          |
| **Tier 4: Stakeholders/Approvals** | Know who wants what           | Stakeholder positions, concerns, emails | Anticipate objections, coordinate        |

---

## DECISION TREE: WHICH TIERS DO YOU NEED?

### Start Here: What's Your Project?

#### **Software Development Project?**

- Tier 1: **YES** (track build progress, dependencies)
- Tier 2: **YES** (decision log on architecture choices)
- Tier 3: **YES** (code reviews, test results, approvals)
- Tier 4: **MAYBE** (if cross-team, YES)

→ **Recommendation: Use Tiers 1, 2, 3. Add Tier 4 if cross-team.**

---

#### **Design/Creative Project?**

- Tier 1: **YES** (track design iterations, revisions)
- Tier 2: **YES** (design rationale, feedback from each iteration)
- Tier 3: **YES** (design files, mockups, feedback)
- Tier 4: **YES** (stakeholder feedback, approvals needed)

→ **Recommendation: Use all 4 tiers.**

---

#### **Operations/Process Project?**

- Tier 1: **YES** (track task completion)
- Tier 2: **MAYBE** (if processes change, track why)
- Tier 3: **MAYBE** (if data accuracy matters, track approvals)
- Tier 4: **NO** (usually single owner/manager)

→ **Recommendation: Use Tier 1. Add Tiers 2 & 3 if accuracy-critical.**

---

#### **Research/Analysis Project?**

- Tier 1: **MAYBE** (useful for tracking findings)
- Tier 2: **YES** (research sources, methodology, key insights)
- Tier 3: **YES** (research data, sources, evidence)
- Tier 4: **MAYBE** (if presenting to stakeholders, YES)

→ **Recommendation: Use Tiers 2 & 3. Add Tier 1 for tracking.**

---

#### **Cross-Team Coordination Project?**

- Tier 1: **YES** (track handoffs, deadlines)
- Tier 2: **YES** (understand each team's decisions & constraints)
- Tier 3: **YES** (have proof of agreements)
- Tier 4: **YES** (stakeholder alignment, concerns)

→ **Recommendation: Use all 4 tiers.**

---

#### **Financial/Data-Critical Project?**

- Tier 1: **YES** (track decisions, approvals)
- Tier 2: **YES** (track rationale, patterns)
- Tier 3: **YES** (data audit trail, metrics, evidence)
- Tier 4: **YES** (stakeholder alignment, sign-offs)

→ **Recommendation: Use all 4 tiers (required).**

---

## QUESTIONNAIRE: CONFIRM YOUR TIERS

### Tier 1: Timeline (Track sequence of events)

**Q1: Is tracking project progress important?**

- YES → Use Tier 1
- NO → Skip Tier 1

**Q2: Do task dependencies matter?** (Completing Task B depends on Task A finishing)

- YES → Use Tier 1
- NO → Skip Tier 1

**Recommendation: If either is YES, use Tier 1**

---

### Tier 2: Patterns/Analysis (Understand themes & decisions)

**Q3: Will you need to reference past decisions?** (Why we chose Option A over B, what we learned from Iteration 1)

- YES → Use Tier 2
- NO → Skip Tier 2

**Q4: Are multiple people making decisions?** (Decisions in Tier 2 prevent re-discussion)

- YES → Use Tier 2
- NO → Tier 2 less important

**Q5: Could the project take multiple sessions?** (Tier 2 prevents Claude from forgetting "we already tried that")

- YES → Use Tier 2
- NO → Tier 2 less important

**Recommendation: If any is YES, use Tier 2**

---

### Tier 3: Evidence/Artifacts (Have proof & materials)

**Q6: Do you need an audit trail?** (Proof that decisions were made, who approved, when)

- YES → Use Tier 3
- NO → Skip Tier 3

**Q7: Is accuracy critical?** (Financial, technical, data integrity, public-facing)

- YES → Use Tier 3
- NO → Tier 3 optional

**Q8: Will work need to be reviewed or approved?** (Need to show proof of work)

- YES → Use Tier 3
- NO → Tier 3 optional

**Recommendation: If any is YES, use Tier 3**

---

### Tier 4: Stakeholders/Approvals (Know who wants what)

**Q9: Are multiple people affected by decisions?** (More than just the project owner)

- YES → Use Tier 4
- NO → Skip Tier 4

**Q10: Do stakeholders have conflicting priorities?** (Finance wants speed; Quality wants thoroughness)

- YES → Use Tier 4 (needed to track and balance)
- NO → Tier 4 less important

**Q11: Is stakeholder alignment needed?** (Do different people need to agree before proceeding?)

- YES → Use Tier 4
- NO → Tier 4 optional

**Recommendation: If any is YES, use Tier 4**

---

## YOUR TIER SELECTION

**Based on your questionnaire responses, select your tiers:**

```markdown
## Knowledge Sources Selected

### Tier 1: Timeline

- [ ] YES - Track progress and dependencies
- [ ] NO - Skip Tier 1

### Tier 2: Patterns/Analysis

- [ ] YES - Track decisions and rationale
- [ ] NO - Skip Tier 2

### Tier 3: Evidence/Artifacts

- [ ] YES - Maintain audit trail and proof
- [ ] NO - Skip Tier 3

### Tier 4: Stakeholders/Approvals

- [ ] YES - Track stakeholder positions
- [ ] NO - Skip Tier 4
```

---

## IMPLEMENTING YOUR TIERS IN CLAUDE.md

For each tier you selected, add a file to your project:

### If you selected Tier 1: Timeline

Add to CLAUDE.md:

```markdown
## Knowledge Source: Tier 1 - Timeline

**File:** PROJECT-TIMELINE.md

**What it tracks:**

- Project milestones and dates
- Task completion
- Dependencies between tasks

**Claude's role:**

- Update milestones as work completes
- Flag delays or risks
- Show progress % on demand
```

Then create `PROJECT-TIMELINE.md` in your project with:

```markdown
# Project Timeline

## Milestones

- [ ] Milestone 1 (Target: Jan 31)
- [ ] Milestone 2 (Target: Feb 28)
- [ ] Milestone 3 (Target: Mar 31)

## Task List

- [ ] Task 1 (Due: Jan 15)
- [ ] Task 2 (Due: Jan 22)
- [ ] Task 3 (Due: Jan 29, Depends on Task 2)
```

---

### If you selected Tier 2: Patterns/Analysis

Add to CLAUDE.md:

```markdown
## Knowledge Source: Tier 2 - Patterns/Analysis

**File:** DECISION-LOG.md

**What it tracks:**

- Major decisions made
- Rationale and options considered
- Lessons learned
- Patterns/themes identified

**Claude's role:**

- Consolidate decisions into decision log
- Reference past decisions to prevent re-discussion
- Extract lessons learned
```

Then create `DECISION-LOG.md` in your project with:

```markdown
# Decision Log

## Decision 1: [Name]

**Date:** Jan 15
**Options Considered:**

- Option A: [Why rejected]
- Option B: [Selected] [Why]

**Rationale:** [Explanation]

---

## Decision 2: [Name]

**Date:** Jan 22
**Options Considered:**
[etc.]
```

---

### If you selected Tier 3: Evidence/Artifacts

Add to CLAUDE.md:

```markdown
## Knowledge Source: Tier 3 - Evidence/Artifacts

**Files:**

- DELIVERABLES.md (completed work)
- APPROVALS.md (sign-offs)
- QUALITY-CHECKS.md (review results)

**What it tracks:**

- Deliverables completed
- Reviews/approvals received
- Quality assurance results

**Claude's role:**

- Link to completed work (files or links)
- Track review status
- Maintain quality checklist
```

Then create `DELIVERABLES.md` in your project:

```markdown
# Deliverables & Evidence

## Deliverable 1: [Name]

**Status:** COMPLETE
**Date Completed:** Jan 20
**Location:** [File path or link]
**Approval:** PENDING / APPROVED (Jan 22, signed by [Name])
**Quality Check:** PENDING / PASSED
```

---

### If you selected Tier 4: Stakeholders/Approvals

Add to CLAUDE.md:

```markdown
## Knowledge Source: Tier 4 - Stakeholders/Approvals

**File:** STAKEHOLDER-MAP.md

**What it tracks:**

- Who are the stakeholders
- What they care about (priorities)
- Their concerns and constraints
- Communication log

**Claude's role:**

- Reference stakeholder priorities when making recommendations
- Flag decisions that affect specific stakeholders
- Track communication and approvals
```

Then create `STAKEHOLDER-MAP.md` in your project:

```markdown
# Stakeholder Map

## Stakeholder 1: [Name/Role]

**Interests:**

- Cares about: [Timeline/Quality/Budget/etc.]
- Constraints: [What they can't do]

**Concerns:**

- [Concern 1]
- [Concern 2]

**Communication Log:**

- Jan 15: Notified of Decision X (no objection)
- Jan 22: Approved design direction

---

## Stakeholder 2: [Name/Role]

[etc.]
```

---

## UPDATING MEMORY-QUERIES.md

Add queries for each tier you selected:

### Tier 1 Query:

```markdown
**Query 1: Project Progress**

- How many tasks completed vs. pending?
- Are we on track for deadlines?
- Any blockers or delays?
```

### Tier 2 Query:

```markdown
**Query 2: Recent Decisions**

- What decisions were made in last session?
- What are the key options we rejected?
- What patterns have we noticed?
```

### Tier 3 Query:

```markdown
**Query 3: Quality & Approvals**

- What deliverables are complete?
- Which have been approved/reviewed?
- Any quality issues to address?
```

### Tier 4 Query:

```markdown
**Query 4: Stakeholder Status**

- Have all stakeholders been notified of recent decisions?
- Any outstanding concerns or objections?
- Who needs to approve what next?
```

---

## TIER SELECTION CHECKLIST

- [ ] Answered all questionnaire questions
- [ ] Selected tiers (1, 2, 3, 4 combination)
- [ ] Created files for each tier
- [ ] Updated CLAUDE.md with tier descriptions
- [ ] Updated MEMORY-QUERIES.md with tier queries
- [ ] Tested first tier in session 1
- [ ] Confirmed tier files are updated correctly

---

## BEST PRACTICES FOR TIERS

### ✅ DO:

- **Start lean.** Use only tiers you need.
- **Update tiers regularly.** End of each session, update tier files.
- **Reference tiers when stuck.** If Claude seems lost, ask "Check Tier 2" (decision log).
- **Add tiers mid-project if needed.** Realize you need an audit trail? Add Tier 3.

### ❌ DON'T:

- **Create tiers you won't use.** Too much busywork.
- **Make tiers too detailed.** Keep summaries short and scannable.
- **Forget to update tiers.** Stale information is worse than no information.
- **Make tiers conflict.** If Tier 2 says "we chose A" and Tier 3 shows "we chose B," there's a problem.

---

## REASSESS YOUR TIERS

**After 1 month:**

- Are you reading tier files? If not, delete that tier.
- Is critical information missing? Add a tier.
- Are tiers too long? Summarize or archive old entries.

**When project scope changes:**

- New stakeholders involved? Add/enhance Tier 4.
- Data accuracy needed? Add Tier 3 (audit trail).
- Multiple sessions and forgetting past work? Add Tier 2.

---

## NEXT STEPS

1. Answer questionnaire above
2. Note which tiers you selected
3. Create files for each tier
4. Update CLAUDE.md with tier descriptions
5. Update MEMORY-QUERIES.md with tier queries
6. Test tiers in first session
7. Refine based on feedback

---

## FAQ

**Q: Do I need all 4 tiers?**
A: No. Use only what you need. Most projects use Tiers 1 & 2. Tiers 3 & 4 are added based on risk/complexity.

**Q: Can I add/remove tiers mid-project?**
A: Yes. Just update CLAUDE.md and add the new tier files when needed.

**Q: What's the difference between Tier 2 (analysis) and Tier 3 (evidence)?**
A: Tier 2 is "here's why we decided X" (reasoning). Tier 3 is "here's proof we did X" (artifacts and approvals).

**Q: Do tiers slow down work?**
A: Initially (setting up). After that, tiers speed up work because Claude doesn't re-question decisions or repeat work.

**Q: What if I have too many tiers and project is slow?**
A: Remove unused tiers. If you haven't read STAKEHOLDER-MAP in 2 weeks, archive it or delete it.

**Q: Should each tier have its own file?**
A: Recommended, yes. Keeps information organized and findable. You can combine tiers 1 & 2 into one file if you prefer.

**Q: How do I know which tiers to add to a new project?**
A: Use the decision tree at the top of this guide based on project type.

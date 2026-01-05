# Gate-Selector: Which Approval Gates Do You Need?

**Purpose:** Based on your risk profile (from RISK-PROFILE-QUESTIONNAIRE.md), select which approval gates your project needs.

**Output:** Customize CHECKPOINT-GATES.md with your selected gates

---

## HOW TO USE THIS

1. Know your risk profile: **LOW / MEDIUM / HIGH** (from questionnaire)
2. Find your section below
3. Select gates (copy templates to CHECKPOINT-GATES.md)
4. Test gates in first session to confirm they work for your workflow

---

## LOW RISK PROJECTS (1-2 Gates)

**Use this if:** Simple tasks, one approver, clear deliverables, low stakes

### Gate 1: Session Checkpoint (Required)

**When:** End of each session

**What Claude Shows:**

```
Session Summary:
- Work completed: [summary of work]
- Status: [% complete if applicable]
- Next step: [what's next]

Save checkpoint?
```

**User's Response:** YES / NO / MODIFY

This is your only required gate for LOW RISK.

### Gate 2 (Optional): Major Milestone Approval

**When:** Every 25-30% progress milestone

**What Claude Shows:**

```
Milestone: 30% Complete
- Completed: [list]
- On track: YES/NO
- Any blockers: [list if any]

Approve progress?
```

**Use if:** Project has clear milestones AND you want explicit approval before continuing

---

## MEDIUM RISK PROJECTS (3-4 Gates)

**Use this if:** Cross-team initiatives, multiple approvers, decisions have medium consequence

### Gate 1: Session Checkpoint (Required)

Same as above. Every session.

### Gate 2: Decision Confirmation (Required)

**When:** Before any major decision is final

**What Claude Shows:**

```
Decision Required: [Decision name]

Claude's recommendation: [Claude's analysis]

[Pros] vs [Cons]

Approve this decision? YES / MODIFY / GET MORE INFO
```

**User's Response:** YES / MODIFY / GET MORE INFO

If user says MODIFY or GET MORE INFO, Claude doesn't proceed with decision.

### Gate 3: Quality/Accuracy Check (Required)

**When:** Before deliverables are finalized

**What Claude Shows:**

```
Deliverable Ready for Final Approval: [Deliverable name]

Quality checks:
- [ ] Complete: YES / NO
- [ ] Accurate: YES / NO / NEEDS REVIEW
- [ ] Stakeholders notified: YES / NO

Approve final deliverable?
```

**User's Response:** YES / NEEDS REVISION / NO

### Gate 4 (Optional): Risk Review

**When:** Before moving to next phase/major change

**What Claude Shows:**

```
Phase Transition: Moving from [Phase 1] to [Phase 2]

Risks identified:
- [Risk 1]
- [Risk 2]

Mitigation plan: [Plan]

Proceed?
```

**Use if:** You want explicit risk discussion before major transitions

---

## HIGH RISK PROJECTS (5-6 Gates)

**Use this if:** Legal/financial implications, multiple departments, high consequence, executive visibility

### Gate 1: Session Checkpoint (Required)

Every session. Same as above.

### Gate 2: Decision Confirmation (Required)

Before major decisions. Same as MEDIUM RISK.

### Gate 3: Quality/Accuracy Check (Required)

Before deliverables. Same as MEDIUM RISK.

### Gate 4: Stakeholder Alignment (Required)

**When:** Before any decision affecting multiple stakeholders

**What Claude Shows:**

```
Stakeholder Alignment Check: [Decision]

Communication plan:
- [Stakeholder A]: Notified? YES / NO
- [Stakeholder B]: Notified? YES / NO
- [Stakeholder C]: Notified? YES / NO

Concerns documented:
- [Concern 1]: [Impact]
- [Concern 2]: [Impact]

Proceed with alignment plan?
```

**User's Response:** YES / NEED TO NOTIFY MORE PEOPLE / HOLD

### Gate 5: Risk & Compliance Check (Required)

**When:** Before any deliverable, before phase transitions

**What Claude Shows:**

```
Risk & Compliance Review: [Item]

Legal/regulatory implications: [List if any]
Financial implications: [List if any]
Reputational risk: [Assessment]
Compliance status: [OK / NEEDS REVIEW / BLOCKED]

Safe to proceed?
```

**User's Response:** YES / NEEDS LEGAL REVIEW / NO

### Gate 6 (Optional): Executive Approval

**When:** Before project launch or major public announcement

**What Claude Shows:**

```
Executive Approval Gate: [Major Milestone]

Ready for leadership review?

Recommended approver: [Role/Name]
Materials prepared: [List]
Timeline: [When needed]
```

**Use if:** Your project needs C-level or department head sign-off

---

## DECISION TREE: WHICH GATES TO USE

```
START: Know your risk profile?

└─ LOW RISK
   ├─ Gate 1: Session Checkpoint (required)
   └─ Gate 2: Milestone Approval (optional)
   → 1-2 gates total

└─ MEDIUM RISK
   ├─ Gate 1: Session Checkpoint (required)
   ├─ Gate 2: Decision Confirmation (required)
   ├─ Gate 3: Quality/Accuracy Check (required)
   └─ Gate 4: Risk Review (optional)
   → 3-4 gates total

└─ HIGH RISK
   ├─ Gate 1: Session Checkpoint (required)
   ├─ Gate 2: Decision Confirmation (required)
   ├─ Gate 3: Quality/Accuracy Check (required)
   ├─ Gate 4: Stakeholder Alignment (required)
   ├─ Gate 5: Risk & Compliance Check (required)
   └─ Gate 6: Executive Approval (optional)
   → 5-6 gates total
```

---

## HOW TO IMPLEMENT

### Step 1: Choose Your Gates

Pick which gates from your risk category you need. Copy the gate description.

### Step 2: Add to CHECKPOINT-GATES.md

In your project's CHECKPOINT-GATES.md, add each gate with:

- **Gate name**
- **When it triggers**
- **What Claude shows**
- **User's options**

Example:

```markdown
## GATE 2: Decision Confirmation

**When:** Before decision is final

**What Claude Shows:**
[Gate description from above]

**User's Response:** YES / MODIFY / GET MORE INFO
```

### Step 3: Test

In your first session, walk through each gate to confirm:

- The gate triggers at the right time
- The information shown is helpful
- The options make sense

### Step 4: Refine

If a gate doesn't work, remove it or modify it. Gates are not fixed—they're guides.

---

## GATE BEST PRACTICES

### ✅ DO:

- **Keep gates brief.** Approvers won't read walls of text.
- **Ask clear questions.** "Approve?" not "Does this look okay?"
- **Give Claude permission to proceed** if user doesn't respond. Set timeouts.
- **Reduce gates over time** if project becomes predictable.
- **Add gates mid-project** if new risks emerge.

### ❌ DON'T:

- **Gate everything.** Too many gates = project stalls.
- **Make gates ask for information Claude should already have.** That's inefficient.
- **Use gates to bypass human judgment.** Gates support decisions, not replace them.
- **Keep gates that never trigger.** Remove gates that aren't being used after 1 month.

---

## REASSESS YOUR GATES

**After 1 month:**

- Are gates triggering too often? → Remove one
- Are gates not triggering? → Change the "when" trigger
- Are approvers ignoring gates? → Simplify them

**When project scope changes:**

- New stakeholders involved? → Add Gate 4 (MEDIUM) or Gate 4/5 (HIGH)
- Tighter deadline? → Add Gate 4 (risk review)
- Public/external? → Add Gate 6 (executive approval)

---

## NEXT STEPS

1. Note your risk profile (LOW/MEDIUM/HIGH)
2. Select gates from your risk category above
3. Copy selected gates to your project's CHECKPOINT-GATES.md
4. Test gates in first session
5. Refine based on feedback

---

## FAQ

**Q: Can I mix gates from different risk levels?**
A: Yes. Mix and match if your project has mixed characteristics.

**Q: What if my team is small but decision is high-consequence?**
A: Go HIGH RISK. Small team doesn't mean low stakes.

**Q: Can gates change mid-project?**
A: Absolutely. If scope changes, update gates. Just communicate changes clearly.

**Q: What if a gate rejects something? How do we move forward?**
A: Gate rejection is data. Go back to CLAUDE.md, update analysis, come back for re-approval. Gates are built to be revisitable.

**Q: Do I need all required gates or can I skip some?**
A: All "required" gates are required. They exist because risk demands it. You can skip "optional" gates.

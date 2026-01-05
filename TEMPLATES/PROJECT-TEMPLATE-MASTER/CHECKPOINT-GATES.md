# CHECKPOINT-GATES: [PROJECT-SPECIFIC - Your Project]

**Version:** 2.0
**Purpose:** Define approval points where Claude must wait for your confirmation
**Status:** [PROJECT-SPECIFIC - X gates active (low/medium/high risk)]

---

## GATE DESIGN PHILOSOPHY

Bootstrap is fast. But accuracy requires checkpoints.

This file defines where Claude must pause and ask for approval. User judgment > automation.

---

## YOUR GATES (Customize Below)

[PROJECT-SPECIFIC - Define 2-6 gates based on your risk profile]

### GATE 1: [PROJECT-SPECIFIC - Gate Name]

**Trigger:** [When does this gate activate?]

**What Claude Shows User:**
[What information does the user need to see?]

**User's Options:**

- ✅ Approve: [Approval language]
- 🔧 Correct: [How to provide corrections]
- ❌ Reject/Defer: [Other options]

---

### GATE 2: [PROJECT-SPECIFIC - Gate Name]

**Trigger:** [When does this gate activate?]

**What Claude Shows User:**
[What information does the user need to see?]

**User's Options:**

- ✅ Approve: [Approval language]
- 🔧 Correct: [How to provide corrections]
- ❌ Reject/Defer: [Other options]

---

### GATE 3: [PROJECT-SPECIFIC - Gate Name] (If Needed)

[Repeat template as needed]

---

## GATE RULES (Locked In)

1. **Claude ALWAYS pauses at gates** — Never skip ahead
2. **User ALWAYS confirms** — Claude waits for explicit response
3. **Gates are never auto-approved** — Always ask, never assume
4. **Corrections are incorporated** — Update and re-ask if needed
5. **SESSION-STATE updated after approval** — Checkpoint reflects decision

---

## TESTING YOUR GATES

After setting this up, test each gate:

- [ ] Gate 1: Triggers at right moment? Shows right info? User can approve?
- [ ] Gate 2: Same verification
- [ ] (etc.)

If a gate doesn't work as expected, update it and test again.

---

## COMMON GATE PATTERNS

### Pattern A: Accuracy Gate (All Projects)

```
Claude shows: "Before updating files, confirm these facts:"
- Fact 1: [Value]
- Fact 2: [Value]

User options:
- "Correct"
- "Actually [correction]"
- "Don't update yet"
```

### Pattern B: Approval Gate (Team Projects)

```
Claude shows: "[Item] ready for approval. Approve?"
- Item details
- Who needs to approve

User options:
- "Approved by [person]"
- "Not yet, need [correction]"
- "Ask [person] offline first"
```

### Pattern C: Compliance Gate (High-Risk Projects)

```
Claude shows: "Compliance checklist before finalizing:"
- [ ] All facts verified
- [ ] Data accuracy verified
- [ ] Calculations/metrics reviewed
- [ ] Format correct

User options:
- "All checked, proceed"
- "[Item] needs attention"
- "Hold, more review needed"
```

---

## GATE PRIORITY

If you have more gates than you can manage, prioritize this way:

1. 🔴 **Sharing Gate** — Never share with external parties without approval
2. 🔴 **Accuracy Gate** — Prevent false information
3. 🟠 **Approval Gate** — Get stakeholder sign-offs
4. 🟠 **Accuracy Gate** — Verify data correctness
5. 🟡 **Checkpoint Gate** — Save progress

---

## EXAMPLE: Design Project (Medium Risk)

```markdown
### GATE 1: Stakeholder Feedback Consolidation

**Trigger:** Before updating STAKEHOLDER-FEEDBACK.md with new feedback

**What Claude Shows User:**
```

New feedback from Jan 5 meeting:

- Sarah: "Make it more modern, less corporate"
- Mike: "Neutral, whatever Sarah wants"
- Jan: "Keep it professional"

Consolidating into STAKEHOLDER-FEEDBACK.md. Accurate?

```

**User's Options:**
- ✅ Approve: "Yes, correct. Consolidate."
- 🔧 Correct: "Actually, Sarah said modern AND sustainable."
- ❌ Defer: "Let me review my notes first."
```

### GATE 2: Design Direction Approval

**Trigger:** Before recommending design direction

**What Claude Shows User:**

```
Based on feedback:
- 1 wants modern + sustainable
- 1 neutral
- 1 wants professional

Recommendation: Modern + sustainable aligns with preference + brand.
Approve this recommendation?
```

**User's Options:**

- ✅ Approve: "Yes, modern + sustainable is the direction."
- 🔧 Modify: "Actually, add professional element too."
- ❌ Defer: "Hold, I need to check with Sarah."

```

```

---

## EXAMPLE: Tech Project (Medium Risk)

```markdown
### GATE 1: Integration Requirements Check

**Trigger:** Before confirming API integration is complete

**What Claude Shows User:**
```

Integration Status:

- Endpoint 1: ✅ Complete
- Endpoint 2: ⏳ In Progress
- Endpoint 3: ❌ Not started

Requirements met: 1/3. Correct?

```

**User's Options:**
- ✅ Approve: "Yes, Endpoint 1 done. Endpoint 2 deferred per product team."
- 🔧 Correct: "Actually, Endpoint 1 needs 1 more fix."
- ❌ Defer: "Need to verify with tech lead."
```

### GATE 2: Code Quality Before Merge

**Trigger:** Before marking integration ready for production

**What Claude Shows User:**

```
Code Quality Check:
- Test coverage: 85% ✅
- Security scan: 0 issues ✅
- Performance: Baseline met ✅
- Documentation: Complete ✅

Ready for production merge?
```

**User's Options:**

- ✅ Approve: "All checks passed. Ready to merge."
- 🔧 Correct: "Actually, documentation needs [X] update."
- ❌ Defer: "Hold for code review."

```

```

---

## WHAT HAPPENS IF USER REJECTS AT A GATE

**Example:**

```
Claude shows: "Fact 1: [Value]. Fact 2: [Value]. Correct?"
User says: "No, Fact 2 is actually [different value]"

Claude action:
1. Update: "Fact 2: [Different value]"
2. Re-show: "Updated. Now correct?"
3. Wait: For new confirmation

Claude NEVER proceeds without re-confirmation.
```

---

## HOW TO UPDATE GATES

Gates are not permanent. Update them if:

✅ A new decision point emerges (add gate)
✅ A gate never triggers (remove or revise)
✅ Project scope changes (adjust approval criteria)
✅ Stakeholders change (update who approves)

**When you update:** Tell Claude "I updated CHECKPOINT-GATES.md. Here's what changed."

---

**Created by:** [You or Claude Code]
**For:** [Your Project Name]
**Canonical Location:** `/[your-project]/bootstrap/CHECKPOINT-GATES.md`

**Core Principle:** Gates = User control. Never skip them.

# APPROVAL GATE FRAMEWORK - Designing Gates for Your Risk Profile

**Version:** 2.0
**Purpose:** Choose and customize approval gates based on how risky your project is
**Status:** Reference guide + templates
**How to Use:** Match your risk profile, copy templates, customize

---

## Risk Profiles Explained

### 🟢 LOW RISK (Simple, Low Stakes)

**Projects:** Task lists, note consolidation, simple documentation, personal research
**Problem if drift happens:** Minor delay, need to re-read notes
**Gates needed:** 1-2 (just checkpoint confirmation)
**Example:** EXAMPLE-PROJECT-C-OPERATIONS

**Gate Checklist:**

- [ ] GATE 1: Task completion checkpoint (before advancing SESSION-STATE)

---

### 🟡 MEDIUM RISK (Team Collaboration, Creative Work)

**Projects:** Design projects, marketing campaigns, team documentation, client work
**Problem if drift happens:** Rework required, stakeholder confusion, approval delays
**Gates needed:** 2-3 (approval + accuracy + sign-off)
**Example:** EXAMPLE-PROJECT-A-DESIGN

**Gate Checklist:**

- [ ] GATE 1: Feedback consolidation accuracy (before updating knowledge sources)
- [ ] GATE 2: Approval before proceeding (stakeholder sign-off)
- [ ] GATE 3: Final checkpoint (before SESSION-STATE advance)

---

### 🔴 HIGH RISK (Financial, Technical, Critical)

**Projects:** Multi-channel operations, financial reporting, data accuracy, API integrations
**Problem if drift happens:** Financial loss, technical failures, data corruption
**Gates needed:** 4-6 (factual + accuracy + stakeholder + documentation + approval)
**Example:** Contact for custom guidance

**Gate Checklist:**

- [ ] GATE 1: Factual accuracy verification
- [ ] GATE 2: Data quality review
- [ ] GATE 3: Evidence verification
- [ ] GATE 4: Expert confirmation (QA lead, financial analyst, etc.)
- [ ] GATE 5: Documentation sign-off
- [ ] GATE 6: Approval (before finalizing)

---

## Gate Templates (Copy & Customize)

### TEMPLATE: Basic Checkpoint Gate (LOW RISK)

```markdown
### GATE 1: Task Completion Checkpoint

**Trigger:** Before updating SESSION-STATE.md at end of session

**What Claude Shows User:**
```

Session Summary:

- Task: [What was done?]
- Status: Complete / In Progress / Blocked
- What's next: [Next action required?]
- Ready to save checkpoint and end session?

```

**User's Options:**
- ✅ Save: "Yes, save this checkpoint."
- 🔧 Correct: "Actually, [correction]. Then save."
- ❌ Continue: "Wait, I want to do more before ending."
```

---

### TEMPLATE: Approval Gate (MEDIUM RISK)

```markdown
### GATE 2: [STAKEHOLDER/TEAM] Approval

**Trigger:** Before finalizing [deliverable/decision/update]

**What Claude Shows User:**
```

Approval Required:

- Item: [What needs approval?]
- Details: [Key info for decision-maker]
- Stakeholder: [Who approves this?]

Ready to send for approval? Options:

- Approved (stakeholder already confirmed)
- Needs Correction (changes below)
- Defer (wait to ask stakeholder)

```

**User's Options:**
- ✅ Approved: "Yes, this is approved by [person]."
- 🔧 Needs Correction: "Actually, [changes needed]. Then get approval."
- 🔄 Defer: "I'll check with [person] offline. Don't save yet."
```

---

### TEMPLATE: Accuracy Gate (MEDIUM/HIGH RISK)

```markdown
### GATE 3: Factual Accuracy Check

**Trigger:** Before updating knowledge source files

**What Claude Shows User:**
```

Accuracy Verification:

- Item 1: [What was consolidated?]
  Fact check: [Is this correct?]
- Item 2: [What was consolidated?]
  Fact check: [Is this correct?]

Any factual errors? Corrections needed?

```

**User's Options:**
- ✅ Correct: "All accurate. Update files."
- 🔧 Corrections: "[Item] is actually [correct info]. Then update."
- ❌ Hold: "Don't update yet. Let me verify these facts."
```

---

### TEMPLATE: Data Quality Gate (HIGH RISK)

```markdown
### GATE 4: Data Quality Verification

**Trigger:** Before finalizing data for stakeholder delivery

**What Claude Shows User:**
```

Data Quality Checklist:

- [ ] All metrics verified by [responsible party]
- [ ] Formatting matches [required standard]
- [ ] Data accuracy confirmed? [Y/N]
- [ ] Ready for [QA lead/manager/stakeholder]?

Proceed with delivery?

```

**User's Options:**
- ✅ Proceed: "Yes, verified and ready to send."
- 🔧 Corrections: "[Item] needs [change]. Then proceed."
- 🔄 Escalate: "Hold. Need [manager/QA lead] to review first."
```

---

### TEMPLATE: External Sharing Gate (HIGH RISK)

```markdown
### GATE 5: Stakeholder Approval

**Trigger:** Before delivering final outputs to stakeholders

**What Claude Shows User:**
```

DELIVERY APPROVAL — FINAL CHECK:

Deliverable: [What's being delivered?]
Recipient: [Who receives it?]
Contents: [What info is included?]

⚠️ REMINDER: This is being shared with stakeholders.

- Is this accurate?
- Is this what you want to share?
- Any sensitive info that shouldn't go out?

Final approval to send?

```

**User's Options:**
- ✅ Send: "Yes, send it exactly as-is."
- 🔧 Corrections: "Actually, remove [X] and send."
- ❌ Don't Send: "Wait, I want to make changes first."
```

---

## How to Design Your Gates

### Step 1: Identify Your Risk Areas

**Ask yourself:**

1. What could go wrong in my project?
2. Who needs to approve decisions?
3. Where do I need accuracy verification?
4. When do I need to check with experts?
5. What should NEVER be auto-approved?

### Step 2: Translate to Gates

**Example — Design Project:**

- Risk: Stakeholder doesn't like design direction
  → Gate: Stakeholder approval before starting design
- Risk: Design doesn't match brand guidelines
  → Gate: Brand compliance check before finalizing
- Risk: Designer forgot previous feedback
  → Gate: Feedback consolidation review

**Example — Tech Project:**

- Risk: Code breaks integration
  → Gate: Code review before merge
- Risk: Performance regression
  → Gate: Performance test before production
- Risk: Deployment fails
  → Gate: Staging verification before production

### Step 3: Set Trigger Points

**When should each gate activate?**

- BEFORE consolidating data? (accuracy gate)
- BEFORE approving? (stakeholder gate)
- BEFORE finalizing? (compliance gate)
- BEFORE stakeholder delivery? (accuracy gate)

---

## Gate Priority Hierarchy

If you have 6 gates and can only do some, prioritize this way:

1. 🔴 **Stakeholder Approval Gate** — Never auto-share without confirmation
2. 🔴 **Data Accuracy Gate** — High-stakes decisions must be verified
3. 🟠 **Factual Accuracy Gate** — Prevent false info from spreading
4. 🟠 **Approval Gate** — Stakeholder sign-off prevents rework
5. 🟡 **Quality Gate** — Ensures standards met
6. 🟡 **Checkpoint Gate** — Saves progress (lowest risk)

---

## Common Gate Mistakes (And How to Avoid Them)

### ❌ Mistake 1: Too Many Gates

- Problem: Every gate slows work down
- Solution: Only use gates where accuracy/approval actually matters
- Fix: Remove gates from low-stakes areas

### ❌ Mistake 2: Too Few Gates

- Problem: Errors slip through unchecked
- Solution: Add gates where consequences are high
- Fix: Add gates for approval, accuracy, compliance

### ❌ Mistake 3: Gates That Never Trigger

- Problem: Gate defined but Claude never reaches it
- Solution: Test gate by actually reaching it in your work
- Fix: Verify trigger condition is correct

### ❌ Mistake 4: Gates Too Vague

- Problem: Claude doesn't know what approval means
- Solution: Define exactly what Claude shows and what user says
- Fix: Make gate specific and testable

### ✅ Good Gate Examples

- ✅ "Before submitting design, show stakeholder summary and ask: approve?"
- ✅ "Before updating timeline, list 3 facts and ask: any corrections?"
- ✅ "Before delivering report, verify: metrics + format + accuracy complete?"

---

## Testing Your Gates

After you define gates, test them:

1. **Gate Triggers:** Does Claude actually stop at each gate? (Test it)
2. **Gate Content:** Does Claude show the right info? (Test it)
3. **User Options:** Are the options clear? (Test it)
4. **Gate Workflow:** Does approval flow correctly? (Test it)

**If a gate doesn't work:** Update it and try again. Gates are not permanent — they're working documents.

---

## Gate Examples by Project Type

### Design Project (Medium Risk)

- Gate 1: Stakeholder feedback consolidation (accuracy)
- Gate 2: Design direction approval (stakeholder sign-off)
- Gate 3: Brand compliance check (before finalizing)

### Tech Project (Medium Risk)

- Gate 1: Requirements accuracy (factual check)
- Gate 2: Code review approval (team sign-off)
- Gate 3: Deployment readiness (performance/security)

### Operations Project (Low Risk)

- Gate 1: Task completion (checkbox)

### Multi-Channel Operations Project (High Risk)

- Gate 1: Factual accuracy (data verified)
- Gate 2: Data quality check (metrics correct)
- Gate 3: Evidence verification (metrics documented)
- Gate 4: Manager/QA approval (internal reviewer)
- Gate 5: Documentation sign-off (ready to use)
- Gate 6: Stakeholder delivery (before sending out)

---

## Quick Reference: Gate Decision Tree

```
Is your project low risk?
  → YES: Use 1-2 gates (just checkpoints)
  → NO: Go to next question

Is it medium risk?
  → YES: Use 2-3 gates (approval + accuracy + checkpoint)
  → NO: Go to next question

Is it high risk?
  → YES: Use 4-6 gates (all types)
  → NO: Ask for custom guidance
```

---

**Version:** 2.0
**For:** Designing approval gates for your project
**Canonical Location:** `PROJECT-BOOTSTRAP-SYSTEM-v2/APPROVAL-GATE-FRAMEWORK.md`

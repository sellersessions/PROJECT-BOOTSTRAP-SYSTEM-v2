# EXAMPLE PROJECT A: DESIGN - Visual Branding Initiative

This is a **worked example** showing how to customize bootstrap for a medium-risk design project.

**Copy these files to see how customization looks in a real project.**

---

## PROJECT SUMMARY

**Project Name:** Visual Branding Initiative Refresh
**Type:** Design
**Scope:** Update brand visual identity across all digital platforms
**Status:** Phase 1: Discovery & Audit
**Deadline:** March 31, 2026

---

## WHY BOOTSTRAP MATTERS FOR THIS PROJECT

Visual branding requires stakeholder alignment. One wrong direction wastes 3-4 weeks of design work.

If Claude forgets stakeholder preferences, design will be created in the wrong direction.

Bootstrap prevents this: Files (STAKEHOLDER-FEEDBACK.md) are the source of truth, not memory.

---

## CLAUDE'S ROLE

### NOT

- Making design decisions (that's stakeholders)
- Choosing colors/fonts (brand team decides)
- Replacing designer judgment

### YES

- Consolidating stakeholder feedback into structured format
- Cross-referencing feedback with brand guidelines
- Tracking design iterations and version history
- Maintaining approval log
- Identifying feedback patterns (what do stakeholders want?)

---

## KNOWLEDGE SOURCES

**STAKEHOLDER-FEEDBACK.md** — All feedback from brand meetings

- Purpose: Track what stakeholders want
- Contains: Meeting notes, preferences, concerns, feedback themes

**DESIGN-ITERATIONS.md** — Version history of designs

- Purpose: Know which design version is current/approved
- Contains: Draft 1, Draft 2, approval status, notes

**APPROVAL-LOG.md** — Sign-offs from decision makers

- Purpose: Confirm what's been approved
- Contains: Date, approver, decision, any conditions

**BRAND-GUIDELINES.md** — Master brand specs (reference)

- Purpose: Single source of truth for brand standards
- Contains: Colors, fonts, spacing, logo usage rules

---

## WORKFLOW EXAMPLE

**Session 1:**

1. Stakeholder gives feedback in meeting
2. You paste into Claude: "Sarah said modern, not corporate. Mike neutral. Jan wants professional."
3. Claude consolidates into STAKEHOLDER-FEEDBACK.md
4. Claude cross-references with BRAND-GUIDELINES.md
5. Claude identifies pattern: "3 people = modern preference, 1 professional"
6. You approve → Checkpoint saved

**Session 2:**

1. You resume: "Continue with branding project"
2. Claude loads SESSION-STATE.md
3. Claude shows: "Last: Stakeholder feedback consolidated. 3 modern preference. Ready for design phase?"
4. You: "Yes, proceed"
5. Claude activates design recommendations based on feedback
6. No re-explanation needed

---

## APPROVAL GATES

### GATE 1: Stakeholder Feedback Consolidation

**Trigger:** Before updating STAKEHOLDER-FEEDBACK.md

**What Claude Shows:**

```
New feedback from Jan 5 meeting:
- Sarah: "Modern aesthetic, less corporate"
- Mike: "No strong preference"
- Jan: "Keep it professional"

Consolidating. Accurate?
```

**User's Options:**

- ✅ "Yes, consolidate"
- 🔧 "Actually, Sarah also mentioned sustainability"
- ❌ "Hold, let me check my notes"

### GATE 2: Design Direction Approval

**Trigger:** Before recommending design direction

**What Claude Shows:**

```
Stakeholder Preference Summary:
- Modern: 1 strong preference (Sarah)
- Professional: 1 preference (Jan)
- Neutral: 1 (Mike)

Brand alignment: Modern aligns with brand values.
Recommendation: Modern direction.

Approve?
```

**User's Options:**

- ✅ "Approved"
- 🔧 "Modify to modern + professional blend"
- ❌ "Hold, need to check with team"

---

## MEMORY QUERIES

**Query 1: Stakeholder Feedback History**

- What stakeholders have said they want
- Feedback themes (modern vs. traditional vs. professional)
- Meeting dates and who attended

**Query 2: Design Iteration History**

- Version numbers and current status
- Who approved which versions
- Key changes between versions

**Query 3: Approval Decisions**

- Who has approved what
- Any conditional approvals
- Outstanding approvals needed

**Query 4: Brand Guidelines Reference**

- Current brand standards
- Colors, fonts, spacing rules
- What's required vs. optional

---

## SESSION-STATE EXAMPLE

```yaml
Last Checkpoint: "Jan 5 - Stakeholder feedback consolidated. Pattern: Modern preference (3/4). Ready for design recommendations."

Current Status: "Phase 1: Discovery Complete"

Knowledge Sources:
- STAKEHOLDER-FEEDBACK.md: 4 meetings, 12 feedback items
- DESIGN-ITERATIONS.md: Empty (awaiting design phase)
- APPROVAL-LOG.md: 1 direction approved (modern)
- BRAND-GUIDELINES.md: Reference loaded

Next Action: "Provide design mockup recommendations based on modern preference"

Approval Gates Active: 2 gates
- Gate 1: Feedback consolidation (passed)
- Gate 2: Direction approval (pending design phase)
```

---

## WHY THIS EXAMPLE MATTERS

This is a **MEDIUM RISK** project:

- Consequence if wrong: 3-4 weeks of rework
- Gates needed: 2-3
- Stakeholder alignment: Critical
- Bootstrap prevents: Forgetting feedback, design in wrong direction

**Copy this structure for your design projects.**

# TEAM SETUP CHECKLIST - First-Time Project Bootstrap

**Version:** 2.0
**Purpose:** Step-by-step walkthrough to get your first bootstrap running
**Time Required:** 20-30 minutes
**Status:** Follow in order, one item at a time

---

## ✅ PHASE 1: UNDERSTAND (5 minutes)

### Task 1.1: Read the Setup Guide

- [ ] Open: `SETUP-GUIDE.md`
- [ ] Read: "What This System Does" section
- [ ] Confirm: You understand that bootstrap prevents drift

**Success Indicator:** You can explain to someone else why bootstrap matters.

---

### Task 1.2: Identify Your Project Risk Profile

- [ ] Open: `DECISION-TOOLS/Risk-Profile-Questionnaire.md`
- [ ] Answer: 5 questions about your project
- [ ] Determine: Is it low/medium/high risk?

**Success Indicator:** You have a risk profile (e.g., "Medium Risk: Design Project").

---

## ✅ PHASE 2: PREPARE (10 minutes)

### Task 2.1: Copy the Template

- [ ] Open: `TEMPLATES/PROJECT-TEMPLATE-MASTER/`
- [ ] Copy: All 6 files
- [ ] Paste: Into your project folder
- [ ] Folder location: `/[Your Project Name]/bootstrap/`

**Success Indicator:** You have 6 new files in your project folder:

```
your-project/
└── bootstrap/
    ├── BOOTSTRAP-PROTOCOL.md
    ├── CLAUDE.md
    ├── AGENT-MANIFEST.md
    ├── MEMORY-QUERIES.md
    ├── SESSION-STATE.md
    └── CHECKPOINT-GATES.md
```

---

### Task 2.2: Review an Example Project

- [ ] Choose an example matching your risk profile:
  - Low Risk? → EXAMPLE-PROJECT-C-OPERATIONS
  - Medium Risk? → EXAMPLE-PROJECT-A-DESIGN
  - High Risk? → Ask for custom guidance
- [ ] Open: That example's bootstrap folder
- [ ] Review: How they customized CLAUDE.md and CHECKPOINT-GATES.md
- [ ] Note: What patterns you can copy for your project

**Success Indicator:** You've seen a working example and understand the customization pattern.

---

## ✅ PHASE 3: CUSTOMIZE (10 minutes)

### Task 3.1: Fill In CLAUDE.md

- [ ] Open: Your `bootstrap/CLAUDE.md`
- [ ] Search: `[PROJECT-SPECIFIC]`
- [ ] Fill In (required sections):
  - [ ] Project Name
  - [ ] Project Type (Design / Tech / Operations / Other)
  - [ ] Project Scope (1 sentence: what's the end goal?)
  - [ ] Status (what phase are you in?)
  - [ ] What This Project Is About (2-3 sentences)
  - [ ] Claude's Role — What Claude does and doesn't do

**Success Indicator:** CLAUDE.md has no `[PROJECT-SPECIFIC]` markers remaining (all filled in).

---

### Task 3.2: Design Your Approval Gates

- [ ] Open: `DECISION-TOOLS/Gate-Selector.md`
- [ ] Use: Your risk profile to select 2-6 gates
- [ ] Open: Your `bootstrap/CHECKPOINT-GATES.md`
- [ ] For each gate you need:
  - [ ] Copy a gate template from the decision tool
  - [ ] Customize: When it triggers, what it checks, what approval looks like
  - [ ] Delete: Gates you don't need

**Example:** If you're medium risk (design), you might need:

- Gate 1: Stakeholder feedback consolidation (accuracy check)
- Gate 2: Approval before finalizing designs

**Success Indicator:** CHECKPOINT-GATES.md has 2-6 specific gates for YOUR project (not generic).

---

### Task 3.3: Identify Your Knowledge Sources

- [ ] Think: What files do you need Claude to remember?
  - Timeline? (project phases, deliverables)
  - Feedback? (stakeholder comments, decisions)
  - Evidence? (screenshots, documents, references)
  - People? (who's involved, contact info)
  - Quality? (metrics, testing results)
- [ ] List: 3-5 knowledge source files you'll maintain
- [ ] Open: Your `bootstrap/CLAUDE.md`
- [ ] Update: "KNOWLEDGE SOURCES" section with your files

**Example Files:**

- STAKEHOLDER-FEEDBACK.md (design project)
- REQUIREMENTS.md (tech project)
- TASK-LOG.md (operations project)

**Success Indicator:** You have 3-5 knowledge source files listed, and you understand what each one stores.

---

### Task 3.4: Define Your Memory Queries

- [ ] Open: Your `bootstrap/MEMORY-QUERIES.md`
- [ ] Read: The example queries
- [ ] Customize: 3-5 queries specific to YOUR project
  - What timeline dates matter?
  - What patterns should Claude recognize?
  - What evidence should Claude track?
  - What people/stakeholders should Claude remember?

**Example — Design Project Query:**

```markdown
## QUERY 1: STAKEHOLDER FEEDBACK HISTORY

**What to Query:**

- All feedback from meetings (color preferences, tone, style)
- Stakeholder decisions (what's been approved?)
- Design direction (modern? corporate? playful?)

**Expected Result:**

- 5+ feedback items
- Current approved direction
- Any rejected directions

**Files:** STAKEHOLDER-FEEDBACK.md, APPROVAL-LOG.md
```

**Success Indicator:** MEMORY-QUERIES.md has 3-5 specific queries (not generic).

---

### Task 3.5: List Your Orchestrators & Agents

- [ ] Open: `DECISION-TOOLS/Agent-Selector.md`
- [ ] Answer: What MCPs/agents/skills do you have available?
  - Don't know? That's fine — move to Task 3.6
- [ ] Open: Your `bootstrap/AGENT-MANIFEST.md`
- [ ] Update: Orchestrators (Context Manager + Task Decomposition Expert)
- [ ] Update: Optional agents (if you know which you have)

**Note:** If you don't know your MCPs/agents yet, leave the optional section blank. Move to Task 3.6.

**Success Indicator:** AGENT-MANIFEST.md has been updated (even if optional agents are left TBD).

---

## ✅ PHASE 4: DEPENDENCIES (5 minutes)

### Task 4.1: Answer the Dependencies Questionnaire

- [ ] Open: `DEPENDENCIES-AND-TOOLS.md`
- [ ] Read: The interactive questionnaire
- [ ] Answer: Questions about your setup
  - Do you have Claude Desktop installed?
  - Do you know what MCPs you have?
  - Are you using any special agents?
  - Do you have GitHub? (Optional)

**Note:** This is a self-assessment. Not all questions have definite answers yet.

**Success Indicator:** You've answered the questionnaire and identified what you're missing (if anything).

---

### Task 4.2: Note Any Gaps

- [ ] Create: A simple text note of any missing pieces
  - Example: "Need to install Sequential Thinking MCP"
  - Example: "Not sure if I have Pattern Recognition agent"
- [ ] Keep: This note in your project folder
- [ ] Plan: How/when to fill these gaps (later)

**Success Indicator:** You've documented what you might need and when.

---

## ✅ PHASE 5: LOCK IN (5 minutes)

### Task 5.1: Create Your First SESSION-STATE.md

- [ ] Open: Your `bootstrap/SESSION-STATE.md`
- [ ] Update:
  - [ ] Project Name (from CLAUDE.md)
  - [ ] Current Date
  - [ ] Status: "Phase 1: Bootstrap Initialized"
  - [ ] What's Done: "Bootstrap files customized and locked in"
  - [ ] What's Pending: "First real cycle — awaiting first project input"
- [ ] Keep: The structure/format (don't change templates)

**Example:**

```markdown
## CURRENT CHECKPOINT

**What's Done:**

- ✅ Bootstrap files customized
- ✅ Approval gates defined (2 gates)
- ✅ Knowledge sources identified (STAKEHOLDER-FEEDBACK.md, TASK-LOG.md)

**What's Pending:**

- ⏳ First project input (awaiting stakeholder feedback)
- ⏳ First memory queries executed (ready on demand)

**Next Immediate Action:**
User provides first batch of stakeholder feedback → Claude consolidates into knowledge sources
```

**Success Indicator:** SESSION-STATE.md reflects your current project state and what's next.

---

### Task 5.2: Test the Bootstrap

- [ ] Open: Claude Code in VS Code
- [ ] Paste this message:

```
I'm working on: [Your Project Name]
Location: [Your project folder path]

Please read BOOTSTRAP-PROTOCOL.md first.
```

- [ ] Watch: Claude reads your bootstrap files
- [ ] Confirm: Claude shows your checkpoint and asks for approval

**Success Indicator:** Claude reads your customized bootstrap and returns your project state (no drift).

---

## ✅ PHASE 6: READY TO WORK (Ongoing)

### Task 6.1: Maintain Your Knowledge Sources

- [ ] Create: Your 3-5 knowledge source files (from Task 3.3)
- [ ] Add: Your first entries to each file
- [ ] Example — Design Project:
  - Create: `STAKEHOLDER-FEEDBACK.md` → Add first meeting notes
  - Create: `APPROVAL-LOG.md` → Add first approvals
  - Create: `DESIGN-ITERATIONS.md` → Add first design version

**Success Indicator:** You have your knowledge source files created and seeded with initial data.

---

### Task 6.2: You're Ready

- [ ] ✅ Bootstrap customized
- [ ] ✅ Gates defined
- [ ] ✅ Knowledge sources created
- [ ] ✅ Claude tested and working
- [ ] ✅ First checkpoint saved

**Next Session:** Tell Claude "Continue with [Project Name]" and watch it resume exactly where you left off.

---

## Troubleshooting

### Problem: "Claude doesn't remember my project"

**Solution:** Remind Claude: "Please read BOOTSTRAP-PROTOCOL.md first, then SESSION-STATE.md"

### Problem: "I'm not sure if I have the right MCPs/agents"

**Solution:** That's okay. You can work without them. Use the core bootstrap features first, add optional agents later.

### Problem: "Claude approved something I didn't want approved"

**Solution:** Update SESSION-STATE.md with the correct state, then tell Claude "Actually, let's mark that as pending. Here's the correction..."

### Problem: "My project doesn't fit the gates/knowledge sources"

**Solution:** Customize further. Update the files to match your actual workflow, then lock in the new version.

---

## Success Metrics

After completing this checklist, you should be able to:

- ✅ Explain what bootstrap does and why it matters
- ✅ Identify your project's risk profile
- ✅ Customize bootstrap files for your specific project
- ✅ Define approval gates that make sense for YOUR work
- ✅ Create knowledge source files Claude will maintain
- ✅ Tell Claude to read bootstrap and watch it load your project state
- ✅ See Claude resume work exactly where you left off (zero drift)

---

## Timeline Reference

- **Phase 1 (Understand):** 5 minutes
- **Phase 2 (Prepare):** 10 minutes
- **Phase 3 (Customize):** 10 minutes
- **Phase 4 (Dependencies):** 5 minutes
- **Phase 5 (Lock In):** 5 minutes
- **Total:** 35 minutes first time, 10 minutes for additional projects

---

## Next: Start Your First Real Cycle

Once you've locked in bootstrap:

1. **Provide** Claude with first project input (data, feedback, requirements)
2. **Watch** Claude consolidate into your knowledge sources
3. **Approve** at each gate
4. **Update** SESSION-STATE.md (Claude does this)
5. **Next Session:** Resume exactly here

---

**Version:** 2.0
**For:** First-time bootstrap setup
**Canonical Location:** `PROJECT-BOOTSTRAP-SYSTEM-v2/TEAM-SETUP-CHECKLIST.md`

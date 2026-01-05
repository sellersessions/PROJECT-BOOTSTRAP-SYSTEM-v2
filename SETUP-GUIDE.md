# PROJECT BOOTSTRAP SYSTEM v2 - SETUP GUIDE

**Version:** 2.0
**Purpose:** Team-friendly framework to prevent context drift in Claude Code projects
**Status:** Ready to use
**For:** Teams without GitHub expertise who need guardrails in Claude Code

---

## What This System Does

Bootstrap prevents **context drift** — when Claude forgets project state between sessions. Instead of relying on memory, this system uses **file-based checkpoints** that Claude reads FIRST every session.

**Promise:** No drift. Same state every session. Full team control.

---

## Quick Start (15 Minutes)

### Step 1: Understand Your Risk Profile

- Low risk? (simple task) → 1-2 approval gates needed
- Medium risk? (team collab) → 2-3 approval gates needed
- High risk? (financial/technical) → 4-6 approval gates needed

→ Use: **DECISION-TOOLS/Risk-Profile-Questionnaire.md**

### Step 2: Customize the Template

- Copy: `TEMPLATES/PROJECT-TEMPLATE-MASTER/` to your project folder
- Search for: `[PROJECT-SPECIFIC]` markers
- Fill in: Project name, purpose, stakes, Claude's role
- Customize: Approval gates based on risk profile

→ Use: **CUSTOMIZATION-GUIDE.md**

### Step 3: Set Up Your Environment

- Answer: "What MCPs/agents/skills do you have?"
- Identify: Which knowledge sources you need (timeline? patterns? evidence? people?)
- Lock in: Your customized bootstrap files

→ Use: **TEAM-SETUP-CHECKLIST.md** + **DEPENDENCIES-AND-TOOLS.md**

### Step 4: Start Working

Paste this into Claude Code:

```
I'm working on [Project Name] in: [folder path]
Please read BOOTSTRAP-PROTOCOL.md first, then load SESSION-STATE.md.
```

Claude will:

1. Load SESSION-STATE.md (last checkpoint)
2. Execute memory queries
3. Show you: "Last checkpoint: [X]. Ready to continue? (Y/N/Modify)"
4. Wait for your approval
5. Proceed with exact state from last session

---

## What's Inside

### 📋 Core Documentation (Read in Order)

1. **SETUP-GUIDE.md** ← YOU ARE HERE
2. **CUSTOMIZATION-GUIDE.md** — How to customize for your project
3. **TEAM-SETUP-CHECKLIST.md** — Step-by-step first-time setup
4. **DEPENDENCIES-AND-TOOLS.md** — What MCPs/agents you need (interactive)

### 🛠️ Framework Files (Reference as Needed)

- **APPROVAL-GATE-FRAMEWORK.md** — How to design gates for your risk profile
- **ORCHESTRATOR-PATTERN.md** — How orchestrator agents work
- **KNOWLEDGE-SOURCE-TIERS.md** — Which knowledge sources fit your project

### 📦 Template Files (Copy & Customize)

- **TEMPLATES/PROJECT-TEMPLATE-MASTER/** — The 6 core bootstrap files
- **TEMPLATES/EXAMPLES/** — 3 worked examples (Design, Tech, Operations)

### 🎯 Decision Tools (Use to Plan)

- **DECISION-TOOLS/Risk-Profile-Questionnaire.md** — Is your project low/medium/high risk?
- **DECISION-TOOLS/Gate-Selector.md** — Which approval gates do you need?
- **DECISION-TOOLS/Agent-Selector.md** — Which orchestrators help your project?
- **DECISION-TOOLS/Knowledge-Source-Selector.md** — Timeline? Patterns? Evidence?

---

## How Bootstrap Prevents Drift

### Without Bootstrap

```
Session 1: "Build landing page"
→ Claude does work
→ Session ends

Session 2: "Continue with landing page"
→ Claude: "What were we working on?"
→ You: "Explain everything again"
→ 5-10 minutes lost, context reset
```

### With Bootstrap

```
Session 1: "Build landing page"
→ Claude reads BOOTSTRAP-PROTOCOL.md
→ Claude loads SESSION-STATE.md (checkpoint)
→ Claude shows: "Last: Designed header. Ready to build CTA section?"
→ You: "Yes"
→ Claude continues exactly where you left off

Session 2: "Continue with landing page"
→ Claude reads BOOTSTRAP-PROTOCOL.md
→ Claude loads SESSION-STATE.md (checkpoint)
→ Claude shows: "Last: Built CTA section. Ready for mobile optimization?"
→ Zero re-explanation needed
→ No drift, no context loss
```

---

## For Different Risk Profiles

### 🟢 LOW RISK (Simple Tasks)

- Projects: Task lists, note consolidation, simple research
- Gates needed: 1-2 (just SESSION-STATE checkpoint)
- Time to setup: 5 minutes
- Example: EXAMPLE-PROJECT-C-OPERATIONS

### 🟡 MEDIUM RISK (Team Collaboration)

- Projects: Design feedback, team documentation, project coordination
- Gates needed: 2-3 (approval + accuracy + sign-off)
- Time to setup: 10 minutes
- Example: EXAMPLE-PROJECT-A-DESIGN

### 🔴 HIGH RISK (Financial/Technical/Critical)

- Projects: Multi-channel inventory sync, financial reporting, product accuracy
- Gates needed: 4-6 (factual + patterns + evidence + accuracy + checkpoint + approval)
- Time to setup: 15 minutes
- Example: Custom framework (contact us for complex cases)

---

## Common Questions

**Q: Do I need GitHub?**
A: No. Bootstrap works 100% locally. GitHub is optional (for backup).

**Q: Do I need to know what MCPs/agents are?**
A: No. DEPENDENCIES-AND-TOOLS.md will guide you through identifying what you have.

**Q: Can I change things after I lock them in?**
A: Yes. Update the files and commit the changes to your checkpoint.

**Q: What if Claude forgets the bootstrap protocol?**
A: If it happens, remind Claude: "Please read BOOTSTRAP-PROTOCOL.md first." That locks it back in.

**Q: How many people can use one bootstrap?**
A: One person per bootstrap instance. If team members collaborate, each gets their own bootstrap folder with shared knowledge sources.

---

## Files Explained (Quick Reference)

| File                  | Purpose                         | When You Use It                              |
| --------------------- | ------------------------------- | -------------------------------------------- |
| BOOTSTRAP-PROTOCOL.md | Mandatory startup sequence      | Every session (Claude reads automatically)   |
| CLAUDE.md             | Project configuration & context | Session start (after protocol confirms)      |
| AGENT-MANIFEST.md     | Which agents can help           | Session start (orchestrators reference this) |
| MEMORY-QUERIES.md     | What to load from history       | Session start (context manager runs these)   |
| SESSION-STATE.md      | Current checkpoint              | Session start & end (Claude updates it)      |
| CHECKPOINT-GATES.md   | When to ask for approval        | During work (Claude pauses at gates)         |

---

## Next Steps

1. **Read:** CUSTOMIZATION-GUIDE.md (understand what you can change)
2. **Answer:** Risk-Profile-Questionnaire.md (is your project low/medium/high risk?)
3. **Copy:** PROJECT-TEMPLATE-MASTER/ into your project folder
4. **Fill In:** [PROJECT-SPECIFIC] markers with your project details
5. **Review:** Examples (EXAMPLE-PROJECT-A-DESIGN, etc.) to see how it works
6. **Lock In:** Run through TEAM-SETUP-CHECKLIST.md
7. **Start:** Tell Claude to read BOOTSTRAP-PROTOCOL.md

---

## Philosophy

Bootstrap is **slow + accurate** vs. **fast + wrong.**

For simple tasks, bootstrap might feel like overkill. For high-stakes projects, it's essential.

The framework works the same way for both — you just use fewer gates for simple work.

**Core principle:** Files are truth. Memory is optional. Drift is prevented.

---

**Created:** January 2026
**For:** Teams working in Claude Code without GitHub expertise
**Canonical Location:** `PROJECT-BOOTSTRAP-SYSTEM-v2/SETUP-GUIDE.md`

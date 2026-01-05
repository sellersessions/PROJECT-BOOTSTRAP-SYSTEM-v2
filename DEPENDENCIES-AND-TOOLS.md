# DEPENDENCIES AND TOOLS - What MCPs/Agents You Need

**Version:** 2.0
**Purpose:** Interactive questionnaire to identify what you have and what bootstrap needs
**Status:** Self-assessment (not all answers are definite)
**Format:** Claude will ask you these questions. Answer as best you can.

---

## BEFORE YOU START: What is This?

Bootstrap uses **MCPs (Model Context Protocols), Agents, Skills, and Plugins** to work effectively.

You don't need to understand them completely. But Claude needs to know:

- What's installed on YOUR computer?
- What can Claude access in YOUR VS Code?
- What agents do YOU have available?

This questionnaire helps figure that out.

---

## SECTION A: YOUR SETUP (Answer These Questions)

### Question A1: How are you running Claude?

- [ ] Claude Desktop (installed on your computer)
- [ ] Claude in VS Code (via extension)
- [ ] Claude in web browser (claude.ai)
- [ ] Not sure

**Why it matters:** MCPs only work with Claude Desktop or VS Code extension. Web browser is limited.

---

### Question A2: Do you have Claude Desktop installed?

- [ ] Yes, I have Claude Desktop
- [ ] No, I only use VS Code extension
- [ ] I use both

**Why it matters:** This determines what MCPs you can use.

---

### Question A3: Have you set up any MCPs (Model Context Protocols)?

- [ ] Yes, I have some MCPs installed
- [ ] No, I don't have any MCPs
- [ ] Not sure what MCPs are

**Why it matters:** MCPs give Claude access to external tools/data.

**If YES:** Tell Claude which MCPs you have:

- Sequential Thinking MCP?
- Context7 MCP?
- Notion integration MCP?
- Others? (name them)

---

### Question A4: Are you using VS Code with extensions?

- [ ] Yes, VS Code is my main tool
- [ ] No, I don't use VS Code
- [ ] I use VS Code but don't have extensions

**Why it matters:** Bootstrap works best IN VS Code. Extensions add functionality.

---

### Question A5: Do you use GitHub?

- [ ] Yes, I push my work to GitHub
- [ ] No, I work locally only
- [ ] I have GitHub but don't use it often

**Why it matters:** Bootstrap works offline. GitHub is optional (backup only).

---

## SECTION B: WHAT BOOTSTRAP NEEDS

### B1: Context Manager Orchestrator

**Question:** Does your project need to remember history across sessions?

- **Answer:** YES (almost all projects)
- **What it needs:** Your knowledge source files (DAILY-TIMELINE.md, FEEDBACK-LOG.md, etc.)
- **Setup:** You maintain these files; Claude reads them each session

✅ **This is included in all bootstrap setups.**

---

### B2: Task Decomposition Expert Orchestrator

**Question:** Does your project involve breaking work into steps?

- **Answer:** YES (almost all projects)
- **What it needs:** Clear task definitions and approval gates
- **Setup:** You define your gates; Claude runs them

✅ **This is included in all bootstrap setups.**

---

### B3: Pattern Recognition Agent (Optional)

**Question:** Does your project involve pattern analysis?

**Examples:**

- Design feedback patterns? (what stakeholders like)
- Code quality patterns? (common bugs, performance issues)
- Behavioral patterns? (repeating incidents, trends)

**If YES:**

- [ ] Does your system have a Pattern Recognition agent available?
- [ ] If yes, we can activate it in AGENT-MANIFEST.md
- [ ] If no, bootstrap still works without it

---

### B4: Document Formatter Agent (Optional)

**Question:** Do you need Claude to maintain consistent formatting?

**Examples:**

- Markdown consistency across files
- Timestamp standardization
- Table formatting
- Code snippet styling

**If YES:**

- [ ] Does your system have a Document Formatter available?
- [ ] Common name: "Document Formatter" or "Code Formatter"
- [ ] If yes, we can activate it in AGENT-MANIFEST.md

---

### B5: Error Detective Agent (Optional)

**Question:** Do you need Claude to find inconsistencies?

**Examples:**

- Conflicting information between files
- Duplicate entries in timeline
- Contradictory feedback from stakeholders
- Missing references

**If YES:**

- [ ] Does your system have an Error Detective or Source Analysis agent?
- [ ] If yes, we can activate it in AGENT-MANIFEST.md

---

### B6: Timeline/Timestamp Manager Agent (Optional)

**Question:** Do you need accurate date/time tracking?

**Examples:**

- Project tasks with deadlines
- Incident timeline with timestamps
- Version history with dates
- Meeting schedules

**If YES:**

- [ ] Does your system have a Timestamp Manager or Timeline agent?
- [ ] Do you have timezone requirements? (e.g., UK time, local time)
- [ ] If yes, we can activate it in AGENT-MANIFEST.md

---

## SECTION C: WHAT YOU MIGHT NOT HAVE (But Could Add)

### C1: Sequential Thinking MCP

**What it is:** Extended thinking for Claude (longer analysis)
**When you'd use it:** Complex pattern analysis, multi-step decision making
**Is it installed?** Check with Claude: "Do I have Sequential Thinking MCP available?"

### C2: Notion Integration

**What it is:** Claude can read/write to Notion
**When you'd use it:** If your knowledge sources are in Notion
**Is it installed?** Check with Claude: "Do I have Notion MCP available?"

### C3: GitHub Integration

**What it is:** Claude can commit/push your bootstrap files
**When you'd use it:** If you want automatic backups to GitHub
**Is it installed?** Check with Claude: "Do I have GitHub CLI available?"

### C4: Custom Sub-Agents

**What it is:** Specialized agents from your team's repo
**When you'd use it:** Project-specific analysis (e.g., "SEO Optimizer", "Code Reviewer")
**Are they available?** Ask your team: "What custom agents do we have?"

---

## SECTION D: ANSWERING THE QUESTIONS (For Claude)

When Claude asks you these questions, here's how to answer:

### If You Know Your Setup

```
I have:
- Claude Desktop ✅
- VS Code with Claude extension ✅
- Sequential Thinking MCP ✅
- GitHub (local repo only)

I don't know if I have:
- Pattern Recognition Agent
- Document Formatter
```

### If You're Not Sure

```
I'm not sure what I have. I work in:
- VS Code
- Claude Code extension
- Local project folder (no GitHub)

Can you help me figure out what MCPs/agents are available?
```

### If You Want to Keep It Simple

```
I just want to use the basic bootstrap. No special MCPs/agents needed.
Let me know if I need anything.
```

---

## WHAT BOOTSTRAP NEEDS (Minimum)

**Must Have:**

- [ ] Claude Desktop OR VS Code extension
- [ ] Local project folder (can be on your computer or network)
- [ ] Text editor (VS Code or similar)

**Nice to Have:**

- [ ] Sequential Thinking MCP (for complex projects)
- [ ] GitHub (for backup, optional)
- [ ] Any pattern recognition agents (for analysis-heavy projects)

**Completely Optional:**

- [ ] Multiple MCPs or custom agents
- [ ] Notion integration
- [ ] Enterprise tools

---

## NEXT STEPS

Once you've answered these questions:

1. **Tell Claude:** "Here's what I have: [your answers]"
2. **Claude will say:** "Great. Here's what we can use in your bootstrap."
3. **Update:** AGENT-MANIFEST.md with what you have
4. **Continue:** With TEAM-SETUP-CHECKLIST.md

---

## Bootstrap Still Works If You Have Nothing

Even if you answer "no" to all optional questions:

- ✅ Bootstrap prevents drift (files are truth)
- ✅ Approval gates work (manual approval)
- ✅ Session state saves (you update it)
- ✅ Knowledge sources maintain (you manage files)

You don't NEED MCPs/agents. They just make things faster.

---

## Troubleshooting: "I Don't Know What I Have"

**Option 1: Ask Claude**
Paste this into Claude: "What MCPs and agents do I have available in this environment?"
Claude will scan and tell you.

**Option 2: Check VS Code Extensions**

- Open VS Code
- Go to Extensions (⇧⌘X)
- Look for: Any Claude-related or MCP-related extensions

**Option 3: Check Claude Desktop**

- Open Claude Desktop
- Go to Settings (⚙️)
- Look for: Connected tools, MCPs, or integrations section

**Option 4: Just Start Simple**

- Start bootstrap with NO special agents
- Use basic features first
- Add agents later if needed

---

**Version:** 2.0
**For:** Understanding your setup and what bootstrap needs
**Canonical Location:** `PROJECT-BOOTSTRAP-SYSTEM-v2/DEPENDENCIES-AND-TOOLS.md`

**Remember:** You don't need to be an expert. Bootstrap is designed to work with whatever setup you have.

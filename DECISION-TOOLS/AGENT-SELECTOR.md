# Agent-Selector: Which MCPs and Agents Do You Need?

**Purpose:** Identify which Anthropic MCPs, custom agents, or external tools your project needs. Use to populate AGENT-MANIFEST.md.

**Prerequisites:** You understand your project scope (from CLAUDE.md).

**Time:** ~10 minutes

---

## HOW TO USE THIS

1. Answer the questions below to identify needed MCPs
2. Rate likelihood (High/Medium/Low)
3. Copy selected MCPs to your AGENT-MANIFEST.md
4. If not available in Anthropic's MCP list, mark as "Custom Tool" or "Not Needed"

---

## MCP CATEGORIES & COMMON USE CASES

### DEVELOPMENT & CODE (MCPs)

**Q: Do you need code assistance?**

**Git/GitHub MCP** (GitHub integration)

- Use if: Using GitHub for version control, need to reference repos, pull latest code
- Likelihood: HIGH if team codes, LOW if no code
- How: Link GitHub projects, reference branches, pull integration docs

**Filesystem MCP** (Local file access)

- Use if: Creating/modifying local files, need to browse project structure
- Likelihood: HIGH for 90% of projects
- How: Claude reads/edits project files

**Bash/Shell MCP** (Terminal execution)

- Use if: Running builds, automation, command-line tools
- Likelihood: MEDIUM for ops/DevOps, LOW for non-technical
- How: Execute scripts, verify builds, run tests

**SQLite MCP** (Database queries)

- Use if: Project involves database, need to query/analyze data
- Likelihood: HIGH if data-driven, LOW if data-minimal
- How: Query data, export results, validate data integrity

---

### DATA & ANALYTICS (MCPs)

**Q: Do you need to work with data or analytics?**

**Google Drive MCP**

- Use if: Sharing docs via Google Drive, need to read shared documents
- Likelihood: MEDIUM if using Google Workspace
- How: Read/update Google Sheets, docs

**Slack MCP** (Slack integration)

- Use if: Team communication is in Slack, need to reference messages/threads
- Likelihood: MEDIUM if Slack-based team
- How: Fetch messages, post summaries to Slack

**Notion MCP** (Notion integration)

- Use if: Using Notion for project tracking, specs, documentation
- Likelihood: MEDIUM to HIGH if Notion-based
- How: Read Notion databases, update project tracking

**VS Code MCP**

- Use if: Analyzing code structure, need IDE-level insights
- Likelihood: MEDIUM if code project
- How: Browse files, understand structure

---

### KNOWLEDGE & RESEARCH (MCPs)

**Q: Do you need external knowledge or research?**

**Web Search MCP** (Browse internet)

- Use if: Researching external topics, need current information
- Likelihood: MEDIUM for discovery, LOW once research complete
- How: Search for information, verify facts

**Knowledge Base MCP** (Custom database)

- Use if: Project needs centralized knowledge (FAQs, docs, precedents)
- Likelihood: HIGH for ongoing projects, LOW for one-time projects
- How: Query internal documentation

---

### COMMUNICATION & COORDINATION (MCPs/Agents)

**Q: Do you need orchestration or multi-agent coordination?**

**Context Manager Agent** (Custom agent)

- Use if: Need intelligent context loading, session persistence
- Likelihood: HIGH for multi-session projects
- How: Loads SESSION-STATE.md, MEMORY-QUERIES, coordination

**Task Decomposition Agent** (Custom agent)

- Use if: Complex projects need intelligent task breaking down
- Likelihood: MEDIUM to HIGH for complex projects
- How: Breaks large tasks into sub-tasks, manages workflow

**Stakeholder Communication Agent** (Custom agent)

- Use if: Multiple stakeholders, need to track alignment
- Likelihood: HIGH for cross-team projects
- How: Manages stakeholder notifications, tracks concerns

**Quality Assurance Agent** (Custom agent)

- Use if: Accuracy/quality is critical (financial, technical, data integrity)
- Likelihood: HIGH for high-risk projects
- How: Reviews work before gate approvals

---

## QUESTIONNAIRE: WHAT MCPs DO YOU NEED?

### Section 1: Project Type

**Q1: What is the primary nature of your project?**

- [ ] Software development/code → Likely need: Git, Filesystem, Bash, SQLite
- [ ] Documentation/writing → Likely need: Filesystem, Notion, Google Drive
- [ ] Data analysis → Likely need: SQLite, Google Drive, Filesystem
- [ ] Cross-team coordination → Likely need: Slack, Context Manager Agent, Stakeholder Agent
- [ ] Research/discovery → Likely need: Web Search, Knowledge Base
- [ ] Operations/process management → Likely need: Filesystem, Notion

### Section 2: Collaboration Scope

**Q2: How many people collaborate on this project?**

- [ ] Just me (solo) → Lower MCP needs
- [ ] 2-3 people (small team) → Need: Slack or Notion for coordination
- [ ] 4+ people (large team) → Need: Slack, Notion, Stakeholder Agent
- [ ] Cross-functional teams → Need: All coordination MCPs

**Q3: Where is your shared information stored?**

- [ ] Google Drive → Need: Google Drive MCP
- [ ] Notion → Need: Notion MCP
- [ ] GitHub/GitLab → Need: Git MCP
- [ ] Slack → Need: Slack MCP
- [ ] Mix of above → Need: Multiple MCPs
- [ ] Local files only → Need: Filesystem MCP

### Section 3: Complexity & Risk

**Q4: How complex is this project?**

- [ ] Simple/straightforward → Fewer MCPs needed
- [ ] Moderately complex → Standard set of MCPs
- [ ] Very complex → Multiple MCPs + custom agents

**Q5: How critical is accuracy/quality?**

- [ ] Low stakes → Standard tooling
- [ ] Medium stakes → Add Quality Assurance Agent
- [ ] High stakes (financial/technical) → Add Quality Assurance Agent + custom validation

### Section 4: Timeline & Evolution

**Q6: How long is the project timeline?**

- [ ] <1 month → Minimal MCPs, focus on core needs only
- [ ] 1-3 months → Standard MCPs for persistence
- [ ] > 3 months → Full MCP suite + custom agents for efficiency

**Q7: Will the project evolve or change scope?**

- [ ] No, scope is fixed → Static MCP set
- [ ] Maybe, some uncertainty → Choose flexible MCPs that scale
- [ ] Likely, evolving requirements → Choose MCPs that support pivoting

---

## MCP SELECTION MATRIX

| Project Type         | Filesystem | Git   | Bash | SQLite | Slack | Notion | Web Search | Agents Needed      |
| -------------------- | ---------- | ----- | ---- | ------ | ----- | ------ | ---------- | ------------------ |
| **Software Dev**     | YES        | YES   | YES  | YES    | MAYBE | MAYBE  | LOW        | Task Decomposition |
| **Documentation**    | YES        | MAYBE | NO   | NO     | MAYBE | YES    | MEDIUM     | Context Manager    |
| **Data Analysis**    | YES        | MAYBE | YES  | YES    | MAYBE | MAYBE  | MEDIUM     | Task Decomposition |
| **Cross-team Coord** | YES        | MAYBE | NO   | NO     | YES   | YES    | LOW        | All 3 Agents       |
| **Operations**       | YES        | NO    | NO   | NO     | YES   | YES    | LOW        | Context Manager    |
| **Research**         | YES        | MAYBE | NO   | MAYBE  | NO    | YES    | HIGH       | None needed        |

---

## YOUR MCP SELECTION

**Copy this template and fill in:**

```markdown
## MCPs Selected for This Project

### Required MCPs (always)

- [ ] Filesystem MCP (for reading/writing project files)

### Chosen MCPs

- [ ] Git MCP (reason: \_\_\_)
- [ ] Slack MCP (reason: \_\_\_)
- [ ] Notion MCP (reason: \_\_\_)
- [ ] SQLite MCP (reason: \_\_\_)
- [ ] Google Drive MCP (reason: \_\_\_)
- [ ] Web Search MCP (reason: \_\_\_)
- [ ] Bash/Shell MCP (reason: \_\_\_)
- [ ] VS Code MCP (reason: \_\_\_)

### Custom Agents (pick which orchestrators you need)

- [ ] Context Manager (multi-session persistence)
- [ ] Task Decomposition Expert (complex task breaking)
- [ ] Stakeholder Communication Agent (cross-team coordination)
- [ ] Quality Assurance Agent (accuracy critical projects)

### Tools NOT Needed (why)

- [Tool]: [Reason it's not needed]
```

---

## IMPLEMENTATION: ADD TO AGENT-MANIFEST.md

### Step 1: Copy Selected MCPs

From your selections above, copy the MCP list to AGENT-MANIFEST.md under "Available MCPs".

Format:

```markdown
## Available MCPs in This Project

### Orchestrator Agents

- **Context Manager:** Loads session state and knowledge queries
- **Task Decomposition Expert:** Breaks complex tasks into sub-tasks

### Tool MCPs

- **Filesystem:** Read/write project files
- **Git:** Access GitHub repos
- **Slack:** Reference team messages
  [etc.]
```

### Step 2: Define Agent Selection Rules

In AGENT-MANIFEST.md, add decision rules for when each agent is used.

Example:

```markdown
## Agent Selection Rules

**When to use Context Manager:**

- Multi-session project
- User hasn't specified session context
- Opening checkpoint files

**When to use Task Decomposition Expert:**

- User task is complex (multiple parts)
- User didn't specify exact sequence
- Risk of missing dependencies

**When to use Stakeholder Agent:**

- Decision affects multiple departments
- Gate 4 (Stakeholder Alignment) triggered
- Communication plan needed
```

### Step 3: Define Fallback Rules

Specify: If a needed MCP is unavailable, what's the fallback?

Example:

```markdown
## Fallback Rules

**If Slack MCP unavailable:**

- Use Notion as communication source instead
- Ask user to manually copy Slack summaries

**If Notion MCP unavailable:**

- User maintains local Notion-export file
- Claude reads file directly
```

---

## CHECKLIST: MCPs READY?

- [ ] Listed required MCPs (Filesystem is always required)
- [ ] Listed chosen MCPs with reasons
- [ ] Listed agents (at least Context Manager for multi-session)
- [ ] Added to AGENT-MANIFEST.md
- [ ] Defined selection rules
- [ ] Defined fallback rules
- [ ] Tested first MCP usage in session 1
- [ ] Documented any issues or limitations

---

## MCP BEST PRACTICES

### ✅ DO:

- **Start with essentials.** Add MCPs as needed, don't overload.
- **Test each MCP early.** Don't discover issues 3 months in.
- **Document fallbacks.** What if MCP fails? Have a plan.
- **Review quarterly.** Are you using each MCP? Remove unused ones.

### ❌ DON'T:

- **Add MCPs "just in case."** Only use what you need.
- **Assume MCPs always work.** Have fallbacks.
- **Forget about permissions.** Ensure Claude can access Slack/GitHub/etc.
- **Mix too many external tools.** Keep integrations manageable.

---

## TROUBLESHOOTING

**MCP isn't connecting:**

- Check authentication (GitHub token, Slack workspace, etc.)
- Check permissions (does Claude's account have access?)
- Check MCP documentation (some have specific setup steps)
- Fallback: Use local files until connection restored

**Too many MCPs, project is slow:**

- Remove MCPs not used in last week
- Combine MCPs where possible (e.g., Google Drive + Gmail)
- Prioritize: Keep high-impact MCPs, remove nice-to-have

**New MCP needed mid-project:**

- Stop, install/test, then update AGENT-MANIFEST.md
- Don't add untested MCPs to active session
- Document reason for late addition

---

## NEXT STEPS

1. Answer the questionnaire above
2. Build your MCP selection matrix
3. Copy selections to AGENT-MANIFEST.md
4. Test each MCP in your first session
5. Document any issues or customizations

---

## FAQ

**Q: Do I need all these MCPs?**
A: No. Use only what you need. Filesystem is always required; others are optional based on your project.

**Q: What if Anthropic doesn't offer the MCP I need?**
A: Build a custom tool or use a workaround. Document in AGENT-MANIFEST.md under "Custom Tools".

**Q: Can MCPs be added/removed mid-project?**
A: Yes. Just update AGENT-MANIFEST.md and test the new MCP before using in critical work.

**Q: How do I know if an MCP is working?**
A: Test it in session 1. Have Claude read a file (Filesystem), fetch a GitHub repo (Git), etc. Simple sanity check.

**Q: What's the difference between MCPs and Agents?**
A: **MCPs** are integrations to external tools (Slack, GitHub, Notion). **Agents** are smart orchestrators that decide WHEN to use MCPs. Your Context Manager agent decides when to load state; your Task Decomposition agent decides when to break tasks. MCPs are tools; agents are coordinators.

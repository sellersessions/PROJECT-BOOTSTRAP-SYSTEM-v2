# PROJECT-BOOTSTRAP-SYSTEM-v2

A **reusable, scalable framework** for teams to use Claude effectively on projects without losing context or direction.

**What this is:** A plug-and-play bootstrap system that prevents context drift, maintains project coherence across sessions, and scales from simple operations to complex cross-team initiatives.

**What this isn't:** A GitHub-dependent system, a rigid template, or a tool that requires technical expertise.

---

## QUICK START (5 minutes)

**New to bootstrap systems?**

1. Read [SETUP-GUIDE.md](SETUP-GUIDE.md) (understand what bootstrap does and why)
2. Copy `TEMPLATES/PROJECT-TEMPLATE-MASTER/` to your project
3. Customize using [CUSTOMIZATION-GUIDE.md](CUSTOMIZATION-GUIDE.md)
4. Run [TEAM-SETUP-CHECKLIST.md](TEAM-SETUP-CHECKLIST.md) (6-phase onboarding)
5. Start first session

**Already familiar with bootstrap?** Jump to [CUSTOMIZATION-GUIDE.md](CUSTOMIZATION-GUIDE.md).

---

## STRUCTURE

This system has three layers:

### Layer 1: Core Documentation (Foundation)

- **[SETUP-GUIDE.md](SETUP-GUIDE.md)** — What bootstrap does, why it matters, when to use it
- **[CUSTOMIZATION-GUIDE.md](CUSTOMIZATION-GUIDE.md)** — Step-by-step: How to customize bootstrap for YOUR project
- **[TEAM-SETUP-CHECKLIST.md](TEAM-SETUP-CHECKLIST.md)** — 6-phase onboarding (Understand → Prepare → Customize → Dependencies → Lock In → Ready)
- **[DEPENDENCIES-AND-TOOLS.md](DEPENDENCIES-AND-TOOLS.md)** — Interactive questionnaire: What MCPs/agents do you need?
- **[APPROVAL-GATE-FRAMEWORK.md](APPROVAL-GATE-FRAMEWORK.md)** — How to design approval gates for your risk profile
- **[ORCHESTRATOR-PATTERN.md](ORCHESTRATOR-PATTERN.md)** — How orchestrators (Context Manager, Task Decomposition) intelligently select agents
- **[KNOWLEDGE-SOURCE-TIERS.md](KNOWLEDGE-SOURCE-TIERS.md)** — 4-tier information structure: Timeline, Patterns, Evidence, Stakeholders

### Layer 2: Reusable Templates (Copy These to Your Project)

📁 `TEMPLATES/PROJECT-TEMPLATE-MASTER/`

- **BOOTSTRAP-PROTOCOL.md** — Mandatory startup sequence (load state → config → agents → queries → confirm)
- **CLAUDE.md** — Project configuration file (heavily marked with [PROJECT-SPECIFIC] sections)
- **AGENT-MANIFEST.md** — Orchestrator methodology and available agents
- **MEMORY-QUERIES.md** — 3-5 questions Claude asks at start of each session
- **SESSION-STATE.md** — Checkpoint structure (project status, current entities, next actions)
- **CHECKPOINT-GATES.md** — Approval gates (risk-based: 1-6 gates depending on project)

### Layer 3: Examples & Decision Tools (Reference & Guidance)

📁 `TEMPLATES/EXAMPLES/`

- **EXAMPLE-PROJECT-A-DESIGN/** — Visual Branding Initiative (Design project example, 2 gates, 4 knowledge sources)
- **EXAMPLE-PROJECT-B-TECH/** — Customer API Integration (Tech project example, 2 gates, 4 knowledge sources)
- **EXAMPLE-PROJECT-C-OPERATIONS/** — Process Documentation (Operations project example, 1 gate, 1 knowledge source)

📁 `DECISION-TOOLS/`

- **RISK-PROFILE-QUESTIONNAIRE.md** — 12 questions → determines if your project is LOW/MEDIUM/HIGH risk
- **GATE-SELECTOR.md** — Based on risk profile, which approval gates do you need? (1-6 gates, decision tree included)
- **AGENT-SELECTOR.md** — Which MCPs and custom agents are needed for your project?
- **KNOWLEDGE-SOURCE-SELECTOR.md** — Which of the 4 knowledge source tiers does your project need?

---

## WORKFLOW

### For First-Time Users

```
START: New project, need to avoid context loss

│
├─ Read SETUP-GUIDE.md (5 min)
│  └─ Understand what bootstrap does and why it matters
│
├─ Copy TEMPLATES/PROJECT-TEMPLATE-MASTER/ to your project folder
│  └─ You now have all 6 bootstrap files
│
├─ Run TEAM-SETUP-CHECKLIST.md (30 min, do in order)
│  ├─ Phase 1: Understand bootstrap (review the 6 files)
│  ├─ Phase 2: Prepare project info (gather project details)
│  ├─ Phase 3: Customize (fill in [PROJECT-SPECIFIC] sections)
│  ├─ Phase 4: Dependencies (use Agent-Selector + Deps tool)
│  ├─ Phase 5: Lock in (confirm everything is set)
│  └─ Phase 6: Ready (first session can begin)
│
├─ Start first session
│  ├─ Load BOOTSTRAP-PROTOCOL.md
│  ├─ Claude runs startup sequence (5 steps)
│  └─ Session begins
│
└─ Continue sessions
   ├─ Each session: Load BOOTSTRAP-PROTOCOL → confirms state
   ├─ End of session: Update SESSION-STATE.md → save checkpoint
   └─ Next session: Reload, confirm state → continue
```

### For Customizing Bootstrap

```
START: Have template, need to customize

│
├─ Read CUSTOMIZATION-GUIDE.md (10 min)
│  └─ Step-by-step walkthrough of what to customize
│
├─ Use DECISION-TOOLS to determine your setup
│  ├─ RISK-PROFILE-QUESTIONNAIRE.md (5 min) → know your risk level
│  ├─ GATE-SELECTOR.md (5 min) → choose gates (1-6 based on risk)
│  ├─ AGENT-SELECTOR.md (10 min) → choose MCPs/agents
│  └─ KNOWLEDGE-SOURCE-SELECTOR.md (10 min) → choose info tiers
│
├─ Reference EXAMPLE-PROJECT-X to see how others customized
│  └─ Find example matching your project type (Design, Tech, Operations)
│
├─ Fill in CLAUDE.md with your customization decisions
│  └─ Look for [PROJECT-SPECIFIC] markers
│
├─ Create knowledge source files (based on your selections)
│  └─ If Tier 1: PROJECT-TIMELINE.md
│  └─ If Tier 2: DECISION-LOG.md
│  └─ If Tier 3: DELIVERABLES.md
│  └─ If Tier 4: STAKEHOLDER-MAP.md
│
├─ Populate AGENT-MANIFEST.md with your agent selections
│  └─ List available MCPs and agents
│  └─ Define when each agent is used
│
├─ Populate CHECKPOINT-GATES.md with your gates
│  └─ List triggers, what Claude shows, user options
│
└─ Run first session and refine
   └─ Gates working? Knowledge sources helpful? Adjust as needed
```

### For Reading Examples

```
Need to understand how bootstrap works in practice?

→ EXAMPLE-PROJECT-A-DESIGN (Design/creative projects)
  │ Shows: Multiple stakeholders, approval chains, design iterations
  │ Gates: 2 gates (Feedback consolidation, Design direction approval)
  │ Knowledge: All 4 tiers
  └─ Use if: Your project is collaborative, multi-iteration, cross-functional

→ EXAMPLE-PROJECT-B-TECH (Development/technical projects)
  │ Shows: Requirements, code quality, integration testing
  │ Gates: 2 gates (Requirements verification, Code quality gate)
  │ Knowledge: All 4 tiers
  └─ Use if: Your project is technical, requires accuracy, multiple reviewers

→ EXAMPLE-PROJECT-C-OPERATIONS (Straightforward operations/tasks)
  │ Shows: Minimal gates, simple tracking
  │ Gates: 1 gate (Task completion checkpoint)
  │ Knowledge: Tier 1 only
  └─ Use if: Your project is simple, single owner, clear deliverables
```

---

## KEY CONCEPTS

### Bootstrap Protocol

The **mandatory startup sequence** that every Claude session follows (never skip this):

1. Load SESSION-STATE.md (where we are)
2. Load CLAUDE.md (project config)
3. Load AGENT-MANIFEST.md (which agents available)
4. Execute MEMORY-QUERIES (ask Claude 3-5 questions about context)
5. Confirm with user before proceeding

**Why:** Prevents Claude from starting sessions without full context. No "what was I doing?" moments.

### Orchestrator Pattern

Two key orchestrators intelligently select which agents/MCPs to use:

- **Context Manager:** Decides what context to load when
- **Task Decomposition Expert:** Breaks complex tasks into sub-tasks, selects which agents can help

**Why:** Not every session needs every agent. Orchestrators are smart about resource usage.

### Approval Gates

Checkpoints where user explicitly approves before Claude proceeds. Based on risk:

- **LOW RISK:** 1-2 gates (checkpoint only)
- **MEDIUM RISK:** 3-4 gates (decisions + quality checks)
- **HIGH RISK:** 5-6 gates (all governance layers)

**Why:** Catches misalignment before it becomes a problem.

### Knowledge Source Tiers

Four layers of information your project can maintain:

- **Tier 1 (Timeline):** Track project progress, dependencies, milestones
- **Tier 2 (Patterns):** Track decisions made, rationale, lessons learned
- **Tier 3 (Evidence):** Maintain audit trail, approvals, deliverables
- **Tier 4 (Stakeholders):** Track stakeholder positions, concerns, alignment

**Why:** Claude knows what information exists and can reference it intelligently.

---

## DECISION FLOWCHART

```
Question: What do I do next?

├─ "I'm new to bootstrap"
│  └─ Go to SETUP-GUIDE.md

├─ "I have a template, how do I customize?"
│  └─ Go to CUSTOMIZATION-GUIDE.md

├─ "I need to do 6-phase onboarding"
│  └─ Go to TEAM-SETUP-CHECKLIST.md

├─ "How do I know what gates my project needs?"
│  └─ Go to RISK-PROFILE-QUESTIONNAIRE.md → GATE-SELECTOR.md

├─ "Which MCPs or agents should I use?"
│  └─ Go to AGENT-SELECTOR.md

├─ "Which knowledge sources (Tiers) should I track?"
│  └─ Go to KNOWLEDGE-SOURCE-SELECTOR.md

├─ "How do approval gates work?"
│  └─ Go to APPROVAL-GATE-FRAMEWORK.md

├─ "How do orchestrators work?"
│  └─ Go to ORCHESTRATOR-PATTERN.md

├─ "What are knowledge source tiers?"
│  └─ Go to KNOWLEDGE-SOURCE-TIERS.md

├─ "I want to see a real example of a customized bootstrap"
│  └─ Go to TEMPLATES/EXAMPLES/ → pick your project type

├─ "My project doesn't match any example"
│  └─ Pick closest match, see how it was customized

└─ "I'm stuck, need help"
   └─ Review CUSTOMIZATION-GUIDE.md for troubleshooting section
```

---

## FILE MANIFEST

### Core Documentation (Read These First)

- `SETUP-GUIDE.md` (293 lines) — Orientation and philosophy
- `CUSTOMIZATION-GUIDE.md` (465 lines) — Step-by-step customization
- `TEAM-SETUP-CHECKLIST.md` (425 lines) — 6-phase onboarding
- `DEPENDENCIES-AND-TOOLS.md` (320 lines) — MCP questionnaire
- `APPROVAL-GATE-FRAMEWORK.md` (385 lines) — Gate design
- `ORCHESTRATOR-PATTERN.md` (420 lines) — Agent orchestration
- `KNOWLEDGE-SOURCE-TIERS.md` (390 lines) — Information structure

### Templates (Copy to Your Project)

- `TEMPLATES/PROJECT-TEMPLATE-MASTER/BOOTSTRAP-PROTOCOL.md` (85 lines)
- `TEMPLATES/PROJECT-TEMPLATE-MASTER/CLAUDE.md` (180 lines)
- `TEMPLATES/PROJECT-TEMPLATE-MASTER/AGENT-MANIFEST.md` (140 lines)
- `TEMPLATES/PROJECT-TEMPLATE-MASTER/MEMORY-QUERIES.md` (175 lines)
- `TEMPLATES/PROJECT-TEMPLATE-MASTER/SESSION-STATE.md` (155 lines)
- `TEMPLATES/PROJECT-TEMPLATE-MASTER/CHECKPOINT-GATES.md` (190 lines)

### Examples (Learn From These)

- `TEMPLATES/EXAMPLES/EXAMPLE-PROJECT-A-DESIGN/README.md` (Design example)
- `TEMPLATES/EXAMPLES/EXAMPLE-PROJECT-B-TECH/README.md` (Tech example)
- `TEMPLATES/EXAMPLES/EXAMPLE-PROJECT-C-OPERATIONS/README.md` (Operations example)

### Decision Tools (Use These to Customize)

- `DECISION-TOOLS/RISK-PROFILE-QUESTIONNAIRE.md` (12 questions, determines risk)
- `DECISION-TOOLS/GATE-SELECTOR.md` (Choose gates based on risk)
- `DECISION-TOOLS/AGENT-SELECTOR.md` (Choose MCPs/agents)
- `DECISION-TOOLS/KNOWLEDGE-SOURCE-SELECTOR.md` (Choose info tiers)

**Total:** ~4,500 lines of documentation covering every aspect of bootstrap customization

---

## WHO SHOULD USE THIS?

### ✅ GOOD FIT FOR:

- Teams working on multi-session projects with Claude
- Projects where context loss is a problem
- Complex initiatives with multiple stakeholders
- Teams that want consistent framework across projects
- Projects that need audit trails or governance

### ❌ NOT IDEAL FOR:

- Single-session, simple questions ("What's the weather?")
- Real-time collaborative editing (bootstrap is checkpoints, not real-time)
- Projects that explicitly don't want structure

### 🟡 CONSIDER:

- Start light (Tier 1 only, 1-2 gates) and upgrade as project grows
- Not all projects need comprehensive bootstrap from day 1
- Lightweight bootstrap is still valuable even for simple projects

---

## SHARING & COLLABORATION

### To Share Bootstrap with Team Members

1. Copy this entire `PROJECT-BOOTSTRAP-SYSTEM-v2/` folder
2. Create a **gist** (GitHub or similar) with this folder
3. Share gist URL with team: "Clone this locally, customize using CUSTOMIZATION-GUIDE.md"
4. Team members copy TEMPLATES folder to their project, follow checklist

**Note:** Gist sharing is external. For internal-only teams, use internal folder sharing or Git repository.

### To Customize for Your Organization

1. Copy TEMPLATES folder as new organizational template
2. Add organization-specific MCPs to AGENT-SELECTOR.md
3. Add organization-specific approval processes to GATE-SELECTOR.md
4. Create organization-specific examples (marketing project, ops project, etc.)
5. Share customized version with team

---

## TROUBLESHOOTING

### "I don't know where to start"

→ Read SETUP-GUIDE.md (5 min). Then CUSTOMIZATION-GUIDE.md (10 min). You'll know where to go.

### "My project doesn't match any example"

→ Pick the closest example. All examples follow the same patterns. Mix and match.

### "Too many gates, project is slow"

→ Remove gates from CHECKPOINT-GATES.md. Gates are guides, not rules. You control them.

### "Claude is forgetting context"

→ Check MEMORY-QUERIES.md. Are questions being asked? Check SESSION-STATE.md. Is it being updated? If no → update it manually.

### "My team is confused about bootstrap"

→ Have everyone read SETUP-GUIDE.md (5 min). Then run TEAM-SETUP-CHECKLIST.md together (30 min).

---

## FAQ

**Q: Is this only for technical projects?**
A: No. Examples include Design, Tech, Operations. Framework works for any project needing multi-session coherence.

**Q: Do I have to use all 6 bootstrap files?**
A: Yes. All 6 work together. Remove one and the system breaks. They're not optional.

**Q: Can I modify bootstrap files?**
A: Yes, absolutely. Customization is expected. Look for [PROJECT-SPECIFIC] markers.

**Q: How long does setup take?**
A: First time: 30-60 min (one-time). Subsequent projects: 15-20 min using familiar patterns.

**Q: Does this work with other AI tools (not just Claude)?**
A: Bootstrap was designed for Claude, but patterns could adapt to other LLMs.

**Q: What if I don't understand something?**
A: Each concept has a dedicated guide (APPROVAL-GATE-FRAMEWORK, ORCHESTRATOR-PATTERN, etc.). Read that guide.

---

## VERSION & UPDATES

**Version:** 2.0 (Project-agnostic, team-shareable)
**Last Updated:** [Date]
**Tested With:** Claude 3.5 Sonnet
**License:** Free to use, modify, share

---

## NEXT STEPS

**Choose your path:**

1. **"I'm completely new"** → Start: [SETUP-GUIDE.md](SETUP-GUIDE.md)
2. **"I'm familiar with v1"** → Start: [CUSTOMIZATION-GUIDE.md](CUSTOMIZATION-GUIDE.md)
3. **"Just get me started"** → Start: Copy `TEMPLATES/PROJECT-TEMPLATE-MASTER/` → Run [TEAM-SETUP-CHECKLIST.md](TEAM-SETUP-CHECKLIST.md)
4. **"Show me examples"** → Go to: `TEMPLATES/EXAMPLES/`
5. **"Help me decide what I need"** → Go to: `DECISION-TOOLS/`

---

## SUPPORT

**Questions about bootstrap concepts?** → Read the relevant guide (Framework, Orchestrators, Tiers, Gates)

**Question about customization?** → Read CUSTOMIZATION-GUIDE.md

**Need an example?** → Browse TEMPLATES/EXAMPLES/

**Stuck on setup?** → Run through TEAM-SETUP-CHECKLIST.md step by step

**Want to modify bootstrap?** → Refer to CLAUDE.md [PROJECT-SPECIFIC] markers; they show what can be customized

---

**Ready to get started? → [SETUP-GUIDE.md](SETUP-GUIDE.md)**

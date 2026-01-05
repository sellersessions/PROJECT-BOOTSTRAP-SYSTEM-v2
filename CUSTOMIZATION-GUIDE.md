# CUSTOMIZATION GUIDE - Making Bootstrap Work for YOUR Project

**Version:** 2.0
**Purpose:** Translate the generic template into your specific project
**Status:** Step-by-step walkthrough
**Time Required:** 10-15 minutes

---

## Overview: What Gets Customized?

Bootstrap has **core files (same for all projects)** and **customizable sections (unique to you)**.

### Core Files (Don't Change)

- ✅ BOOTSTRAP-PROTOCOL.md — Same startup sequence for all projects
- ✅ SESSION-STATE.md — Same structure, different content

### Customizable Sections (Must Update)

- 🔧 CLAUDE.md — Project description, goals, Claude's role, frameworks
- 🔧 AGENT-MANIFEST.md — Your orchestrators + agents
- 🔧 MEMORY-QUERIES.md — What you want to remember (timeline? patterns? people?)
- 🔧 CHECKPOINT-GATES.md — Your approval points (2-6 depending on risk)

---

## Step 1: Understand Your Project Type

Bootstrap works for any project. The customization changes based on what you're building.

### Example: Design Project

**Stakes:** Medium (approval delays, rework if wrong direction)
**Gates:** 2-3 (stakeholder sign-off, brand consistency, final approval)
**Frameworks:** Design feedback cycles, approval workflows
**Knowledge Sources:** Timeline (tasks), approvals (people's sign-offs), deliverables (artifacts)

### Example: Tech Project

**Stakes:** Medium-High (code quality, integration issues)
**Gates:** 2-4 (code review, testing approval, deployment readiness, documentation)
**Frameworks:** Code quality, technical debt tracking, dependency management
**Knowledge Sources:** Timeline (sprints), code quality (patterns), artifacts (PRs/deployments)

### Example: Operations Project

**Stakes:** Low-Medium (process efficiency, documentation)
**Gates:** 1-2 (process completion, final documentation review)
**Frameworks:** Task completion, process standardization
**Knowledge Sources:** Timeline (tasks), people (stakeholders), artifacts (procedures)

---

## Step 2: Complete the CLAUDE.md Customization

### Section 1: Project Summary (REQUIRED)

**Template:**

```markdown
## PROJECT SUMMARY

**Project Name:** [YOUR PROJECT NAME]
**Type:** [Design / Tech / Operations / Other]
**Scope:** [ONE SENTENCE: What's the end goal?]
**Status:** [Phase X of Y]
**Deadline:** [If applicable]
```

**Example — Design Project:**

```markdown
## PROJECT SUMMARY

**Project Name:** Brand Visual Identity Refresh
**Type:** Design
**Scope:** Update brand guidelines, color palette, and all visual assets
**Status:** Phase 1: Discovery & Audit
**Deadline:** March 31, 2026
```

**Example — Tech Project:**

```markdown
## PROJECT SUMMARY

**Project Name:** Customer API Integration
**Type:** Tech
**Scope:** Integrate external customer database API with internal systems
**Status:** Phase 2: Implementation
**Deadline:** February 15, 2026
```

### Section 2: What This Project Is About (REQUIRED)

Explain in 2-3 sentences:

- What problem are you solving?
- Why does accuracy matter?
- What are the stakes if Claude forgets context?

**Example — Design:**
"We're refreshing the brand visual identity across all platforms. Brand consistency is critical — misaligned colors/fonts confuse customers. If Claude forgets approval decisions, we'll create assets that don't match approved guidelines."

**Example — Tech:**
"We're integrating a customer database API. Integration accuracy is critical — bugs cause data loss. If Claude forgets requirements, we'll build incompatible code that breaks in production."

### Section 3: Claude's Role (REQUIRED)

Define what Claude DOES and DOES NOT do for your project.

**Template:**

```markdown
## CLAUDE'S ROLE

### NOT [List 2-3 things Claude won't do]

- [Thing 1]
- [Thing 2]

### YES [List 2-3 things Claude will do]

- [Thing 1]
- [Thing 2]
```

**Example — Design:**

```markdown
## CLAUDE'S ROLE

### NOT

- Make design decisions (that's for the stakeholders)
- Choose colors/fonts (brand team decides)
- Replace designer judgment

### YES

- Consolidate feedback from stakeholders
- Track design iterations and versions
- Cross-reference feedback with approved brand guidelines
- Maintain approval history
- Summarize changes for stakeholders
```

**Example — Tech:**

```markdown
## CLAUDE'S ROLE

### NOT

- Make architecture decisions (tech lead decides)
- Override code review findings
- Deploy to production

### YES

- Consolidate requirements from product team
- Cross-reference code with requirements
- Track integration progress
- Flag potential compatibility issues
- Maintain documentation
```

### Section 4: Knowledge Sources (REQUIRED)

**Template:**

```markdown
## KNOWLEDGE SOURCES (Your Reference Files)

**[Name of File 1]** — [What it contains]

- Purpose: [Why you need this]
- Content: [Example: Timeline, stakeholder feedback, etc.]

**[Name of File 2]** — [What it contains]

- Purpose: [Why you need this]
- Content: [Example: Design specs, approvals, etc.]
```

**Example — Design Project:**

```markdown
## KNOWLEDGE SOURCES

**STAKEHOLDER-FEEDBACK.md** — All feedback from brand meetings

- Purpose: Track design direction preferences
- Content: Color preferences, font styles, brand tone feedback

**DESIGN-ITERATIONS.md** — Version history of designs

- Purpose: Maintain version control without Git
- Content: Draft 1, Draft 2, with notes on changes

**APPROVAL-LOG.md** — Sign-offs from decision makers

- Purpose: Confirm what's been approved
- Content: Who approved what, when, any conditions

**BRAND-GUIDELINES.md** — Master brand specs

- Purpose: Reference standard (what's correct?)
- Content: Colors, fonts, spacing, logo usage rules
```

**Example — Tech Project:**

```markdown
## KNOWLEDGE SOURCES

**REQUIREMENTS.md** — What the integration must do

- Purpose: Single source of truth for requirements
- Content: API endpoints, data mappings, performance requirements

**INTEGRATION-LOG.md** — What's been built

- Purpose: Track progress, prevent duplicate work
- Content: Completed integrations, known issues, workarounds

**CODE-QUALITY-NOTES.md** — Testing & deployment readiness

- Purpose: Track quality gates
- Content: Test coverage, security checks, performance benchmarks
```

---

## Step 3: Design Your Approval Gates

See **DECISION-TOOLS/Gate-Selector.md** to determine how many gates you need.

**Quick Reference:**

| Risk Profile | Gates | Examples                                                                      |
| ------------ | ----- | ----------------------------------------------------------------------------- |
| 🟢 LOW       | 1-2   | Task completion, final checkpoint                                             |
| 🟡 MEDIUM    | 2-3   | Stakeholder approval, accuracy check, final sign-off                          |
| 🔴 HIGH      | 4-6   | Factual accuracy, data verification, stakeholder approval, multi-channel sync |

### Template for Each Gate:

```markdown
### GATE [Number]: [Gate Name]

**Trigger:** [When does Claude stop and ask for approval?]
**Example:** "Before submitting design to stakeholder"

**What Claude Shows User:**
[Show: What needs approval, why, what happens next]

**User's Options:**

- ✅ Approve: [Standard approval language]
- 🔧 Correct: [How to provide corrections]
- ❌ Reject: [What happens if rejected]
```

**Example — Design Project Gate:**

```markdown
### GATE 1: Stakeholder Direction Approval

**Trigger:** Before starting design mockups

**What Claude Shows User:**
"Stakeholder feedback summary:

- Prefer modern aesthetic
- Must include company values
- Color palette: blues + greens preferred
- Ready to proceed with these assumptions? Any corrections?"

**User's Options:**

- ✅ Approve: "Yes, these capture the feedback. Proceed."
- 🔧 Correct: "Add 'accessibility requirements.' Then proceed."
- ❌ Reject: "Actually, I need to check with [stakeholder] first."
```

---

## Step 4: Identify Your Orchestrators & Agents

See **DECISION-TOOLS/Agent-Selector.md** for help choosing.

**Quick Assessment:**

**Q: What orchestrators do you need?**

- **Context Manager** — ALWAYS (loads your knowledge sources)
- **Task Decomposition Expert** — ALWAYS (breaks down your work)
- **Optional Specialists:** Pattern Recognition? Error Detective? Document Formatter?

**Example — Design Project:**

```markdown
## ORCHESTRATORS & AGENTS

**Primary Orchestrators (Always Active):**

- Context Manager — Load feedback history + approval log + design iterations
- Task Decomposition Expert — Break down design feedback into actionable revisions

**Optional Agents (Activated as Needed):**

- Document Formatter — Markdown consistency in feedback/iterations
- Timeline Manager — Track design phase completion dates
```

---

## Step 5: Customize MEMORY-QUERIES.md

Define the 3-5 questions Claude should ask about your project history.

**Template:**

```markdown
## QUERY 1: [Topic]

**What to Query:**
[What information do you need to remember?]

**Expected Result:**
[What should be loaded?]

**Files That Contain This:**
[Which of your knowledge source files?]
```

**Example — Design Project:**

```markdown
## QUERY 1: STAKEHOLDER FEEDBACK HISTORY

**What to Query:**

- All feedback from stakeholder meetings (approval decisions)
- Design preferences stated (colors, fonts, tone)
- Rejected directions (what didn't work)

**Expected Result:**

- 5 feedback items from meetings
- Current design direction (modern + company values)
- 2 directions rejected (too corporate, too trendy)

**Files That Contain This:**
STAKEHOLDER-FEEDBACK.md, APPROVAL-LOG.md
```

---

## Step 6: Review Your Knowledge Sources

List the files Claude needs to maintain (in order of importance):

**Example — Design Project:**

1. **STAKEHOLDER-FEEDBACK.md** (most important — guides all decisions)
2. **APPROVAL-LOG.md** (who approved what)
3. **DESIGN-ITERATIONS.md** (version history)
4. **BRAND-GUIDELINES.md** (reference standard)

**Example — Tech Project:**

1. **REQUIREMENTS.md** (must-have — drives all development)
2. **INTEGRATION-LOG.md** (progress tracking)
3. **CODE-QUALITY-NOTES.md** (quality gates)
4. **DEPENDENCY-MAP.md** (what connects to what)

---

## Step 7: Lock In Your Configuration

Once you've customized the 6 bootstrap files:

- [ ] BOOTSTRAP-PROTOCOL.md (leave unchanged)
- [ ] CLAUDE.md (customized with your project details)
- [ ] AGENT-MANIFEST.md (your orchestrators selected)
- [ ] MEMORY-QUERIES.md (your 3-5 queries defined)
- [ ] SESSION-STATE.md (create empty, Claude fills in)
- [ ] CHECKPOINT-GATES.md (your 2-6 gates designed)

**Command to verify:** Ask Claude to read BOOTSTRAP-PROTOCOL.md

Claude will show: "Bootstrap locked in. Ready to prevent drift."

---

## Common Customization Patterns

### Pattern 1: Approval-Heavy Project (Design, Marketing)

- More gates (4-5)
- Frequent stakeholder checkpoints
- Version tracking important
- Example: EXAMPLE-PROJECT-A-DESIGN

### Pattern 2: Quality-Heavy Project (Tech, Engineering)

- Moderate gates (3-4)
- Code review checkpoints
- Quality metrics tracked
- Example: EXAMPLE-PROJECT-B-TECH

### Pattern 3: Efficiency Project (Operations, Admin)

- Fewer gates (1-2)
- Task completion tracking
- Process standardization
- Example: EXAMPLE-PROJECT-C-OPERATIONS

---

## What NOT to Customize

These are locked in for all projects:

- ❌ BOOTSTRAP-PROTOCOL.md (same for all)
- ❌ The 6-file structure (always these 6)
- ❌ The gate workflow (same approval format)
- ❌ The memory query execution (same 5-query pattern)

**Why?** Consistency across all projects. Changing the protocol defeats drift prevention.

---

## Next Steps After Customization

1. **Copy** your customized files into your project folder
2. **Test** by telling Claude: "Read BOOTSTRAP-PROTOCOL.md first"
3. **Watch** as Claude loads your customized state
4. **Adjust** if Claude misses something (then update the files)
5. **Lock in** once you're confident everything's captured

---

**Version:** 2.0
**For:** Anyone customizing the template for their project
**Canonical Location:** `PROJECT-BOOTSTRAP-SYSTEM-v2/CUSTOMIZATION-GUIDE.md`

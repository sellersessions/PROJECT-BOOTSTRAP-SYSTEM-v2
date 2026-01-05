# CLAUDE.md: [PROJECT-SPECIFIC - Your Project Name]

**Version:** 2.0
**Created:** [PROJECT-SPECIFIC - Today's date]
**Purpose:** Project description, scope, and Claude's role
**Audience:** Claude (for session startup), you (for reference)

---

## PROJECT SUMMARY

**Project Name:** [PROJECT-SPECIFIC - Name your project]
**Type:** [PROJECT-SPECIFIC - Design / Tech / Operations / Other]
**Scope:** [PROJECT-SPECIFIC - ONE SENTENCE: What's the end goal?]
**Status:** [PROJECT-SPECIFIC - Phase X of Y, or Planning/In-Progress/Review/Complete]
**Deadline:** [PROJECT-SPECIFIC - If applicable, when is it due?]

---

## WHAT THIS PROJECT IS ABOUT

[PROJECT-SPECIFIC - Write 2-3 sentences explaining:]

- What problem are you solving?
- Why does accuracy matter?
- What are the stakes if Claude forgets context?

**Example:**
"We're consolidating design feedback from stakeholders to determine visual direction. Getting the direction right is critical — starting design in the wrong direction wastes 2+ weeks of work. If Claude forgets stakeholder preferences, we'll build mockups that don't align with feedback."

---

## CLAUDE'S ROLE IN THIS PROJECT

### NOT (What Claude doesn't do)

[PROJECT-SPECIFIC - List 2-3 things Claude won't do for YOUR project]

**Examples:**

- NOT making final design decisions (that's for stakeholders)
- NOT approving code (that's for code reviewers)
- NOT making business strategy calls (that's for leadership)

### YES (What Claude does do)

[PROJECT-SPECIFIC - List 2-3 things Claude WILL do]

**Examples:**

- YES consolidating feedback into structured documents
- YES cross-referencing feedback with brand guidelines
- YES maintaining timeline of decisions
- YES tracking what's been approved

---

## YOUR KNOWLEDGE SOURCES (Files Claude Maintains)

[PROJECT-SPECIFIC - List 3-5 files you'll maintain. Include purpose for each.]

**Template:**

```
**[File Name]** — [What it tracks]
- Purpose: [Why you need this]
- Contains: [Example of what's in it]

**[File Name 2]** — [What it tracks]
- Purpose: [Why you need this]
- Contains: [Example of what's in it]
```

**Example — Design Project:**

```
**STAKEHOLDER-FEEDBACK.md** — All feedback from meetings
- Purpose: Track what stakeholders want
- Contains: Meeting notes, preferences, concerns

**APPROVAL-LOG.md** — Who approved what
- Purpose: Confirm decisions
- Contains: Date, approver, decision, conditions

**DESIGN-VERSIONS.md** — Design iteration history
- Purpose: Know which version is current
- Contains: Version number, status, location
```

---

## FRAMEWORKS & ANALYSIS METHODS

[PROJECT-SPECIFIC - What frameworks or methods does Claude use to analyze?]

**Examples:**

- Design: Categorize feedback by theme (modern vs. traditional)
- Tech: Categorize bugs by severity (critical, major, minor)
- E-commerce: Categorize patterns by performance tier (High ACOS, Low conversion, Seasonal)
- Operations: Categorize issues by bottleneck type

[PROJECT-SPECIFIC - Describe how Claude will categorize/analyze YOUR project]

---

## KEY ENTITIES & RELATIONSHIPS

[PROJECT-SPECIFIC - Who's involved? How do they relate?]

**Template:**

```
**People Involved:** [Name, Role, How involved]
- [Person 1]: [Role] — [How they're involved]
- [Person 2]: [Role] — [How they're involved]

**Key Relationships:**
- [Person A] ↔ [Person B]: [Relationship]
- [Person C] → [Person D]: [Relationship]
```

**Example — Design Project:**

```
**People Involved:**
- Sarah: Stakeholder/Decision-maker — Provides feedback, approves directions
- Mike: Designer — Creates mockups based on feedback
- You: Project lead — Coordinates between Sarah and Mike

**Key Relationships:**
- Sarah ↔ You: Feedback and approval chain
- You ↔ Mike: Direction and deliverables
- Sarah ↔ Mike: (Indirect, through you)
```

---

## YOUR WORKFLOW (How You'll Work)

[PROJECT-SPECIFIC - Describe your actual workflow]

**Examples:**

**Design Workflow:**

1. You collect stakeholder feedback
2. You paste it into Claude: "Here's feedback from Sarah's meeting"
3. Claude consolidates into STAKEHOLDER-FEEDBACK.md
4. Claude cross-references with brand guidelines
5. Claude shows: "2 themes found: modern + sustainability"
6. You review, approve, checkpoint saved
7. Next session: "Continue with design project" → Claude shows where you left off

**Tech Workflow:**

1. You make code changes
2. You paste changes/description into Claude: "I integrated API endpoint 1"
3. Claude consolidates into INTEGRATION-LOG.md
4. Claude cross-references with requirements
5. Claude shows: "Endpoint 1 done. 2 endpoints pending."
6. You review, approve, checkpoint saved
7. Next session: "Continue with API integration" → Claude shows progress

---

## APPROVAL GATES (Where Claude Must Wait)

[PROJECT-SPECIFIC - When does Claude need your approval? 2-6 gates depending on risk]

**See:** CHECKPOINT-GATES.md for full details on each gate

**Quick summary:**

- Gate 1: [Gate Name] — [When it triggers]
- Gate 2: [Gate Name] — [When it triggers]
- (etc.)

---

## CONSTRAINTS & GUARDRAILS

[PROJECT-SPECIFIC - What should Claude NEVER do? What's non-negotiable?]

**Examples:**

- Do NOT modify knowledge source files without explicit approval
- Do NOT share documents with [external party] without permission
- Do NOT change project scope without stakeholder approval
- Do NOT commit to GitHub without being asked

---

## SUCCESS METRICS

[PROJECT-SPECIFIC - How will you know this is working?]

**Examples:**

- Design: "Design direction locked in by Week 2"
- Tech: "All 3 API endpoints integrated by Jan 31"
- Operations: "Process documented and approved by stakeholders"

---

## NEXT STEPS (After This File)

1. **Read:** BOOTSTRAP-PROTOCOL.md — Startup sequence
2. **Read:** SESSION-STATE.md — Current checkpoint
3. **Review:** AGENT-MANIFEST.md — Your orchestrators
4. **Execute:** Memory queries from MEMORY-QUERIES.md
5. **Check:** Approval gates in CHECKPOINT-GATES.md
6. **Ready:** For first project input from you

---

**Created by:** [You or Claude Code]
**For:** [Your Project Name]
**Canonical Location:** `/[your-project]/bootstrap/CLAUDE.md`

**Remember:** This file is your North Star. Everything Claude does references this file.

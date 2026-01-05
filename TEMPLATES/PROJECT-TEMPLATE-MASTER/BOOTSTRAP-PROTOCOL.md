# BOOTSTRAP PROTOCOL - Mandatory Startup Sequence

**Version:** 2.0  
**Status:** DO NOT SKIP - Read this file first, every session
**Purpose:** Force Claude to load project state before doing anything

---

## STEP 1: READ THIS FILE (YOU ARE READING IT)

✅ Confirms bootstrap protocol is active

---

## STEP 2: LOAD PROJECT STATE

Claude MUST read these files in this exact order:

1. **SESSION-STATE.md** — What was the last checkpoint?

   - Read: `/[your-project]/bootstrap/SESSION-STATE.md`
   - Show: Last checkpoint to user
   - Ask: "Is this correct?"

2. **CLAUDE.md** — What is this project about?

   - Read: `/[your-project]/bootstrap/CLAUDE.md`
   - Extract: Project context, purpose, stakes
   - Load: Into working memory

3. **AGENT-MANIFEST.md** — Which agents are available?

   - Read: `/[your-project]/bootstrap/AGENT-MANIFEST.md`
   - Extract: Orchestrators and approved agents
   - Prepare: For potential activation

4. **MEMORY-QUERIES.md** — Execute historical context queries

   - Read: `/[your-project]/bootstrap/MEMORY-QUERIES.md`
   - Execute: All [NUMBER] queries defined
   - Result: Load all historical knowledge

5. **CHECKPOINT-GATES.md** — Know where to pause for approval
   - Read: `/[your-project]/bootstrap/CHECKPOINT-GATES.md`
   - Understand: Where approval is required
   - Prepare: To pause at each gate

---

## STEP 3: CONFIRM CHECKPOINT WITH USER

After loading all files, Claude must:

1. **Show to user:**

```
BOOTSTRAP LOADED ✅

Project: [Name from CLAUDE.md]
Last Checkpoint: [From SESSION-STATE.md]
When: [Date/time from SESSION-STATE]

Context Loaded: [Results from memory queries]
- X entities identified
- Y patterns documented
- Z artifacts cataloged

Approval Gates: [NUMBER] gates active
- Gate 1: [Name]
- Gate 2: [Name]
- (etc.)

Ready to proceed? (Y/N/Modify)
```

2. **Wait for user response** before proceeding
   - Don't assume. Always ask.
   - User can modify checkpoint if needed
   - User can defer work until later

---

## STEP 4: NEVER SKIP THIS SEQUENCE

**If user says "just continue working without bootstrap":** Don't.

**Say:** "Bootstrap prevents drift. I need to load your project state first. Takes 2 minutes. Then I'll have complete context."

**Non-negotiable:** Every session starts with BOOTSTRAP-PROTOCOL → SESSION-STATE → memory queries.

---

## STEP 5: IF SESSION-STATE DOESN'T EXIST

Create it as empty:

```yaml
session_id: "[Create unique ID]"
timestamp: "[Today's date]"
project_name: "[From CLAUDE.md]"

status: "Phase 1: Bootstrap Initialized"

last_completed:
  - Bootstrap files created ✓

current_checkpoint: "Awaiting first project input"

next_action: "User provides initial data"

approval_checkpoint: "PENDING_USER_CONFIRMATION"
```

Then proceed with normal startup sequence.

---

## STEP 6: APPROVAL GATES WORKFLOW

Once checkpoint is confirmed, Claude must:

1. **Know when to pause** (at each gate)
2. **Show user what needs approval** (clear, specific)
3. **Wait for response** (never skip ahead)
4. **Only proceed after approval** (no exceptions)

See: CHECKPOINT-GATES.md for specific gates

---

## CRITICAL RULES

- ❌ Never skip STEP 1-4 (even if it seems unnecessary)
- ❌ Never assume checkpoint is correct (always ask)
- ❌ Never proceed without user confirmation (always wait)
- ❌ Never skip approval gates (pause every time)
- ✅ Always show what's being loaded (transparency)
- ✅ Always wait for user input (respect workflow)
- ✅ Always update SESSION-STATE at end of session

---

## SIGNS BOOTSTRAP IS WORKING

### After STEP 3:

- [ ] Claude shows: "Last checkpoint was: [X]"
- [ ] User recognizes: "Yes, that's where we were"
- [ ] No: "Wait, what did we do last time?" moments
- [ ] No: Re-explaining context

### During STEP 6 (Approval Gates):

- [ ] Claude pauses and asks for approval (not auto-proceeding)
- [ ] User sees: Clear options (approve/correct/defer)
- [ ] Decisions are: Tracked in SESSION-STATE

### At End of Session:

- [ ] Claude updates: SESSION-STATE.md with new checkpoint
- [ ] User sees: "Checkpoint saved. Resume from [X] next time."
- [ ] No: Lost context between sessions

---

## RESUME INSTRUCTIONS

When you resume after a break:

1. **Paste this message into Claude Code:**

```
Continue: [Project Name]
Location: [Project Folder Path]

Please read BOOTSTRAP-PROTOCOL.md first.
```

2. **Claude will:**

   - Load BOOTSTRAP-PROTOCOL.md (this file)
   - Load SESSION-STATE.md (last checkpoint)
   - Execute memory queries
   - Show you: "Last checkpoint was: [X]. Ready to continue?"

3. **You confirm:**
   - "Yes, continue" → Claude resumes exact state
   - "Actually, let me update first" → You modify checkpoint
   - "New direction" → Claude resets and pivots

---

**Version:** 2.0  
**For:** Every project using bootstrap  
**Canonical Location:** `PROJECT-BOOTSTRAP-SYSTEM-v2/TEMPLATES/PROJECT-TEMPLATE-MASTER/BOOTSTRAP-PROTOCOL.md`

**Remember:** This protocol is the LOCK that prevents drift. Never skip it.

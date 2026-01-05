# EXAMPLE PROJECT C: OPERATIONS - Process Documentation

This is a **worked example** showing how to customize bootstrap for a low-risk operations project.

**This is the simplest example. Use if your project is straightforward with minimal approval chains.**

---

## PROJECT SUMMARY

**Project Name:** Q1 Process Documentation Initiative
**Type:** Operations
**Scope:** Document standard processes and create reference guides
**Status:** Phase 1: Discovery
**Deadline:** February 28, 2026

---

## WHY BOOTSTRAP MATTERS FOR THIS PROJECT

Operations work involves task sequences and handoff points. If Claude forgets what's been completed, tasks get duplicated.

Bootstrap prevents this: Files (TASK-LOG.md) track progress clearly.

This is **LOW RISK** so bootstrap is lightweight (1-2 gates, minimal approval chains).

---

## CLAUDE'S ROLE

### NOT

- Making operational decisions (manager decides)
- Authorizing budget or resources
- Replacing manager judgment

### YES

- Tracking task completion
- Consolidating process notes into guides
- Noting bottlenecks and issues
- Maintaining documentation structure

---

## KNOWLEDGE SOURCES

**TASK-LOG.md** — Tasks completed and pending

- Purpose: Know what's done and what's next
- Contains: Task name, completion date, status, notes

(That's it. Low-risk projects don't need complex tracking.)

---

## WORKFLOW EXAMPLE

**Session 1:**

1. You complete 3 process documentation tasks
2. You paste into Claude: "Completed: Sales process doc, Onboarding process doc, Payment processing doc"
3. Claude consolidates into TASK-LOG.md
4. Claude identifies: "3 completed. 2 pending. On track for Feb 28."
5. You approve → Checkpoint saved

**Session 2:**

1. You resume: "Continue with process documentation"
2. Claude loads SESSION-STATE.md
3. Claude shows: "Last: 3 docs completed. 2 pending. Mar 28 deadline. Ready for next tasks?"
4. You: "Yes, work on task 4"
5. No re-explanation needed

---

## APPROVAL GATES

### GATE 1: Task Completion Checkpoint (Only Gate Needed)

**Trigger:** At end of session, before saving checkpoint

**What Claude Shows:**

```
Session Summary:
- Tasks completed today: 2
- Total completed: 5/7
- Pending: 2 tasks
- Deadline: Feb 28 (23 days remaining)

Save checkpoint?
```

**User's Options:**

- ✅ "Yes, save checkpoint"
- 🔧 "Actually, mark task 3 as pending (not complete)"
- 🔄 "Continue working, don't checkpoint yet"

---

## MEMORY QUERIES

**Query 1: Task Progress**

- Which tasks are completed
- Which tasks are pending
- Timeline tracking

(That's all that's needed for low-risk operations.)

---

## SESSION-STATE EXAMPLE

```yaml
Last Checkpoint: "Jan 10 - 3 tasks completed. 2 pending. On track."

Current Status: "Phase 1: 3/7 tasks complete (43%)"

Tasks Completed:
  - ✅ Sales process documentation
  - ✅ Onboarding process documentation
  - ✅ Payment processing documentation

Tasks Pending:
  - ⏳ Customer support documentation
  - ⏳ Refund process documentation

Deadline: Feb 28, 2026 (23 days remaining)

Next Action: "Complete customer support documentation"
```

---

## WHY THIS EXAMPLE MATTERS

This is a **LOW RISK** project:

- Consequence if wrong: Minor delay, easy to fix
- Gates needed: 1 (just checkpoint)
- Task tracking: Simple list
- Bootstrap prevents: Lost progress, duplicate work, deadline miss

**Use this light bootstrap for simple/straightforward operations projects.**

---

## When to Use Light vs. Heavy Bootstrap

**Light Bootstrap (This Example):**

- Simple task lists
- Clear deliverables
- Few approvals needed
- Single owner/decision maker

**Heavy Bootstrap (Design/Tech Examples):**

- Complex stakeholder coordination
- Multiple approval chains
- Accuracy is critical
- High consequence if wrong

**This project started light. If it became complex later, upgrade to heavier bootstrap (add more gates, more knowledge sources).**

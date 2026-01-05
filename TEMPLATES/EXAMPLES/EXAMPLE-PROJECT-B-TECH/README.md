# EXAMPLE PROJECT B: TECH - API Integration

This is a **worked example** showing how to customize bootstrap for a medium-risk tech project.

**Copy this structure to see how it applies to code/integration work.**

---

## PROJECT SUMMARY

**Project Name:** Customer API Integration
**Type:** Tech
**Scope:** Integrate external customer database API with internal systems
**Status:** Phase 2: Implementation
**Deadline:** February 15, 2026

---

## WHY BOOTSTRAP MATTERS FOR THIS PROJECT

API integration is complex. Missing requirements cause breaks in production.

If Claude forgets requirements or which endpoints are done, incorrect code gets written.

Bootstrap prevents this: Files (REQUIREMENTS.md, INTEGRATION-LOG.md) are the source of truth.

---

## CLAUDE'S ROLE

### NOT

- Making architecture decisions (tech lead decides)
- Overriding code review findings
- Deploying to production

### YES

- Consolidating API requirements from product team
- Cross-referencing code with requirements
- Tracking integration progress (what's done? what's pending?)
- Flagging potential compatibility issues
- Maintaining documentation

---

## KNOWLEDGE SOURCES

**REQUIREMENTS.md** — What the integration must do

- Purpose: Single source of truth for requirements
- Contains: API endpoints, data mappings, performance requirements

**INTEGRATION-LOG.md** — What's been built

- Purpose: Track progress, prevent duplicate work
- Contains: Completed integrations, status, known issues

**CODE-QUALITY-NOTES.md** — Testing & deployment readiness

- Purpose: Track quality gates before production
- Contains: Test coverage, security checks, performance benchmarks

**DEPENDENCY-MAP.md** — What connects to what (reference)

- Purpose: Understand impact of changes
- Contains: Service dependencies, integration points, data flows

---

## WORKFLOW EXAMPLE

**Session 1:**

1. You complete Endpoint 1 integration
2. You paste into Claude: "I integrated customer database API Endpoint 1. Uses POST /customers/sync."
3. Claude consolidates into INTEGRATION-LOG.md
4. Claude cross-references with REQUIREMENTS.md
5. Claude identifies: "Endpoint 1: ✅ Done. 2 endpoints pending."
6. You approve → Checkpoint saved

**Session 2:**

1. You resume: "Continue with API integration"
2. Claude loads SESSION-STATE.md
3. Claude shows: "Last: Endpoint 1 complete. Endpoints 2-3 pending. Code quality checks needed on 2-3."
4. You: "Work on Endpoint 2"
5. No context loss, no re-explanation

---

## APPROVAL GATES

### GATE 1: Requirements Verification

**Trigger:** Before confirming endpoint is complete

**What Claude Shows:**

```
Endpoint 1 Integration Check:
- Spec requirement: POST /customers/sync
- Code implementation: ✅ Matches spec
- Data mapping: ✅ Verified
- Error handling: ✅ Implemented
- Testing: ⏳ Pending

Requirements met?
```

**User's Options:**

- ✅ "All checks passed"
- 🔧 "Error handling needs [update]"
- ❌ "Hold, code review first"

### GATE 2: Code Quality Before Merge

**Trigger:** Before marking ready for production

**What Claude Shows:**

```
Code Quality Gate:
- Test coverage: 92% ✅
- Security scan: 0 issues ✅
- Performance: <100ms ✅
- Documentation: Complete ✅

Ready for production merge?
```

**User's Options:**

- ✅ "All checks passed. Ready to merge."
- 🔧 "Actually, documentation needs [X]"
- ❌ "Hold for code review"

---

## MEMORY QUERIES

**Query 1: Integration Progress**

- Which endpoints are complete/in-progress/pending
- Implementation dates for each
- Timeline tracking

**Query 2: Integration Issues**

- Known bugs or problems
- Workarounds applied
- Compatibility issues

**Query 3: Code Quality Metrics**

- Test coverage percentage
- Performance benchmarks
- Security scan results

**Query 4: Dependency Map**

- What services depend on this integration
- Impact of changes
- Integration points with other systems

---

## SESSION-STATE EXAMPLE

```yaml
Last Checkpoint: "Jan 10 - Endpoint 1 integration complete. Code quality passed. Ready for Endpoint 2."

Current Status: "Phase 2: 1/3 endpoints complete"

Knowledge Sources:
- REQUIREMENTS.md: 3 endpoints defined, 5 data mappings
- INTEGRATION-LOG.md: Endpoint 1 complete, quality checks passed
- CODE-QUALITY-NOTES.md: Test coverage 92%, 0 security issues
- DEPENDENCY-MAP.md: Service dependencies mapped

Next Action: "Implement Endpoint 2 integration"

Approval Gates Active: 2 gates
- Gate 1: Requirements verification
- Gate 2: Code quality gate (before merge)
```

---

## WHY THIS EXAMPLE MATTERS

This is a **MEDIUM RISK** project:

- Consequence if wrong: Production break, data loss potential
- Gates needed: 2-3
- Requirements accuracy: Critical
- Bootstrap prevents: Forgetting requirements, wrong implementation, skipping quality checks

**Copy this structure for your tech/integration projects.**

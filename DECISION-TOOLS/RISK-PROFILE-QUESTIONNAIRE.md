# Risk-Profile Questionnaire

**Purpose:** Determine if your project is LOW, MEDIUM, or HIGH risk. This determines gate count and knowledge source complexity.

**Time:** ~5 minutes to answer these questions
**Outcome:** Risk profile → Gate-Selector tool guides next steps

---

## HOW TO USE THIS

Answer each question honestly. Tally your points. Your total score determines risk profile.

**Scoring:**

- 0-5 points: **LOW RISK**
- 6-10 points: **MEDIUM RISK**
- 11+ points: **HIGH RISK**

---

## RISK ASSESSMENT QUESTIONS

### Section 1: Approval Chain Complexity

**Q1: How many people need to approve decisions in this project?**

- [ ] 1 person (manager/owner only) → 0 points
- [ ] 2-3 people (manager + 1-2 stakeholders) → 1 point
- [ ] 4+ people (multiple departments/stakeholders) → 2 points

**Q2: How many layers of approval exist?**

- [ ] No layers (approver decides immediately) → 0 points
- [ ] 1 layer (approver checks one thing) → 1 point
- [ ] 2+ layers (approver needs input from others first) → 2 points

**Q3: How often do approvers disagree or need to negotiate?**

- [ ] Rarely or never (consensus is clear) → 0 points
- [ ] Sometimes (occasional discussion needed) → 1 point
- [ ] Often (different stakeholders pull different directions) → 2 points

**Section 1 Subtotal: **\_** points**

---

### Section 2: Consequence of Errors

**Q4: If this project has an error, what's the impact?**

- [ ] Low (easy to fix, no ripple effects) → 0 points
- [ ] Medium (some rework needed, affects a team) → 1 point
- [ ] High (financial loss, reputation risk, data accuracy implications) → 2 points

**Q5: How quickly can errors be detected?**

- [ ] Immediately (user sees issue right away) → 0 points
- [ ] Hours/days (discovered during testing) → 1 point
- [ ] Weeks/months (discovered after deployment) → 2 points

**Q6: How reversible are project decisions?**

- [ ] Very reversible (change direction anytime) → 0 points
- [ ] Somewhat reversible (can fix with rework) → 1 point
- [ ] Not reversible (locked in once decided) → 2 points

**Section 2 Subtotal: **\_** points**

---

### Section 3: Project Complexity

**Q7: How many different workstreams or sub-projects exist?**

- [ ] 1 workstream (single focus) → 0 points
- [ ] 2-3 workstreams (loosely related) → 1 point
- [ ] 4+ workstreams (complex interdependencies) → 2 points

**Q8: How many external dependencies or handoffs are there?**

- [ ] Few/none (mostly self-contained) → 0 points
- [ ] Several (depends on 2-3 external teams/inputs) → 1 point
- [ ] Many (depends on 4+ external sources) → 2 points

**Q9: How ambiguous are the project requirements?**

- [ ] Clear (written requirements, everyone agrees) → 0 points
- [ ] Somewhat ambiguous (general direction, some interpretation) → 1 point
- [ ] Very ambiguous (evolving requirements, lots of unknowns) → 2 points

**Section 3 Subtotal: **\_** points**

---

### Section 4: Timeline & Pressure

**Q10: What's the project timeline?**

- [ ] > 6 months (plenty of time for iterations) → 0 points
- [ ] 2-6 months (moderate timeline) → 1 point
- [ ] <2 months (tight, limited room for rework) → 2 points

**Q11: How much pressure/visibility does this project have?**

- [ ] Low (internal team project, low visibility) → 0 points
- [ ] Medium (affects department, some visibility) → 1 point
- [ ] High (executive attention, high visibility, career implications) → 2 points

**Q12: How much room for failure is there?**

- [ ] Lots (can fail and try again) → 0 points
- [ ] Some (1-2 chances to get it right) → 1 point
- [ ] None (must succeed first try) → 2 points

**Section 4 Subtotal: **\_** points**

---

## TOTAL RISK SCORE

**Add all sections:**

- Section 1: **\_**
- Section 2: **\_**
- Section 3: **\_**
- Section 4: **\_**
- **TOTAL: **\_** points**

---

## YOUR RISK PROFILE

**If total is 0-5:**

### ✅ LOW RISK PROJECT

Use **lightweight bootstrap:**

- 1-2 approval gates (checkpoint gates only)
- 1-2 knowledge sources
- Simple SESSION-STATE.md
- Less frequent context reloading
- Examples: Task lists, simple operations, internal documentation

**Go to:** Gate-Selector.md (LOW RISK path)

---

**If total is 6-10:**

### 🟡 MEDIUM RISK PROJECT

Use **standard bootstrap:**

- 3-4 approval gates (checkpoint + key decision gates)
- 2-3 knowledge sources
- Detailed SESSION-STATE.md
- Regular context reloading (every session)
- Examples: Cross-team initiatives, design projects, process changes

**Go to:** Gate-Selector.md (MEDIUM RISK path)

---

**If total is 11+:**

### 🔴 HIGH RISK PROJECT

Use **comprehensive bootstrap:**

- 5-6 approval gates (all framework gates)
- 3-4 knowledge sources
- Very detailed SESSION-STATE.md with timeline
- Frequent context reloading + explicit approvals
- Examples: Multi-channel operations, financial decisions, API integrations, inventory management

**Go to:** Gate-Selector.md (HIGH RISK path)

---

## NEXT STEPS

1. **Calculate your total risk score above**
2. **Note your risk profile (LOW/MEDIUM/HIGH)**
3. **Open Gate-Selector.md**
4. **Follow the path for your risk profile**
5. **Select your gates and knowledge sources**
6. **Update CHECKPOINT-GATES.md in your project**

---

## FAQ: "I Got Medium, but It Feels Higher"

**You can always choose a heavier bootstrap.** Risk assessments are guides, not rules.

- Question 1 might have said "1 person" but that person's decision impacts 500 people → Upgrade to MEDIUM/HIGH
- Tight deadline makes mistakes costly → Upgrade risk level
- High visibility means need extra safety checks → Upgrade risk level

**If in doubt, upgrade.** Extra gates don't hurt; missing gates do.

---

## REASSESS OVER TIME

Projects evolve. A LOW RISK project might become MEDIUM if:

- New stakeholders join
- Timeline tightens
- Scope expands
- Consequence of error increases

**Reassess quarterly or when project scope changes.**

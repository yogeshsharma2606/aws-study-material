[← Main index](../README.md) | [Final checklist](04-final-checklist.md)

# Senior / Principal Behavioral & Leadership Interview Bank

Technical depth is necessary but not sufficient at senior/principal level. Interviewers look for scope, judgment under ambiguity, influence without authority, operational ownership, and evidence that your decisions improved the organization—not only that you wrote good code.

## Build a Reusable Story Bank

Prepare 6–8 real stories. Each should answer more than one prompt, but do not force every answer into the same incident.

| Story | Evidence to prepare |
|---|---|
| Major production incident | Impact, decisions under pressure, communication, recovery metric, prevention |
| Architecture disagreement | Competing constraints, how you changed/accepted a decision, outcome |
| Migration or modernization | Why now, sequencing, compatibility, risk reduction, measurable result |
| Cost/reliability trade-off | Baseline, options, business constraint, result and later correction |
| Cross-team initiative | Stakeholders, resistance, mechanism for alignment, adoption |
| Failure or wrong decision | Your specific mistake, early signals missed, repair, changed mechanism |
| Mentoring/raising the bar | Person/team capability before and after; sustainable mechanism |
| Ambiguous strategy | How you framed the problem, gathered evidence, and made a reversible decision |

## Answer Structure: STAR + Principal Layer

1. **Situation** — 2–3 sentences; enough scale and business context to understand why it mattered.
2. **Task** — your accountability and decision, not the team's generic goal.
3. **Actions** — the alternatives, data, disagreement, decisions, communication, and execution you personally drove.
4. **Result** — quantified outcome and how it was measured.
5. **Principal layer** — what organizational mechanism changed: standards, ownership, platform capability, runbook, review process, roadmap, or team autonomy.
6. **Reflection** — what you would do differently and which early signal you now watch.

Avoid “we” for every action. Give credit to others, but make your own judgment and contribution auditable.

## Prompt Bank

### Ownership and incidents
- Tell me about the most serious production incident you led.
- Describe a time you chose availability over correctness—or correctness over availability.
- Tell me about an operational risk you discovered before it became an outage.
- Describe a postmortem action you rejected because it did not address the systemic cause.

**AWS follow-ups:** What CloudWatch/OTel signals changed the decision? How did you preserve evidence? What was the rollback threshold? How did you validate the runbook later?

### Technical strategy and trade-offs
- Tell me about a system you deliberately did **not** make multi-region.
- Describe choosing a managed AWS service despite lock-in concerns.
- Tell me about replacing a custom platform with a managed service—or the reverse.
- Describe a decision where the cheapest infrastructure option was not the lowest total cost.

**Strong signal:** connect business SLOs, team capacity, migration risk, data semantics, and cost. Do not answer with a service comparison alone.

### Influence without authority
- Tell me about an architecture decision where senior engineers strongly disagreed.
- Describe driving a standard across teams you did not manage.
- Tell me about pushing back on an executive/customer requirement.
- Describe changing direction after another engineer produced better evidence.

**Strong signal:** identify stakeholders and incentives, create shared decision criteria, run a bounded experiment, document the decision, and leave dissent safe.

### Execution across teams
- Describe a migration that required application, platform, security, and data teams.
- Tell me about sequencing a risky change with no acceptable big-bang cutover.
- Describe reducing a multi-quarter initiative to incremental customer value.
- Tell me about a dependency team that could not meet your timeline.

**AWS follow-ups:** account boundaries, IAM ownership, data migration/rollback, observability parity, quota/capacity validation, and game days.

### Developing others
- Tell me about raising the technical bar without becoming a review bottleneck.
- Describe helping a senior engineer grow into broader ownership.
- Tell me about delegating a critical decision and how you created safety.
- Describe an engineering standard that teams adopted voluntarily.

**Weak answer:** “I explained the solution.”  
**Strong answer:** created decision tools, examples, feedback loops, ownership, and measurable adoption.

### Failure and self-correction
- Tell me about an architecture decision you got wrong.
- Describe when your technical depth caused you to overcomplicate a solution.
- Tell me about missing an important stakeholder or requirement.
- Describe receiving difficult feedback and changing a repeated behavior.

Never disguise a strength as a failure. State the consequence, why your reasoning was incomplete, how you repaired trust/system behavior, and what mechanism changed.

## Story Quality Rubric (0–4 Per Dimension)

| Dimension | 0–1 | 2 | 3–4 |
|---|---|---|---|
| Scope | Personal task only | Team impact | Multi-team/customer/business impact |
| Ownership | Vague “we” | Owns execution | Owns judgment, risk, communication, and follow-through |
| Trade-offs | One obvious answer | Mentions alternatives | Uses explicit constraints/evidence; knows what was sacrificed |
| Influence | Relies on authority | Coordinates stakeholders | Changes minds/mechanisms without suppressing dissent |
| Outcome | Unmeasured | Qualitative result | Quantified result plus durable organizational change |
| Reflection | No learning | Generic lesson | Specific missed signal and changed future behavior |

**Target:** 19+/24. A principal answer normally needs at least 3 in Scope, Influence, and Outcome.

## 45-Minute Mock Loop

1. **5 min** — choose one story and write only the metrics, stakeholders, alternatives, and your decision.
2. **8 min** — answer the initial prompt aloud in 3–5 minutes.
3. **10 min** — partner asks “why,” “what did you personally do,” “who disagreed,” “what failed,” and “how do you know.”
4. **10 min** — answer a technical AWS deep dive connected to the story.
5. **7 min** — score with the rubric and identify one missing piece of evidence.
6. **5 min** — repeat a tighter version without adding invented details.

## Final Integrity Check

- Use real examples and be explicit when a number is approximate.
- Do not claim sole ownership of team outcomes.
- Do not expose confidential customer/company details; generalize names while retaining scale and decisions.
- Prepare one story where you changed your mind and one where the result was mixed.
- End with what changed for customers, engineers, or the business—not merely “we shipped.”

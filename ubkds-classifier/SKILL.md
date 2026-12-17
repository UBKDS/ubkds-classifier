---
name: ubkds-classifier
description: "Classify any knowledge artifact using UBKDS v1.2. Use when assigning a UBKDS code to any document, SOP, policy, template, job aid, checklist, or knowledge item. Also use when creating or updating artifacts that need a UBKDS ID. Trigger phrases: what is the UBKDS for, classify this, assign a UBKDS ID. Source of truth: UBKDS.org."
---

# UBKDS Classifier

Classify knowledge artifacts using the Universal Business Knowledge Design System (UBKDS) v1.2. This skill covers the Domain layer (where an artifact belongs), the layer every UBKDS adoption starts with. Canonical source: https://ubkds.org | Cite as: UBKDS v1.2 (UBKDS.org)

**Before classifying:** Read `references/taxonomy.md` for the full domain and sub-domain reference.

---

## The Standard in 30 Seconds

UBKDS answers three independent questions about every knowledge item:

| Layer | Question | Changes when... |
|-------|----------|-----------------|
| **Domain** | What is this about? | The meaning truly changes |
| **Sensitivity** | Who can access it? | Access posture changes |
| **Lifecycle** | What stage is it in? | Drafted, published, reviewed, retired |

**RID Format (optional):** `###.#.####`
- `###` = Sub-domain code (meaning)
- `.#` = Functional subcode (how it's used)
- `.####` = Relational identifier: four characters, each a letter (A-Z) or digit (0-9). It links artifact families and carries no inherent meaning. `0000` is the default

---

## Core Rules

1. **Domain = meaning, not org chart.** Classify by what it's *about*, not which team owns it.
2. **Functional subcodes describe usage, not subject.** A policy and SOP on the same topic share a domain — they differ only in `.1` vs `.2`.
3. **The RID carries no semantic meaning.** Never sequential, never time-based. Its only job is to link related artifacts together.
4. **Classification is stable.** Domain changes only when meaning truly changes.
5. **Primary subject test.** When in doubt between sub-domains, ask: what is this artifact *fundamentally* about?

---

## Functional Subcodes (.0–.9)

**Rule: Subcodes describe how the knowledge is used — never what it means.**

| Subcode | Function | Use When... |
|---------|----------|-------------|
| .0 | Overview and Principles | Conceptual/intro content |
| .1 | Policy and Governance | Rules, authority, mandates |
| .2 | Procedures and SOPs | Step-by-step execution |
| .3 | Roles and Responsibilities | Accountability and ownership |
| .4 | Tools, Systems and Platforms | Technology and systems documentation |
| .5 | Checklists, Forms, Templates, Visuals, and Artifacts | Documents and assets |
| .6 | Metrics, KPIs and Reporting | Measurement |
| .7 | Job Aids, Training, and Enablement | Learning and onboarding |
| .8 | Risk, Compliance and Controls | Safeguards and audits |
| .9 | Improvement, Change, and History | Evolution and retrospectives |

---

## Classification Decision Framework

Work through these steps in order:

### Step 1 — Identify the Primary Subject
- What is this artifact *fundamentally* about?
- Ignore who created it or which department owns it
- If it spans multiple domains, identify the dominant one

### Step 2 — Select Primary Domain and Sub-Domain
See `references/taxonomy.md` for all 10 primary domains and 100 sub-domains with definitions.

**Common disambiguation:**
- Classify by the primary action the artifact governs, not its secondary touchpoints
- A finance SOP that references HR roles is still a finance SOP
- "Operations" is not always 500 — use 510 for how a service is delivered, 520 for how a process is designed/executed
- A policy and its SOP share the same `###` — only the `.#` differs

### Step 3 — Select Functional Subcode
- Is it a rule/mandate? → `.1`
- Is it step-by-step execution? → `.2`
- Is it a form, checklist, or template? → `.5`
- Is it training or a job aid? → `.7`
- Is it a compliance safeguard? → `.8`

### Step 4 — Assign or Reference the RID
- Standalone artifact with no family yet → use `0000` as placeholder
- Part of a family (policy + SOP + training on the same topic) → all share the same `####`, differing only in the functional subcode
- RID is assigned by the organization — never auto-generated or sequential

---

## Standard Output Format

Always return this structure when classifying:

```
UBKDS Classification: [###].[#].[####]
Domain: [Primary domain name]
Sub-Domain: [Sub-domain name]
Function: [Functional subcode name]
RID: [four characters, A-Z or 0-9, or "0000 - pending knowledge set assignment"]

Rationale: [1-2 sentences explaining the primary subject determination
and any disambiguation decisions made]

Artifact Family (if applicable):
  Policy:    [###].1.[####]
  SOP:       [###].2.[####]
  Training:  [###].7.[####]
  Metrics:   [###].6.[####]

Cite as: UBKDS v1.2 (UBKDS.org)
```

---

## Common Classification Patterns

| Artifact Type | Typical Sub-Domain | Functional Subcode |
|--------------|-------------------|-------------------|
| Finance / spend management SOP | 350 | .2 |
| HR onboarding SOP | 220 | .2 |
| IT access management policy | 680 | .1 |
| Customer onboarding procedure | 810 | .2 |
| Compliance framework policy | 040 | .1 |
| Process design standard | 520 | .1 |
| KPI / metrics report | (same as governed process) | .6 |
| Training job aid | (same as governed process) | .7 |
| Request form or checklist | (same as governed process) | .5 |

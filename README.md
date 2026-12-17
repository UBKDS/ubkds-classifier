# UBKDS Classifier Skill for Claude

> **A Claude skill that implements the Universal Business Knowledge Design System (UBKDS) v1.2 — a universal standard for classifying business knowledge artifacts.**

[![UBKDS v1.2](https://img.shields.io/badge/UBKDS-v1.2%20Active-blue)](https://ubkds.org)
[![Standard](https://img.shields.io/badge/Standard-Universal-green)](https://ubkds.org/standard)
[![License](https://img.shields.io/badge/License-Apache%202.0-lightgrey)](LICENSE)

---

## What Problem Does This Solve?

Knowledge Management has never been properly standardized in the corporate world. Every organization reinvents the wheel — building proprietary taxonomies that don't transfer between teams, tools, or organizations. When people leave, the classification logic leaves with them. When tools change, the structure breaks.

**UBKDS is the fix.** It is an open, universal standard for organizing business knowledge — designed to work across platforms, industries, and organizations the same way the Dewey Decimal System works across libraries.

This skill teaches Claude to apply that standard. When you're building a knowledge base, documenting an SOP, tagging a policy, or managing a document library, this skill gives Claude a consistent, principled way to classify every artifact — every time.

---

## What This Skill Does

When installed, Claude can:

- **Classify any knowledge artifact** (SOP, policy, template, checklist, job aid, training, form, report) with a precise UBKDS code
- **Determine the correct sub-domain** from 100 canonical options across 10 primary domains
- **Assign the correct functional subcode** (`.0`–`.9`) that describes how the artifact is used
- **Generate a complete artifact family map** — showing the related policy, SOP, training, and metrics codes that should exist together
- **Explain classification decisions** with clear rationale so any team member can learn and apply the standard consistently

---

## What This Skill Does NOT Do

This skill implements the UBKDS standard as-is. It is **not customizable** and **not organization-specific**.

- It does not adapt the taxonomy to your internal org chart
- It does not rename or redefine canonical domains
- It does not add proprietary categories
- It applies the universal standard so your implementation is portable, auditable, and compatible with UBKDS v1.2

If you need organization-specific mapping (e.g., connecting your internal service model or business units to UBKDS sub-domains), create a **companion context skill** in your own repository that layers on top of this one. This skill stays clean.

---

## The UBKDS Code Format

```
###.#.####
 │  │  └── Relational Identifier (RID) — links related artifacts; no inherent meaning
 │  └────── Functional Subcode — how the artifact is used (.0–.9)
 └────────── Sub-Domain Code — what the artifact is about (000–990)
```

**Example:**

```
350.2.0042
 │  │  └── RID 0042 — this artifact belongs to the "Procurement" knowledge set
 │  └────── .2 — this is a Procedure / SOP
 └────────── 350 — Procurement Controls, Expenses and Spend Management
```

The full domain taxonomy, functional subcodes, and RID specification are maintained at **[ubkds.org](https://ubkds.org)**.

Claude reads the canonical JSON files directly from UBKDS.org at classification time:
- `https://ubkds.org/api/domains.json` — all 100 sub-domains
- `https://ubkds.org/api/functions.json` — functional subcodes
- `https://ubkds.org/api/rid.json` — RID specification

---

## Installation

### Option 1 — Upload to Claude.ai (Recommended)

1. Download [`ubkds-classifier.skill`](releases/ubkds-classifier.skill) from the [Releases](../../releases) page
2. In Claude.ai, go to **Settings → Capabilities → Skills**
3. Click **Upload skill** and select the `.skill` file
4. The skill will appear in your skills list — toggle it on

### Option 2 — Manual Install (Claude Code)

```bash
# Clone this repository
git clone https://github.com/YOURORG/ubkds-classifier.git

# Copy the skill to your personal Claude Code skills directory
cp -r ubkds-classifier/ubkds-classifier ~/.claude/skills/
```

Claude Code will automatically discover and load the skill when relevant.

### Option 3 — Project-Level Install (Claude Code)

```bash
# From your project root
mkdir -p .claude/skills
cp -r path/to/ubkds-classifier/ubkds-classifier .claude/skills/
```

## Usage

Once installed, simply ask Claude to classify any knowledge artifact:

```
"What's the UBKDS classification for our employee onboarding SOP?"
"Classify this policy document."
"Assign a UBKDS ID to this training job aid."
"What codes should the full artifact family have for our expense policy?"
```

Claude will respond with the standard output format:

```
UBKDS Classification: 220.2.0000
Domain: People, Talent and Culture Systems
Sub-Domain: Onboarding, Offboarding and Transitions
Function: Procedures and SOPs
RID: 0000 — pending knowledge set assignment

Rationale: This artifact governs the step-by-step process for bringing new
staff into the organization, placing it squarely in the HR onboarding
sub-domain (220) with a procedural functional subcode (.2).

Artifact Family:
  Policy:    220.1.0000
  SOP:       220.2.0000
  Training:  220.7.0000
  Metrics:   220.6.0000

Cite as: UBKDS v1.2 (UBKDS.org)
```

## Repository Structure

```
ubkds-classifier/
├── README.md                          # This file
├── LICENSE                            # Apache 2.0
├── CONTRIBUTING.md                    # How to report issues (not how to customize)
├── ubkds-classifier/                  # The skill folder
│   ├── SKILL.md                       # Main skill instructions for Claude
│   └── references/
│       └── taxonomy.md                # Full UBKDS v1.2 canonical taxonomy
└── releases/
    └── ubkds-classifier.skill         # Packaged .skill file for Claude.ai upload
```

## The Standard

This skill implements the Domain layer of UBKDS v1.2, published and maintained by the UBKDS Stewardship Body.

| Resource | URL |
|----------|-----|
| Canonical Standard | ubkds.org/standard |
| Domain Structure | ubkds.org/structure |
| Canonical Registry | ubkds.org/registry |
| Governance | ubkds.org/stewardship/governance |
| Usage & Trademark | ubkds.org/stewardship/usage |

Cite as: UBKDS v1.2 (UBKDS.org)

## Versioning

This skill tracks the UBKDS standard version. When the standard is updated, this skill will be updated to match.

| Skill Version | UBKDS Version | Status |
|--------------|--------------|--------|
| 1.1.0 | v1.2 | Active |
| 1.0.0 | v1.0 | Superseded |

## Contributing

This skill implements a published standard. The taxonomy, domain definitions, functional subcodes, and RID rules are not open for community modification — they are governed by the UBKDS Stewardship Body at ubkds.org.

**What you can contribute:**

* Bug reports (Claude classifying incorrectly based on the standard)
* Clarity improvements to examples or rationale language
* Issues where the skill's output conflicts with the canonical UBKDS definitions

**What is out of scope:**

* Adding new domains or sub-domains
* Changing functional subcode definitions
* Organization-specific customizations (build a companion skill for that)

See [CONTRIBUTING.md](CONTRIBUTING.md) for details.

## License

This skill is released under the [Apache 2.0 License](LICENSE).

UBKDS is a trademark of the UBKDS Stewardship Body. This skill is compatible with UBKDS v1.2 (UBKDS.org) and is not an official publication of the Stewardship Body.

> Compatible with UBKDS v1.2 (UBKDS.org)

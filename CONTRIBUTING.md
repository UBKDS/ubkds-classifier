# Contributing to UBKDS Classifier Skill

Thank you for your interest in this project. Before contributing, please read this carefully.

---

## This Skill Implements a Standard — It Is Not the Standard

The UBKDS taxonomy, domain definitions, functional subcodes, and RID rules are governed by the **UBKDS Stewardship Body** at [ubkds.org](https://ubkds.org). This repository contains a Claude skill that *implements* that standard. The two are separate.

**Changes to the standard** → Contact the Stewardship Body at [info@ubkds.org](mailto:info@ubkds.org)

**Changes to this skill's implementation** → Open an issue or pull request here

---

## What You Can Contribute

✅ **Bug reports** — If Claude is classifying something incorrectly relative to what the canonical standard at ubkds.org specifies, please open an issue with:
- The artifact description you provided
- The classification Claude returned
- What the correct classification should be according to ubkds.org
- A link to the relevant canonical page

✅ **Clarity improvements** — If example language, rationale wording, or disambiguation guidance in the skill could be clearer without changing the meaning of the standard, open a PR.

✅ **Installation or packaging issues** — If the `.skill` file fails to load, if the zip structure is wrong, or if there are compatibility issues, please report them.

---

## What Is Out of Scope

❌ **Adding new domains or sub-domains** — The taxonomy is fixed at 100 sub-domains across 10 primary domains per UBKDS v1.0. Additions are a matter for the Stewardship Body.

❌ **Changing functional subcode definitions** — `.0`–`.9` are canonical. They do not change here.

❌ **Organization-specific customizations** — This skill is intentionally universal. If you need org-specific domain mapping (e.g., connecting your internal service model to UBKDS), build a **companion context skill** in your own repository and load it alongside this one.

❌ **Renaming or redefining canonical terms** — The definitions on ubkds.org control. Any conflict between this skill and ubkds.org should be resolved in favor of ubkds.org.

---

## Opening an Issue

Use the issue templates provided. For classification bugs, please include enough context that the classification can be verified against the canonical standard.

---

## Pull Request Guidelines

- Keep PRs focused on a single concern
- Do not modify `references/taxonomy.md` unless the UBKDS standard has been updated (link the updated canonical page in your PR)
- All changes must remain compatible with UBKDS v1.0 (UBKDS.org)

---

> This skill is compatible with UBKDS v1.0 (UBKDS.org)

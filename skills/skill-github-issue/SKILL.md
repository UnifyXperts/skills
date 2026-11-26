---
name: skill-github-issue
description: How to create bug reports and feature requests for frappe/erpnext and frappe/frappe GitHub repositories, including structure, conventions, title format, and rules for both issue types.
---

# Skill: Creating GitHub Issues for frappe/erpnext and frappe/frappe

## When to use this skill
Use this skill when the user asks to create a **bug report** or **feature request** for the `frappe/erpnext` or `frappe/frappe` GitHub repositories. These are public open-source issue trackers — write for maintainers and contributors who read source code, not for end users.

---

## Which repo to use

| Issue concerns | File at |
|---|---|
| ERPNext modules (Manufacturing, Buying, Selling, Stock, Accounts, HR, etc.) | `frappe/erpnext` |
| Frappe Framework core (doctypes, permissions, background jobs, Submission Queue, desk UI, etc.) | `frappe/frappe` |
| Ambiguous — affects both | File at `frappe/erpnext`; maintainers will re-route if needed |

---

## Bug Report

### Structure

```
## Information about bug

<2–4 paragraphs. What is broken, why it matters, what the impact is downstream.
Include any settings or configurations relevant to reproducing the issue.
Name the specific doctype/module/function if known, but don't paste code unless
it adds essential clarity. If a prior fix or related issue exists that makes this
look like a regression, note it here without over-citing.>

## Module

<module name, e.g. "manufacturing (Production Plan)", "stock (Pick List)", "buying (Purchase Order)">

## Version

<!-- output of `bench version` -->
ERPNext: vX.XX.X (HEAD)
Frappe Framework: vX.XX.X (HEAD)

## Steps to reproduce

1.
2.
3.
...

## Observed result

<What actually happens. One or a few bullets. Be specific about which field, which value,
which error message, or which unexpected behavior.>

## Expected result

<What should happen instead. If a setting or checkbox should be the control,
name it. If there's a documented or logical reason it should behave differently, state it.>

## Additional context

<Related issues, related settings, downstream impact, workarounds tried and why they're
unsatisfactory. Keep to what actually helps a maintainer triage and reproduce.>
```

---

### Rules and conventions

**Title**
- Describes the symptom, not the cause
- Names the document/module first, then the symptom
- Good: `Production Plan: Sub-assembly Work Orders fetch warehouses from plan header instead of item defaults`
- Bad: `Bug in production_plan.py make_work_order_for_subassembly_items()`

**Information about bug**
- Plain prose, no headings, no bullet points
- Explain what the broken behavior is, why it's wrong, and what goes wrong downstream as a result
- Include any relevant settings (with their UI name, not field name) that do or don't affect the behavior
- Do **not** paste code unless a specific function or line number is the core of the bug
- Do **not** mention prior PRs or GitHub references unless directly relevant and confirmed

**Steps to reproduce**
- Start from a clean, reproducible state
- Include any prerequisite configuration (e.g. "Set Minimum Order Qty on the item to 50000")
- Include the verification step at the end
- Include attempts at workarounds that also fail (so maintainers know what was tried)

**Observed result**
- Bullets are fine here — specific and factual
- Include exact values where they matter (e.g. "ordered qty 49999.9319611675 vs minimum 50000.0")
- Include error messages verbatim if there is one

**Expected result**
- Can include a proposed solution, but frame it as expected behavior, not a prescription
- If a feature request is embedded (e.g. "a global setting should control this"), keep it brief — a bug report is not the place to design the feature

**Version**
- Always fill in from `bench version` or from Help > About in the UI
- Never leave as placeholder — maintainers will close or deprioritize without it

**Do not include:**
- Template headings/checkboxes from the ERPNext issue template
- Markdown formatting artifacts (bare `---` separators, checkbox `- [ ]` items, etc.)
- Multiple unrelated bugs in one issue — one issue per bug
- References to prior GitHub PRs unless they are directly relevant to a regression

---

## Feature Request

### Structure

```
<Intro paragraph: what problem exists today, from whose perspective, and what the
consequence of that problem is. No heading needed.>

**Proposed solution**

<One or two paragraphs describing what you want built.
Reference existing ERPNext patterns if the same shape of control already exists
(e.g. "Buying Settings already has X toggle paired with a per-document override").
Describe the two-level control pattern (global setting + per-document override)
where appropriate.>

**Alternatives considered**

<Bulleted list of workarounds attempted and why they're insufficient.
Be brief — one or two sentences per alternative.>

**Additional context**

<Downstream impact, related issues, why this belongs in core rather than a custom app.
Mention if the global setting should default to preserve existing behavior on upgrade.>

ERPNext: vX.XX.X
Frappe Framework: vX.XX.X
Deployment: Self-hosted / Frappe Cloud
```

---

### Rules and conventions

**Title**
- Descriptive and specific
- Good: `Add global setting to disallow zero rate on Purchase Order items, with per-PO override`
- Bad: `Zero rate validation on PO`

**Intro (no heading)**
- Start with the pain — who is affected, what they have to do manually, and what breaks when they miss it
- Lead with the downstream consequence (accounting impact, stock valuation, data integrity)
- End the intro by stating what's missing: "What's missing is a way to make X an explicit, deliberate decision rather than the default silent behaviour."

**Proposed solution**
- Reference ERPNext's own existing patterns first — it makes the request more credible and easier to implement
- Common patterns to reference: Buying Settings toggles (Maintain Same Rate, Allow Zero Valuation Rate), Stock Settings toggles (Allow Negative Stock)
- Describe two levels where appropriate: (1) global setting in Buying/Stock/Selling Settings, (2) per-document override checkbox with permlevel restriction

**Alternatives considered**
- Always include — shows the request is well-considered
- Common alternatives to cover: custom server script, Customize Form mandatory field, workflow approval step, price list completeness
- Explain why each is insufficient

**Additional context**
- Note that the global setting should default to `0` (off) so existing installs are unaffected on upgrade
- Cite related issues or related behavior patterns if they exist
- If this would fix a downstream symptom covered in another open issue, mention it

---

## Quick Reference: Bug vs Feature Request

| Situation | Type |
|---|---|
| Something that worked before is now broken | Bug |
| Something that was never built is needed | Feature request |
| A setting exists but is being ignored | Bug |
| A validation is missing that should exist | Can be filed as either; lean bug if there's a downstream data integrity impact |
| A UI control is hidden but still driving behavior | Bug |
| A workaround requires a custom app for something common | Feature request |

---

## Example titles (reference)

**Bugs:**
- `Production Plan: Sub-assembly Work Orders fetch warehouses from plan header instead of item defaults`
- `Production Plan: Sub-assembly item req qty consolidation not working across Finished Goods`
- `Minimum Order Qty validation on PO from MR fails due to UOM Conversion Factor floating-point rounding`
- `Pick List auto-fills Serial/Batch numbers before actual picking, even with auto-assignment disabled in Stock Settings`
- `Documents submitted via "Queue in Background (BETA)" cannot be deleted — linked Submission Queue blocks deletion`

**Feature requests:**
- `Add global setting to disallow zero rate on Purchase Order items, with per-PO override`
- `Production Plan: Support default/item-based warehouse planning instead of a single warehouse field for all items`

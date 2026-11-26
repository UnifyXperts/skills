---
name: skill-helpdesk-ticket
description: How to create support/helpdesk tickets for Frappe and ERPNext issues, including the template structure, functional writing conventions, and a worked example.
---

# Skill: Creating Helpdesk Tickets for Frappe/ERPNext Issues

## When to use this skill
Use this skill when the user asks to create a **support/helpdesk ticket** for a Frappe or ERPNext issue. This is different from a GitHub issue — helpdesk tickets are for internal support portals (e.g. UnifyXperts support, Frappe Cloud support) and are written functionally, for a support team, not for developers reading source code.

---

## Template Structure

```
Subject: <Short, specific one-line description of the problem>

Issue Statement:
<One paragraph. What is broken, in plain language. No technical internals.>

Issue Detailed Description:
<Expand on the issue. Describe the workflow context, what is expected vs. what happens, and any relevant settings or configurations — written in business/functional terms.>

Steps to Replicate the issue:
1.
2.
3.
...

Current behavior:
<What actually happens today.>

Expected behavior:
<What should happen instead, and why.>

Supporting Screenshots/documents/videos/dashboard links:
<List any attachments, or note what screenshots to attach.>
```

---

## Rules and conventions

### Tone and language
- Written **functionally** — describe what the user sees and experiences, not what the code does
- No source file paths, function names, variable names, SQL, or Python/JS code
- No references to hooks, doctypes, whitelisted methods, or internal Frappe architecture
- Think: "what would a business user or support agent need to understand and reproduce this?"

### Subject line
- Short and specific — should name the document/module and the symptom
- Good: `Pick List auto-fills Serial/Batch numbers before actual warehouse picking`
- Bad: `Bug in pick_list.py set_item_locations() before_save hook`

### Issue Statement
- One short paragraph
- States the problem plainly in one sentence, then adds the consequence

### Issue Detailed Description
- Functional context: what workflow is being followed, what setting is involved
- If a setting is mentioned, name it as it appears in the UI (not as a field name)
- If multiple related problems exist, fold them into one description if they share a root cause (e.g. a setting that should stop behavior X but doesn't)
- Do not split into bullet points — prose only

### Steps to Replicate
- Numbered, imperative steps
- Start from a clean/known state (e.g. "Confirm setting X is disabled in Stock Settings")
- Include the verification step (e.g. "Observe that Serial No fields are already populated")
- Include attempts at workarounds that also fail (e.g. "Enable Pick Manually and repeat")

### Current behavior
- One or two sentences describing the broken state
- If multiple things are broken (e.g. a setting has no effect AND a checkbox has no effect), list all of them

### Expected behavior
- State what should happen
- If a setting should be the control point, say so explicitly
- If it's unclear which setting controls the behavior, say that too

### Screenshots
- Always note what to attach — don't leave the field empty
- The most effective combination: a settings page screenshot + a symptom screenshot side by side
- For settings-related bugs: settings screenshot (showing the setting disabled/enabled) + the document screenshot showing the behavior happens anyway

---

## Example (reference)

**Subject:** Pick List auto-fills Serial/Batch numbers before actual warehouse picking, even with auto-assignment disabled in Stock Settings

**Issue Statement:**
When a Pick List is created from a Sales Order, the system automatically pre-fills Serial and Batch numbers for items before any physical picking has taken place. This continues to happen even though we have the relevant auto-assignment setting disabled in Stock Settings.

**Issue Detailed Description:**
Our warehouse process confirms Serial/Batch numbers only at the point of physical container scanning. When a Pick List is generated from a Sales Order, the system assigns Serial/Batch numbers upfront using its own FIFO-based selection logic, before any real picking occurs. This creates a mismatch between what the document shows and what was actually picked. We have "Auto Create Serial and Batch Bundle for Outward" disabled in Stock Settings, which we expected to prevent this auto-fill — but it does not. Enabling "Pick Manually" on the Pick List also does not stop the pre-fill.

**Steps to Replicate the issue:**
1. In Stock Settings, confirm "Auto Create Serial and Batch Bundle for Outward" is disabled.
2. Create a Sales Order for an item tracked by Serial No or Batch No.
3. Create a Pick List from that Sales Order.
4. Check the Pick List item rows before any scanning has been done.
5. Observe that Serial No / Batch No fields are already populated.
6. Enable "Pick Manually" on the Pick List and repeat steps 2–5.

**Current behavior:**
The Pick List auto-fills Serial/Batch numbers as soon as it is created from the Sales Order, regardless of the Stock Settings configuration. "Pick Manually" also has no effect on this behavior.

**Expected behavior:**
With "Auto Create Serial and Batch Bundle for Outward" disabled, the Pick List should not pre-fill Serial/Batch numbers at all. If that is not the correct setting for this, there should be a clear way to disable this behavior.

**Supporting Screenshots/documents/videos/dashboard links:**
- Stock Settings page screenshot showing "Auto Create Serial and Batch Bundle for Outward" = disabled
- Pick List screenshot showing pre-filled Serial/Batch immediately after creation from Sales Order

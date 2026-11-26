---
name: unifyxperts-requirements-doc
description: Write ERPNext implementation Requirements Documents in the UnifyXperts structure, voice and brand. Use when drafting, extending, reviewing or formatting a client Requirements Document or any of its sections.
---

# UnifyXperts Requirements Document

A Requirements Document is the agreed record of what an ERPNext implementation will build and why. It is written after discovery, signed off by the client, and used as the reference during build, UAT and go-live. It is not a sales document: it does not sell, price or negotiate.

Use this skill to draft a full document, add a single section, review an existing draft, or format the final output.

## 1. Before writing: gather sources, don't invent

A Requirements Document is only as good as its sources. Before drafting any section, collect what exists:

- Discovery call recordings, transcripts and same-day notes
- Real client artifacts: quotes, travelers, packing slips, price sheets, catalogs, reports, spreadsheets
- Process flow diagrams or flow prompts already prepared for the project
- Earlier sections of the same document, so terminology stays consistent

Rules:

- **Never invent client facts.** If a section needs information you don't have (product lines, user names, volumes, integrations), ask for it or for a source document. Do not reverse-engineer it from unrelated context and present it as confirmed.
- **Use the client's own words** for their products, departments, statuses and roles. Their terms go in the document; ERPNext terms go alongside where the mapping matters ("Job Traveller (Sales Order Print Format)").
- **Mark anything unconfirmed** as an open question (Section 13), not as a requirement.

## 2. Standard section order

Use this order. Skip a section only if it truly does not apply, and keep numbering continuous.

1. **Document Control** — client name, document version, date, prepared by, reviewed by, sign-off block. Version history table (version, date, author, change summary).
2. **Executive Summary** — 3–4 short paragraphs: who the client is and what they make or sell; the current system and why it is being replaced; what the implementation covers end to end; what this document is for and who agreed to it.
3. **Implementation Goals** — grouped by business domain. Each goal is a **bold one-line outcome** followed by 1–3 sentences of explanation. Goals describe outcomes ("Replace legacy order tracking…"), not features.
4. **Company & Product Overview** — one paragraph on the business, then **Product Lines** in this format:

   ```
   **<Product Family>** including

   1. <Sub-type>
   2. <Sub-type>
   ```

   One block per product family; numbered sub-types; derived from the client's own catalog or price sheet.
5. **Stakeholders & Roles** — table: Name, Title, Role in the business, ERPNext role(s), Key responsibilities in the new process.
6. **Current State** — legacy system(s), what they do today, pain points in the client's words, manual workarounds and spreadsheets being replaced.
7. **Scope of Implementation** — modules in scope, as a short list with one line each.
8. **Out of Scope** — explicit list. Anything excluded or deferred goes here, with where it stays (e.g. "Payroll remains in the existing payroll system").
9. **Process Flows & Functional Requirements** — one subsection per business area, in lifecycle order (e.g. CRM & Quoting → Sales Orders → Production → Shipping & Billing → Purchasing → Accounting). For each:
   - Actor(s)
   - Step-by-step flow (numbered)
   - Requirements as numbered, testable statements (`FR-SAL-01: …`)
   - Standard vs. configured vs. custom (see Section 4 below)
   - Links to the process flow diagram where one exists
10. **Customizations & Integrations** — every custom DocType, field, script, report, print format, notification and integration in one table: ID, Name, Type, Purpose, Trigger/Behavior, Justification.
11. **Reports & Dashboards** — per report: purpose, audience, data sources, filters, columns, grouping/sorting, conditional formatting, totals.
12. **Data Migration** — what migrates (masters, open documents only), what does not (historic transactions), source system, owner, validation method (record-count reconciliation).
13. **Assumptions & Open Questions** — table: #, Item, Owner, Due, Status. Every unconfirmed point from drafting lands here.
14. **Cutover & Go-Live Approach** — phased go-lives, dual-run window, rollback triggers, validation gates.
15. **Sign-off** — client and UnifyXperts signatories, date.

Process flow diagrams, when included, use actor color-coding with a legend and show forks, parallel paths and loopbacks explicitly.

## 3. Writing rules

- **Plain, concrete language.** No buzzwords, no grand claims. If a sentence could appear in any consultancy's brochure, replace it with a specific example from this client.
- **Every requirement is testable.** "The system shall auto-create Work Orders for all Sales Order items when the Sales Order moves to the stockroom status" — not "the system should streamline production."
- **One requirement per statement.** Split compound requirements.
- **Name the trigger and the result** for every automation: when X happens on Y, the system does Z; on failure, it does W.
- **Short paragraphs, consistent terms.** Pick one name for each thing and keep it across the whole document.
- **No pricing, rates, effort estimates or commercial terms.** Those belong in the proposal / SOW, never in the Requirements Document.
- **Spell the company name correctly: UnifyXperts.** UnifyXperts is a **Frappe-certified** ERPNext implementation partner. Never describe it as certified by any other vendor.

## 4. Design discipline: simplest workable design first

Every requirement is classified, and the classification is visible in the document:

| Class | Meaning |
|---|---|
| **Standard** | Out-of-the-box ERPNext, no configuration beyond master data |
| **Configured** | Standard features set up: workflows, pricing rules, notifications, print formats, custom fields |
| **Custom** | New DocTypes, server/client scripts, script reports, integrations |

- Default to Standard, then Configured. A **Custom** item must carry a one-line justification tied to evidence from discovery.
- If an operation looks complex, describe the simple structure underneath ("orders enter the system three ways") rather than documenting every exception verbatim.
- Challenge any custom DocType, script or integration in the draft that lacks a justification.

## 5. Brand & formatting guidelines

**Output format.** Default to an editable, shareable doc. Produce Word (.docx) or PDF only when asked; follow the same structure and styles.

**Colors**

| Use | Color |
|---|---|
| Primary / headings / table header fill | Navy `#0B1120` |
| Accent (links, callouts, ID labels like `FR-SAL-01`) | Blue `#4F8EF7` |
| Body text | Near-black `#1F2937` |
| Muted text (captions, version table) | Slate `#8896B0` |
| Table header text | White `#FFFFFF` |
| Zebra rows / callout background | Pale blue `#EEF4FF` |

**Typography**

- Headings: Poppins (Bold for H1/H2, SemiBold for H3). Fallback: Helvetica / Arial.
- Body: Inter or Helvetica, 10.5–11pt, 1.3 line spacing.
- H1 = numbered section titles ("3. Implementation Goals"); H2 = subsections; H3 = requirement groups.

**Logo**

- Cover page: UnifyXperts horizontal lockup, navy wordmark on white. Public source: `https://www.unifyxperts.com/api/media/file/unifyxperts-logo.png`. White-wordmark version for dark covers: `https://www.unifyxperts.com/api/media/file/unifyxperts-logo-dark-mode.png`.
- Always preserve aspect ratio; never stretch or recolor.
- Client logo, if used, sits to the right of or below the UnifyXperts logo on the cover only, at equal visual weight.
- Open and visually confirm any logo file before use. Filenames are not reliable.

**Page layout**

- Cover page: both logos, document title "Requirements Document — <Client Name> ERPNext Implementation", version, date.
- Header: document title (left), "Confidential — <Client Name>" (right).
- Footer: "UnifyXperts" (left), page X of Y (right).
- Tables: navy header row with white bold text, light zebra rows, no heavy borders.
- Requirement IDs use the pattern `FR-<AREA>-<NN>` (e.g. `FR-CRM-01`, `FR-PRD-04`); custom items `CX-<NN>`; reports `RPT-<NN>`.

## 6. Confidentiality rules

- Never include pricing, quotes, rates, budgets, margins or internal effort estimates.
- Never include another client's name, data or document content. When reusing structure from a past document, rewrite with this client's facts only.
- Do not copy passwords, API keys, server URLs with credentials, or personal contact details beyond names and titles into the document.
- Treat the client's process detail as confidential to that client; mark the document "Confidential" in the header.

## 7. Review checklist (run before calling a draft done)

- [ ] Every section in Section 2 present or deliberately skipped
- [ ] No invented facts; every unconfirmed point listed in Assumptions & Open Questions
- [ ] Every requirement numbered, single, testable, with trigger and result
- [ ] Every requirement classified Standard / Configured / Custom; every Custom has a justification
- [ ] Out of Scope list is explicit
- [ ] Migration covers masters and open documents only, with a validation method
- [ ] No pricing or commercial terms anywhere
- [ ] No other client's name or data
- [ ] "UnifyXperts" spelled correctly; described as Frappe-certified
- [ ] Terminology consistent throughout; client terms used for products, statuses and roles
- [ ] Brand colors, fonts, header/footer and requirement-ID patterns applied

## 8. Short example (illustrative client)

> **3. Implementation Goals**
>
> **Replace legacy order tracking.** Move all open production orders from the legacy system to ERPNext Sales Orders so there is one system of record for customer, line-item, due-date and department data from go-live.
>
> **Give ownership daily visibility into backlog.** Replace manual spreadsheets with script reports showing open orders by customer, by department, and past due, refreshed live.

> **FR-PRD-03** (Custom — CX-04) When a Sales Order's department status changes, the system adds a row to the Department History table with department, start date and end date, and closes the previous row's end date. *Justification: client tracks time-in-department daily today and loopbacks between departments are common.*

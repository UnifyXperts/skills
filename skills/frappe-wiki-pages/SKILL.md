---
name: "frappe-wiki-pages"
description: "Write client-facing ERPNext wiki pages (Markdown) with flowcharts and GL tables from training transcripts or SOPs, for any client Frappe Wiki."
---

# Frappe wiki pages (writing)

Write user-friendly wiki pages for a client's Frappe Wiki: one group per module or cycle, one page per scenario, a flowchart where a process has steps, and GL tables where money moves. Deliver Markdown files, PNG flowcharts and one zip.

Related skills:
- **frappe-wiki-images**: add or replace screenshots on live pages.
- **frappe-wiki-migrate**: move pages between sites.

## Rules

1. **Outline first.** Give the outline, ask the open questions, and wait for approval. Ask again when the scope changes.
2. **The training transcript beats old text.** Fathom transcripts show the real flow. Treat old SOPs, mock wikis and other clients' pages as templates only, and strip their names, accounts and numbers.
3. **The site is the source of truth for names.** Read accounts, field labels, doctypes and settings from the client's DEV site. Do this **read only**, unless the user says otherwise in this conversation.
4. **Accurate over verbatim.** If the trainer said something ERPNext does not do, write it correctly and tell the user.
5. **Leave out unconfirmed processes**, and say so in the reply.
6. **No emojis.**

## Workflow

1. **Gather.** Read all sources in full (transcripts in chunks), plus project memory. On DEV, check: Company defaults, the accounts you will name, doctype schemas, and existing wiki routes.
2. **Outline, then stop.** Cover:
   - structure: a group of pages (the default) or one page
   - pages with their routes
   - sections per page
   - flowcharts: which ones, and which page each goes on
   - only the questions that change what you build
3. **Flowcharts.** Use Graphviz with the helper below. Check every PNG with Read and fix:
   - crossing or back edges
   - row order (in clusters, list the bottom cluster first)
   - uneven card heights (pad titles with `<BR/> `)
   - crammed text (use a table)
4. **Pages.** Use the template below, with the same example amounts across the group.
5. **Check and deliver.**
   - Grep the links against the routes.
   - Check there are no emojis and no other client's data.
   - Check every GL table balances.
   - Send each `.md`, each `.png` and the zip.
   - Say what changed from the source and what is unverified.

## Chart layouts

| Chart | Layout |
|---|---|
| Overview | `LR` row of numbered cards (`weight=100`); optional branches as dashed side cards |
| Scenario with ledger | Same row; each card shows `Dr` / `Cr` and the amount |
| Two variants | Two clusters, standard on top; `rank=same` per column; grey "Not used" cards keep columns aligned |
| Account mapping | `TB` stack of fixed-width cards (Line item, Item, Item Group, Company, System default), "Not set? Check next" on each edge, highlighted current-setup card, and a bottom table (Account type, Account, Taken from) |
| Several actions | `TB`: steps, then a `rank=same` row of actions, joining into the result |

Colors: blue for steps, green for the end state or current setup, yellow for optional, red for returns and corrections, grey for not used. Use a distinct file name prefix per group (for example `ar-`).

## Links

- Pages: root-relative with a leading slash, for example `/<space>/accounting/accounts-receivable/credit-note`.
- Images: `![Title](/files/<name>.png)`. These work only after the PNG is uploaded with that name, so always send the PNG files too.
- The chat preview shows links as claude.ai URLs. The files themselves are fine.

## Page template

```markdown
# <Page Title>

## Overview

<Two or three plain sentences.>

> **Back to:** [<Overview>](/<space>/<module>/<group>/<overview>)

![<Chart>](/files/<chart>.png)

---

## Step 1 — <Action>

`<Module> → <Doctype>`

- Click **Create → ...**
- Check **<Field>**
- Click **Save**, then **Submit**

**Accounting effect** (example: $100)

| Account | Debit | Credit |
|---|---|---|
| <DEV account> | $100 | |
| <DEV account> | | $100 |

> **Why <thing>?** <one sentence>

*Screenshot placeholder: <what to capture>*

---

## Overall Accounting Effect

| Document | Account | Debit | Credit |
|---|---|---|---|
| **Total** | | **$X** | **$X** |

| Account | Net change | Meaning |
|---|---|---|

---

## Next

[<Next page>](/<route>)
```

- **Overview page:** only the chart(s) and a "Pages in this Section" table.
- **Account mapping page:** the resolution order, the client's setup level, and where the other accounts come from (Warehouse, Mode of Payment, integration settings).
- **Feature not set up yet:** a status callout, then how it would work, from the official docs, with sources.
- **Style:** plain words, one action per bullet, the client's own terms. Explain why only where users get confused. State each fact once and link to it elsewhere.

## Flowchart helper

```python
import subprocess
B,G,R,Y,GR="#3b5b8a","#2e7d32","#c0504d","#b8860b","#8a8a8a"
BG={B:"#eef3fa",G:"#e3f4e3",R:"#fdf0ef",Y:"#fff8e1",GR:"#f2f2f2"}
NA='<I>No accounting entry</I>'

def card(nid,title,body,c=B,w=210,h=70,extra=""):
    return f'''  {nid} [{extra}label=<<TABLE BORDER="0" CELLBORDER="0" CELLSPACING="0" CELLPADDING="10" BGCOLOR="{BG[c]}" STYLE="rounded">
    <TR><TD BGCOLOR="{c}" WIDTH="{w}"><FONT COLOR="white" POINT-SIZE="15"><B>{title}</B></FONT></TD></TR>
    <TR><TD HEIGHT="{h}"><FONT POINT-SIZE="12" COLOR="#333333">{body}</FONT></TD></TR></TABLE>>];
'''
def dr(d,c): return f'<B>Dr</B> {d}<BR/><B>Cr</B> {c}'
def dash(a,b,c,extra=""): return f'  {a} -> {b} [style=dashed, color="{c}"{extra}];\n'
def graph(title,sub,body,rankdir="LR",extra=""):
    return f'''digraph G {{
  graph [rankdir={rankdir}, bgcolor="white", pad=0.6, nodesep=0.55, ranksep=0.6, dpi=200, fontname="Helvetica", newrank=true,
         label=<<B>{title}</B><BR/><FONT POINT-SIZE="13" COLOR="#666666">{sub}</FONT><BR/> >, labelloc=t, fontsize=22 {extra}];
  node [shape=plain, fontname="Helvetica"];
  edge [color="#9aa5b1", penwidth=2.2, arrowsize=1, fontname="Helvetica", fontsize=11, fontcolor="#666666"];
{body}}}
'''

charts={}
b =card("a","1  Sales Order",NA,extra="group=m, ")
b+=card("b","2  Sales Invoice",dr("<Receivable>","<Income>"),w=300,extra="group=m, ")
b+=card("c","Paid","Nothing due",G,140,extra="group=m, ")
b+=card("x","Credit Note","Goods returned",R)
b+="  a -> b -> c [weight=100];\n"+dash("b","x",R)+"  {rank=same; b; x}\n"
charts["example"]=graph("Order to Cash","Accounting entry at each step",b)

for k,v in charts.items():
    open(k+".dot","w").write(v)
    subprocess.run(["dot","-Tpng",k+".dot","-o",k+".png"],check=True)
```

For fixed-width stacks, use a two-row table per card with `FIXEDSIZE="TRUE"` on every cell.
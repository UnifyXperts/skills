---
name: "frappe-wiki-git-sync"
description: "Keep the user docs of a Frappe app as Markdown in its GitHub repo and publish them to a Frappe Wiki v3 space with Git Sync: page format, .wiki.json sidebar order, space setup, and keeping docs current with each change."
---

# Frappe wiki Git Sync (docs in the app repo)

Use this skill when the user docs of a Frappe app must live in the app's GitHub repo and show in a Frappe Wiki space. The wiki pulls the pages from GitHub. Nobody edits them in the wiki.

Related skills:
- **frappe-wiki-pages**: write client-facing pages with flowcharts and GL tables.
- **frappe-wiki-images**: add or replace screenshots.
- **frappe-wiki-migrate**: move pages between sites without GitHub.
- **technical-writing**: the language rules for every page.

## 1. Repo layout

Keep the docs in the app repo, next to the code they describe:

```
<app repo>/
  docs/wiki/
    .wiki.json            sidebar order and titles
    <app>-setup.md        one page for each screen or task
    <app>-settings.md
    <app>-<topic>.md
    images/               optional, screenshots used by the pages
```

- Name each file `<app>-<topic>.md`, in lowercase with hyphens. Do not put numbers in file names. `.wiki.json` sets the order.
- One page covers one screen or one task. Split a page that covers two jobs.
- The same repo is enough. Use a separate docs repo only when the wiki token must not read the code, or when people without access to the app repo own the docs.

## 2. Page format

Each page is a procedure with numbered sections. Cross-references use these numbers, for example "see **Shopify Orders**, section 4.6".

```markdown
# <Page Title>

## 1. Purpose
To define how to <job>.

## 2. Scope
Who does it, and when.

## 3. Before You Start
- What must exist first.

## 4. Open the Page
Where to click, and the tabs or buttons of the screen.

## 5. Procedure
### 5.1 <First Task>
1. One action for each step.
2. Click **Save**.

## 6. Troubleshooting
| Message or problem | Cause and fix |
| --- | --- |

## 7. Important Notes
- Rules the user must not miss.
```

Rules:

- Write in Simplified Technical English (load **technical-writing**). Use the field labels of the form, in bold.
- Put a condition before its step. One action for each numbered step.
- Use tables for fields, statuses and messages.
- Mark a missing screenshot with `📷 Screenshot placeholder: <what it shows>`. Fill it later with **frappe-wiki-images**.
- Write from the code, not from the README or memory. Read the doctype JSON (labels, descriptions, defaults, `depends_on`), the form scripts (button names, messages) and the hooks (schedules). Leave out a statement that you cannot find in the code.
- Describe the app only. Do not put customer names, record names or data from one site in the pages.
- Link pages by relative path, for example `[Shopify Orders](shopify-orders.md)`. The sync turns these links into wiki routes.
- Put images in the docs folder and link them by relative path. The sync imports them.

## 3. The sidebar file

Without a config file, the sync sorts the pages by file name. Add `docs/wiki/.wiki.json` to set the order and the titles:

```json
{
  "sidebar": [
    { "Connect a Store": "app-setup.md" },
    { "Settings": "app-settings.md" },
    { "Orders": "app-orders.md" },
    { "Accounting": ["app-payments.md", "app-payouts.md"] }
  ]
}
```

Each entry of `sidebar` is one of:

| Entry | Meaning |
| --- | --- |
| `"intro.md"` | A page. The title comes from the front matter, then the H1, then the file name. |
| `{"Title": "page.md"}` or `{"label": "Title", "page": "page.md"}` | A page with this title. |
| `{"Group": ["a.md", "b.md"]}` or `{"label": "Group", "items": [...]}` | A group of pages. |
| `{"label": "Reference", "autogenerate": {"directory": "reference"}}` | Every page of a folder, ordered by file name. |

Rules:

- Paths are relative to the docs folder, where the config file is.
- **The sync takes only the files that the config lists.** A page that is not listed does not show. Add each new page to the config in the same commit.
- `.wiki.yml` and `.wiki.yaml` work too, with the same keys. Use one config file only.
- Bad JSON stops the sync with an error. Check the file before you push:

```bash
python3 -c "import json,os; d='docs/wiki'; c=json.load(open(f'{d}/.wiki.json'))
def files(e):
    if isinstance(e,str): return [e]
    if 'page' in e: return [e['page']]
    if 'items' in e: return [f for i in e['items'] for f in files(i)]
    v=list(e.values())[0]; return [v] if isinstance(v,str) else [f for i in v for f in files(i)]
listed={f for e in c['sidebar'] for f in files(e)}
pages={f for f in os.listdir(d) if f.endswith('.md')}
print('not listed:', sorted(pages-listed) or 'none'); print('missing:', sorted(listed-pages) or 'none')"
```

## 4. Set up the wiki space

Do this once on the site, in the Wiki app.

1. Create a new Wiki Space. On its **Git Sync** tab, tick **Git Synced?**. You cannot change this after the space is made, so tick it when you create the space.
2. Connect GitHub and pick the repository. This sets the GitHub App installation, which gives the wiki access to a private repo.
3. Set **Repository**, for example `org/app-repo`.
4. Set **Branch**. Use the branch of the released app, for example `version-16`, so the wiki matches what users run. Use `develop` only to preview docs before a release.
5. Set **Docs Subdirectory** to `docs/wiki`. Leave it empty only when the pages are at the repo root.
6. Save, and click **Sync Now**.
7. Check **Last Sync Status**, **Last Sync Error** and **Wiki Config**. Wiki Config shows the sidebar that the sync read.

After this, each push to the branch starts a sync. The space is read-only in the wiki, and its pages show **Edit on GitHub**.

## 5. Keep the docs current

- A change that the user can see updates its page in the same pull request. A feature commit can carry its page change.
- A docs-only change uses the commit type `docs:`. It starts no release.
- A new page needs the `.md` file and a line in `.wiki.json`.
- The pages reach the wiki when they reach the synced branch. With `version-16`, that is after the release pull request from `develop` is merged.
- Keep the README short: what the app does, requirements, install, and links to the pages in `docs/wiki`. The details live in the wiki pages only.

## 6. Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| Pages are in the order of their file names | The docs folder has no `.wiki.json`, or it is not on the synced branch yet. |
| A page does not show | It is not listed in `.wiki.json`, or the path in the config is wrong. |
| Last Sync Status is Error | Read **Last Sync Error**. Bad JSON in the config and a missing repo access are the usual causes. |
| The sync cannot read the repo | The GitHub App is not installed on the repo. Connect it again from the space. |
| The wiki shows old text | The change is not on the synced branch. Merge it, or click **Sync Now**. |
| A link between pages is broken | Link by relative `.md` path inside the docs folder. |
| The space can be edited in the wiki | It was not made as **Git Synced?**. Make a new space with it ticked. |

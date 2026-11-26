---
name: "frappe-wiki-migration"
description: "Migrate Frappe Wiki v3 pages (Wiki Document tree) from one Frappe Cloud site to another without SSH or GitHub, using Server Scripts, System Console and a Change Request."
---

# Frappe Wiki v3 migration (site to site, no SSH, no GitHub)

Use this when wiki pages must move between two Frappe sites (typically staging to prod on Frappe Cloud shared benches) and there is no SSH, no bench console and no GitHub Git Sync.

## Why this method

- Wiki v3 stores pages in `Wiki Document` (nested set, `parent_wiki_document`, Markdown `content`), but the editor's live tree belongs to the space's revision (`Wiki Space.main_revision`, `Wiki Revision`, `Wiki Revision Item`, `Wiki Content Blob`).
- Raw inserts (`db_insert`, Data Import) into `Wiki Document` do NOT show in `/wiki-app` and leave the revision model inconsistent. Do not use them.
- The supported path is the wiki's own Change Request API: create a CR on the target space, add every page with `create_cr_page`, then merge in the UI. The wiki builds revisions, routes and the tree itself.
- Server Scripts cannot transfer binary files, so images are copied by hand.

## Inputs to collect

- Source site URL, target site URL.
- Source space name (ID) and target space name (ID). Get them from `Wiki Space` list or the `/wiki-app/spaces/<id>` URL. The target space must already exist (create it in the UI with the same title).
- API key and secret for a System Manager user on the source site (User > API Access > Generate Keys).
- Confirm both sites run the same wiki app version.

## Step 1: Source site, API Server Script `wiki_export`

Server Script, Script Type = API, API Method = `wiki_export`:

```python
data = {}
data["Wiki Space"] = frappe.db.sql("select name, space_name, route, root_group from `tabWiki Space`", as_dict=True)
data["Wiki Document"] = frappe.db.sql("select * from `tabWiki Document`", as_dict=True)
data["File"] = frappe.db.sql("""
    select distinct f.file_url from tabFile f
    where f.attached_to_doctype like 'Wiki%%'
       or exists (select 1 from `tabWiki Document` d where d.content like concat('%%', f.file_url, '%%'))
""", as_dict=True)
frappe.response["message"] = data
```

Notes: only read-only SQL is allowed in Server Scripts. Use `%` formatting or plain strings, not complex constructs.

## Step 2: Target site, System Console (Python), tick Commit

System Console runs Python only. Never paste JavaScript (`frappe.call(...).then(...)`) there; JS goes in the browser DevTools console.

```python
STG = "https://<source-site>"
H = {"Authorization": "token <API_KEY>:<API_SECRET>"}
STG_SPACE = "<source space id>"
PROD_SPACE = "<target space id>"
M = "wiki.frappe_wiki.doctype.wiki_change_request.wiki_change_request."

data = frappe.make_get_request(STG + "/api/method/wiki_export", headers=H)["message"]

stg_root = [s for s in data["Wiki Space"] if s["name"] == STG_SPACE][0]["root_group"]
docs = data["Wiki Document"]
root = [d for d in docs if d["name"] == stg_root][0]
tree = sorted([d for d in docs if d["lft"] > root["lft"] and d["rgt"] < root["rgt"]],
              key=lambda d: d["lft"])

prod_root = frappe.db.get_value("Wiki Space", PROD_SPACE, "root_group")
keymap = {stg_root: frappe.db.get_value("Wiki Document", prod_root, "doc_key")}

# create_change_request returns the document object: use .name, not ["name"]
cr = frappe.call(M + "create_change_request", wiki_space=PROD_SPACE,
                 title="Import from staging").name

for d in tree:
    # create_cr_page returns the new page's doc_key
    keymap[d["name"]] = frappe.call(M + "create_cr_page",
        name=cr,
        parent_key=keymap[d["parent_wiki_document"]],
        title=d["title"],
        slug=d["slug"],
        is_group=d["is_group"] or 0,
        is_published=d["is_published"] or 0,
        content=d["content"],
        order_index=d["sort_order"],
        is_external_link=d["is_external_link"] or 0,
        external_url=d["external_url"],
        is_tab=d["is_tab"] or 0,
        tab_icon=d["tab_icon"])

print("CR:", cr, "| pages:", len(tree))
print("files_to_copy:", sorted(set(f["file_url"] for f in data["File"] if not frappe.db.exists("File", {"file_url": f["file_url"]}))))
```

Run once with Commit unticked to test; if it errors nothing is saved. Then run with Commit ticked.

Count check: `pages` = source Wiki Documents under that space's root, excluding the root itself. Other spaces' documents and each space's root group are expected to be excluded.

To migrate several spaces, repeat with each STG_SPACE / PROD_SPACE pair (one CR per space).

## Step 3: Merge

Target `/wiki-app` > the space > Drafting Changes > open "Import from staging". Check the tree and a few pages, then merge. If merge is not available, submit for review, approve, then merge.

## Step 4: Images

1. Source site on Frappe Cloud > Backups > download Public Files.
2. Extract the files listed in `files_to_copy`.
3. Target File list > Upload, select all, keep Private and Optimize unchecked so `/files/<name>` URLs match the page content.
4. Open a page with images on the target to confirm.

## Step 5: Cleanup

- Delete the `wiki_export` Server Script on the source site.
- Revoke the source API key.

## Gotchas

- `frappe.call` inside System Console / Server Scripts calls whitelisted methods with kwargs and returns the raw return value (documents come back as objects).
- Raw row copies of wiki tables do not appear in the editor; always go through the Change Request API.
- Wiki Settings and GitHub connection records are site-specific; never migrate them.
- If the source site has private files referenced in pages, copy them the same way with Private checked.
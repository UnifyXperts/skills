---
name: "frappe-wiki-migrate"
description: "Move Frappe Wiki v3 pages from one Frappe Cloud site to another without SSH or GitHub, using Server Scripts, System Console and a Change Request."
---

# Frappe wiki migrate (site to site, no SSH, no GitHub)

Use this skill when wiki pages must move between two Frappe sites (usually staging to prod on Frappe Cloud) and you have no SSH, no bench console and no Git Sync.

Related skills:
- **frappe-wiki-pages**: write the pages and flowcharts.
- **frappe-wiki-images**: add or replace screenshots.

## Why the Change Request API

- The wiki editor's tree comes from the space's revision (`Wiki Space.main_revision`, `Wiki Revision`, `Wiki Revision Item`, `Wiki Content Blob`), not only from `Wiki Document`.
- Raw inserts into `Wiki Document` (`db_insert`, Data Import) do not show in `/wiki-app` and break the revision model. Never use them.
- Use the wiki's own Change Request API: create a CR on the target space, add each page with `create_cr_page`, then merge in the UI.
- Server Scripts cannot transfer binary files, so copy images by hand.

## Inputs

- Source and target site URLs.
- Source and target space IDs, from the `Wiki Space` list or the `/wiki-app/spaces/<id>` URL. The target space must already exist.
- API key and secret for a System Manager user on the source site.
- Confirmation that both sites run the same wiki version.

## Step 1: Source site, API Server Script `wiki_export`

Script Type = API, API Method = `wiki_export`:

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

Server Scripts allow read-only SQL only.

## Step 2: Target site, System Console (Python)

System Console runs Python only. Never paste JavaScript there.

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
tree = sorted([d for d in docs if d["lft"] > root["lft"] and d["rgt"] < root["rgt"]], key=lambda d: d["lft"])

prod_root = frappe.db.get_value("Wiki Space", PROD_SPACE, "root_group")
keymap = {stg_root: frappe.db.get_value("Wiki Document", prod_root, "doc_key")}
cr = frappe.call(M + "create_change_request", wiki_space=PROD_SPACE, title="Import from staging").name

for d in tree:
    keymap[d["name"]] = frappe.call(M + "create_cr_page",
        name=cr, parent_key=keymap[d["parent_wiki_document"]],
        title=d["title"], slug=d["slug"], is_group=d["is_group"] or 0,
        is_published=d["is_published"] or 0, content=d["content"],
        order_index=d["sort_order"], is_external_link=d["is_external_link"] or 0,
        external_url=d["external_url"], is_tab=d["is_tab"] or 0, tab_icon=d["tab_icon"])

print("CR:", cr, "| pages:", len(tree))
print("files_to_copy:", sorted(set(f["file_url"] for f in data["File"] if not frappe.db.exists("File", {"file_url": f["file_url"]}))))
```

- Run it once with Commit unticked as a test, then again with Commit ticked.
- Check the page count: it must equal the source pages under that space's root, not counting the root itself.
- Run it once per space (one CR per space).

## Step 3: Merge

1. On the target, open `/wiki-app`, then the space, then **Drafting Changes**, then **Import from staging**.
2. Check the tree and a few pages.
3. Merge. If merge is not available, submit, approve, then merge.

## Step 4: Images

1. On the source site in Frappe Cloud, go to **Backups** and download **Public Files**.
2. Extract the files listed in `files_to_copy`.
3. Upload them to the target File list with **Private** and **Optimize** unchecked, so the `/files/<name>` URLs match the pages.
4. Open a page with images to confirm they show.

## Step 5: Cleanup

- Delete the `wiki_export` Server Script.
- Revoke the source API key.

## Gotchas

- In System Console, `frappe.call` returns the raw value. Documents come back as objects, so use `.name`.
- Never migrate Wiki Settings or GitHub connection records.
- If pages reference private files, copy them the same way with **Private** checked.
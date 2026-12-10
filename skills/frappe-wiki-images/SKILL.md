---
name: "frappe-wiki-images"
description: "Add or replace screenshots and images on live Frappe Wiki v3 pages for any client site: fill placeholders, refresh outdated images, safely."
---

# Frappe wiki images (screenshots)

Related skills:
- **frappe-wiki-pages**: write the pages and flowcharts.
- **frappe-wiki-migrate**: move pages between sites.

## Start of every job

1. Confirm the client, the target site (Prod, Staging or DEV), its connector, and the wiki space.
2. Confirm the data rules for this session:
   - which site is view-only
   - whether test records may be created on DEV to stage document states or dialogs
3. Wiki v3 stores pages as a `Wiki Document` tree. The content field is Markdown.

## Inventory

- Pages can hold large base64 images. Save list_documents and get_document output to a file and parse it with Python. Do not read it inline.
- Count placeholders (regex `\*Screenshot placeholder:`) and existing images (`![`) across all Wiki Documents. Keep a per-page inventory file. Recount live each time.
- Images hosted on another site (for example staging `/files/`) are often process diagrams. Leave them unless asked.
- New placeholders use the form `*Screenshot placeholder: <what the screen shows>*`.

## Data and privacy

- Production is view-only: do not save or submit business records there. Uploading image Files and editing Wiki Document content are allowed when the user approves.
- Never capture settings pages that show API keys, tokens or passwords.
- Before capture, mask real customer names and addresses in the DOM (for example "Jane Sample"). List any screens that still show real names or amounts.

## Capture

1. Use the built-in browser or the Chrome extension, logged in to the site. If the site is refused before it loads, a site-permission entry is blocking it, not the login. Ask the user to fix the allow or block entry, or restart the desktop app.
2. Set the viewport to 1440x900. Open `/app/<doctype-slug>` with a full page load so the correct workspace sidebar shows. Do not crop.
3. Close error dialogs and any open `.dropdown-menu.show` before capture.
4. Capture with an in-page script (html-to-image style) to webp.

## Upload and swap

1. Upload the image as `/files/wiki-<page>-<what>.webp`.
2. Replace the placeholder or the old image link in the page Markdown.
3. If you staged on DEV and the wiki is on Prod:
   - upload the base64 image as a public file on DEV
   - on Prod System Console, run `frappe.make_get_request(url)` and insert a `File` with `content=b64, decode=1`
4. Delete any unreferenced `wiki-*` files at the end.

## Pace and reporting

- Do one pilot page first and get the user's OK on the style. Do the rest only after they say go.
- Report:
  - how many placeholders you filled and how many are left
  - why each one left over cannot be done
  - which screens show real data
- Save site-specific lessons to project memory.
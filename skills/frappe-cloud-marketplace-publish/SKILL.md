---
name: "frappe-cloud-marketplace-publish"
description: "Open source a Frappe app and list it on the Frappe Cloud Marketplace (v1, the listing in the Frappe Cloud dashboard): clean the code and history, audit the app (code security, setup page, outside APIs, options off by default, install and uninstall, performance), license, logo, docs, community files, CI and releases, GitHub settings, then the listing kit with screenshots, Terms and Privacy pages, the audit, and new releases. Use when the user wants an app public or on the Frappe Cloud Marketplace."
---

# Open source a Frappe app and list it on the Frappe Cloud Marketplace (v1)

The Frappe Cloud Marketplace (v1) is the app listing in the Frappe Cloud dashboard. Frappe Cloud users install a listed app on their sites with one click. Frappe Cloud builds the app from its GitHub repository and branch.

Frappe's app registry for Pilot (v2) is a different listing. It is the `frappe/marketplace` repository. For v2, use the skill `frappe-app-registry-publish`. An app can be in both.

## Order of work

1. Make the app ready to open source. Follow every section of [open-source.md](open-source.md). Do not start the listing before its final checks pass.
2. Make the listing kit (this file, sections 1 to 4).
3. The user submits the listing in the dashboard (section 5).
4. Ship new releases (section 6).

## 1. Demo site

The screenshots need a site that looks real but holds no client data.

1. Use a test site with only Frappe, ERPNext and the app. Never take screenshots on a client site.
2. Make demo records with neutral, real-sounding names: a company such as "Northwind Outfitters", customers, items, addresses, contacts, and the app's own records. Use `example` domains for email addresses.
3. When the app calls an outside API (a carrier, a store), do not put a real API key on the site. In the browser, answer those calls with sample data (see section 2). Say in the listing that the screenshots show sample data.
4. Turn off the app's scheduled jobs or its connection on the demo site, so it does not try to sync.

## 2. Screenshots

Take 5 to 7 screenshots of the main flow, the setup and the main selling point. Use Playwright.

```python
# uvx --with playwright python shots.py <sid> <out dir>
# Get the sid: POST /api/method/login with usr and pwd, and read the sid cookie.
import sys
from playwright.sync_api import sync_playwright
SID, OUT = sys.argv[1], sys.argv[2]
SITE = "test.local"; BASE = f"http://{SITE}:8000"
with sync_playwright() as p:
    b = p.chromium.launch(args=[f"--host-resolver-rules=MAP {SITE} 127.0.0.1"])
    ctx = b.new_context(viewport={"width": 1440, "height": 900}, device_scale_factor=2)  # 2880 x 1800
    ctx.add_cookies([{"name": "sid", "value": SID, "domain": SITE, "path": "/"}])
    pg = ctx.new_page()
    # Sample data for an outside API, called through a whitelisted method:
    pg.route("**/api/method/<app>.<module>.fetch_rates*", lambda r: r.fulfill(json={"message": [...]}))
    pg.goto(BASE + "/desk/<doctype>/<name>", wait_until="networkidle"); pg.wait_for_timeout(1500)
    pg.mouse.move(5, 890)  # no hover effects in the shot
    pg.screenshot(path=f"{OUT}/s1-<name>.png")
    b.close()
```

Tips:

- A field in a form tab is not visible until you click that tab: `pg.locator(".form-tabs .nav-link", has_text="<Tab>").click()`.
- To put a section at the top, run `el.evaluate("e => e.scrollIntoView({block: 'start'})")`, then scroll up 70 px for the sticky header.
- In a dialog, the main button is `.modal.show .btn-modal-primary`. Do not press Escape, because it closes the dialog. Click the dialog title to close an autocomplete list.
- Look at each screenshot before you use it. Check that the right tab, section and values show.
- For the wiki, take the same screens at `device_scale_factor=1`, so the pages stay small.

## 3. Listing text

Write `listing.md` with one block for each field of the listing form:

| Field | What to write |
| --- | --- |
| Title | The app title, the same as `app_title`. |
| Summary | One or two sentences. Lead with the main selling point. |
| Description | Markdown written for the listing, not a copy of the README. Use no relative links or images: they show as broken text. The README's badges and diagrams do not render. |
| Website | The repository URL, or a product page. |
| Support | `https://github.com/<owner>/<repo>/issues`. Not `/issues/new/choose`: it asks visitors to log in, and the listing audit then fails with "Missing Links". |
| Documentation | The wiki URL. |
| Terms of Service | The wiki page `Terms-of-Service`. |
| Privacy Policy | The wiki page `Privacy-Policy`. |
| Logo | `logo.svg`, and a 1024 x 1024 `logo.jpg` for forms that need a raster image. |
| Screenshots | The files from section 2, in the order of the flow. |

Description outline: what the app does, the flow in numbered steps, the main selling point, a short "Also included" list, requirements, a line that every option is off until the user turns it on, the license, and the "not affiliated" line.

Before you hand over the kit, open every link without a login: `curl -s -o /dev/null -w '%{http_code}' -A 'Mozilla/5.0' <url>`. Each must return 200, not a redirect to a login page.

## 4. Terms of Service and Privacy Policy

1. Write both pages from the app's real behavior. Terms: license, no warranty, the user owns their data and their filings, support through GitHub issues. Privacy: the app runs on the user's own site, which outside services it calls and with which data, and that the company receives no data.
2. Show the drafts to the user. They are legal text under the company's name. Publish only when the user says so.
3. Publish them as wiki pages. Add a "Legal" group to `_Sidebar.md`.

## 5. Submit the listing (user)

The user does these steps in the Frappe Cloud dashboard with the publisher account. The names of menu items can change, so follow the dashboard.

1. Install the Frappe Cloud GitHub app on the repository, so Frappe Cloud can read it.
2. In the Marketplace section of the dashboard, add a new app from the repository. Choose the release branch, such as `version-16`. That branch must hold a released version. Merge the release pull request first.
3. Fill each field from `listing.md`. Upload the logo and the screenshots.
4. Run the listing audit. Fix each failure. "Missing Links" means a link needs a login or does not open.
5. Send the listing for review. Frappe's team reviews it before it goes public.

## 6. New releases

1. A release reaches Frappe Cloud through the release branch. Merge the release pull request into `version-16`, and let the release workflow tag the version.
2. In the dashboard, check the app's releases. Approve or publish the new release if the dashboard asks for it.
3. When the listing text, screenshots or links change, update the listing in the dashboard.

## Report to the user

End with: the repository and wiki links, the path of the listing kit, the checks you ran and their results, the steps that the user must do in the dashboard, and anything that shows sample data.

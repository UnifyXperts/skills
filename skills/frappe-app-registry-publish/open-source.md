# Make a Frappe app ready to open source

Do every section in order. Each section ends with a check. Do not go to the listing until every check passes.

Work rules:

- Keep the private repository unchanged. Make the public app in a new repository.
- Work on a feature branch from `develop`. Make one commit for each change. Put tests in their own `test:` commit.
- Commits, pull requests, release notes and docs describe the app only. Never name a client, a site, or data from a site.
- Ask the user before each action that is public or that needs admin rights.

## 1. Repository and name

1. Decide between a new repository with clean history and the existing repository with all its history. Recommend a new repository. Old commits often hold client names, site data or secrets.
2. Choose a repository name that is different from the private one. GitHub ignores letter case, so `easypost_integration` and `EasyPost_Integration` clash.
3. Do not rename a repository that sites install from, and then make a new repository with the old name. GitHub redirects a renamed repository only while no repository has the old name. Benches and Frappe Cloud benches then fetch the wrong code.
4. Decide the Python package name. Bench and Pilot name the app folder after the package, not the repository. Two apps with one package name cannot be on one site.
5. Copy the code without `.git`. Rename the package folders and every import when the package name changes.

Check: the new repository builds, and `git grep` finds no old package name.

## 2. Remove client data and secrets

1. Search the files and every commit message for client names, site names, domains, email addresses, record names and order numbers:
   `git grep -n -i -E '<client>|<domain>|myshopify|@<client domain>'`
   `git log --format=%B | grep -i -E '<client>|<domain>'`
2. Search for secrets: API keys, tokens, webhook secrets, passwords. Use `gitleaks detect` or `git log -p | grep -E 'shpat_|sk_live|api_key\s*=\s*"'`.
3. Rename company names, item codes and addresses in tests and fixtures to neutral values, such as `_Test <App> Company`.
4. Remove patches that only move one site's data. A new site never runs them. Keep patches that every existing install needs.
5. Remove local files: `.claude/`, `CLAUDE.md`, `.ruff_cache`, `node_modules`, `*.egg-info`. Add them to `.gitignore`.

Check: the searches find nothing.

## 3. Remove links to private or optional apps

1. Remove private apps from `required_apps` in `hooks.py` and from `pyproject.toml`.
2. Find every place that reads a field or DocType of another app. Move that code to the app that owns the field, or guard it:
   `if "other_app" in frappe.get_installed_apps():`
3. Check the `insert_after` of every custom field. It must name a field of Frappe, ERPNext or the app itself. When the field does not exist, Frappe puts the new field at the end of the form:

   ```python
   # Run in the app folder. Prints fields placed after a field of another app.
   import glob, json
   std = {}
   for p in glob.glob("../frappe/frappe/*/doctype/*/*.json") + glob.glob("../erpnext/erpnext/*/doctype/*/*.json"):
       j = json.load(open(p))
       if isinstance(j, dict) and j.get("doctype") == "DocType":
           std[j["name"]] = {f["fieldname"] for f in j.get("fields", [])}
   for f in glob.glob("*/*/custom/*.json"):
       d = json.load(open(f)); own = {x["fieldname"] for x in d.get("custom_fields", [])}
       for x in d.get("custom_fields", []):
           a = x.get("insert_after")
           if a and a not in own and a not in std.get(d["doctype"], set()):
               print(f, x["fieldname"], "->", a)
   ```

4. Know this limit: when a custom field has `is_system_generated: 1`, `bench migrate` never updates it on a site that has it. A change to its label, description or place reaches new installs only. Tell the user when a fix has this limit.

Check: the app installs and all its tests pass on a site with only Frappe and ERPNext.

## 4. App readiness audit

Review the app as a stranger will use it. Fix each problem in its own commit, with a test. Use the skills `frappe-code-review` and `frappe-app-dev` for the details.

### 4.1 Code security

1. Every `@frappe.whitelist` function has `methods=[...]` and a type hint on every argument. It checks the user's permission before it reads or changes a document. Search: `git grep -n -A2 "@frappe.whitelist"`.
2. Every `allow_guest=True` endpoint, such as a webhook, checks an HMAC signature of the raw body with `hmac.compare_digest`, and rejects a missing signature. It does nothing else before that check.
3. API keys, tokens and secrets sit in Password fields. Read them with `get_password`. They never reach an Error Log, a log DocType, a message or a response. Search the log code for the field names.
4. No SQL built from strings or f-strings. Use `frappe.qb` or the ORM. Pass `ignore_permissions=False` to `frappe.qb.get_query` in user-facing code.
5. No `frappe.db.commit()` inside a request, except where a test or a background job needs it.
6. A `has_permission` hook returns `True` or `False`, never `None`.
7. Run Semgrep with Frappe's rules on the whole app, and fix every finding on code the app owns.

Check: the Semgrep scan is clean, and a test calls each guest endpoint without a signature and gets an error.

### 4.2 Setup and onboarding

1. Walk the setup page or the settings form as a new user on a new site, step by step. Write down each step that is unclear.
2. Try each failure: a wrong API key, an expired token, no network, a user without the role, a missing required value. Each must show a message that says what is wrong and how to fix it.
3. Check that what the page shows is what it saves. Reload the page after each save.
4. Check that the page shows only options whose app is installed. An option for an optional app hides when that app is missing.

Check: a test saves the setup with each choice, and the settings hold those values.

### 4.3 Outside services

1. Use the newest stable API version of each outside service as the default for new installs. Keep the version a setting when the service changes versions often.
2. Read the service's release notes between the old and the new version. Fix each change that the app uses.
3. Make every outside call have a timeout, and log the failure with the request and the response, without secrets.

Check: tests cover each outside call with a fake response, including an error response.

### 4.4 Options off by default

1. The core flow works with no option turned on.
2. Every feature beyond the core is a setting that starts off. Code for an option returns early when the option is off.
3. The app installs and runs on a site without each optional app. Read optional fields with `meta.has_field` or a check of the installed apps.

Check: the full test suite passes on a site with only Frappe, ERPNext and the app. Tests that need an optional app skip with a reason.

### 4.5 Install, migrate and uninstall

1. Install the app on a new site. The install makes every custom field, role and setting it needs.
2. Run `migrate` twice. The second run changes nothing and shows no error.
3. Every patch in `patches.txt` can run again without harm, and runs after the field or DocType it reads exists.
4. Uninstall the app on a test site. Its custom fields, property setters and DocTypes go away. Add an `before_uninstall` hook when they do not.

Check: install, two migrates and an uninstall finish without an error.

### 4.6 Messages and logs

1. Each error message names the record, the field and the value. Its title says what failed, never "Error" or "Message".
2. A failure in a background job reaches a person: an Error Log with a clear title, and a message or a notification to the user who can fix it.
3. Logs of outside calls have a retention, so they do not grow forever.

### 4.7 Performance

1. No database call inside a loop in a request. Fetch the rows in one query.
2. Every field used in a filter of a frequent query, a list view or a report has an index in the DocType JSON.
3. Long work, such as a sync of many orders, runs in a background job. A request returns in under a second or two.
4. Scheduled jobs process a limited batch per run, and pick up where the last run stopped.

Check: a list view and the main form of each DocType load in under a second with a thousand records.

## 5. Logo and trademarks

1. Never use the logo of another company as the app logo or a module icon, such as the Shopify bag or the EasyPost cube. Their brand rules forbid it.
2. Make an original logo. Colors and a letter in the brand's color family are fine. Copy no shape that makes the trademark.
3. Show two to four options in one comparison image, next to the brand's own icon. Let the user choose.
4. Add the logo as `<app>/public/images/logo.svg`. Set `app_logo_url` and `add_to_apps_screen` in `hooks.py`. Show the tile only to users who can read the app's settings, through a `has_permission` function that returns `True` or `False`.
5. Add one line to the README: "This project is not affiliated with or endorsed by <Company>."

Check: the apps screen shows the tile, and a test checks that a user without access does not see it.

## 6. License and metadata

1. Recommend GPL-3.0, the license of Frappe and ERPNext. Put the full text in `license.txt` (`gh api licenses/gpl-3.0 -q .body`).
2. In `pyproject.toml`, set:
   - `license = "GPL-3.0-only"`. This needs `flit_core >=3.11`.
   - A real `description` of one line. Use the same text in `app_description` in `hooks.py`.
   - `authors` with the company name and a support email.
   - `[tool.bench.frappe-dependencies]` with a lower bound, such as `frappe = ">=16.0.0,<17.0.0"`.
3. Set `app_license` in `hooks.py` to the same license.

Check: `python -m build --sdist` gives a `PKG-INFO` with `License-Expression`.

## 7. Docs

1. Write a README with basic information only: what the app does, the main selling point, requirements, install, setup, options, background jobs, common problems, license. No changelog. Do not copy the layout of a competitor's README.
2. Move the user guide to the GitHub wiki of the repository:
   - GitHub makes the wiki's git repository only after someone saves the first page in the browser. Ask the user to do this.
   - Name pages with hyphens, such as `Shipment.md`. Add `Home.md` and `_Sidebar.md`.
   - Put images in `images/` in the wiki repository and link them as `images/<name>.png`.
3. Add screenshots of the real app on a demo site. See the screenshot steps in the listing skill.
4. Write a Terms of Service page and a Privacy Policy page as wiki pages. They must say that the app runs on the user's own site and that the company receives no data. The user reviews them before they go public.
5. Link to the wiki from the README.

Check: every link in the README opens without a login.

## 8. Community files

Add these files to the repository:

- `CONTRIBUTING.md`: test site setup, how to run tests, pre-commit, commit types, the release flow.
- `SECURITY.md`: report privately through "Report a vulnerability" or the support email. Name the sensitive parts, such as guest webhooks, password fields and whitelisted methods.
- `CODE_OF_CONDUCT.md`: Contributor Covenant 2.1, with the support email.
- `.github/ISSUE_TEMPLATE/`: bug report and feature request forms, `config.yml` with blank issues off.
- `.github/pull_request_template.md`.
- `.github/CODEOWNERS`: `* @<owner1> @<owner2>`. GitHub then requests these owners as reviewers. It reads the file from the pull request's base branch.
- `.github/dependabot.yml` for `pip` and `github-actions`.

Check: GitHub's community profile shows 100 percent (`gh api repos/<repo>/community/profile -q .health_percentage`).

## 9. CI and releases

1. CI runs pre-commit, Semgrep with Frappe's rules (`https://github.com/frappe/semgrep-rules`), and the full test suite on a new site. Tests must make their own data.
2. The release flow:
   - `develop` gets the work. A workflow opens one release pull request from `develop` to `version-16`.
   - On a push to `version-16`, semantic-release reads the commit types, tags the version, writes the GitHub release and the version bump, and merges `version-16` back into `develop`.
   - The release job uses a GitHub App token (`actions/create-github-app-token`, input `client-id`), so its push starts other workflows and can bypass the branch rules.
3. Create the `version-16` branch before the first release pull request.

Check: CI passes on a pull request, and the first release pull request publishes `v1.0.0`.

## 10. GitHub settings (admin)

Give the user these commands. They need an admin login.

```bash
R=<owner>/<repo>
gh repo edit $R --description "<one line>" --add-topic frappe,erpnext,frappe-app,<topic>
gh api -X PUT repos/$R/private-vulnerability-reporting
gh api -X PUT repos/$R/vulnerability-alerts
gh api -X PUT repos/$R/automated-security-fixes
echo '{"security_and_analysis":{"secret_scanning":{"status":"enabled"},"secret_scanning_push_protection":{"status":"enabled"}}}' \
  | gh api -X PATCH repos/$R --input -
gh variable set RELEASE_APP_CLIENT_ID -R $R --body "<client id>"
gh secret set RELEASE_APP_PRIVATE_KEY -R $R < <key>.pem
```

Then add two rulesets:

- `version-16`: no deletion, no force push, a pull request with one code owner approval, and the CI checks. Add the release app as a bypass actor (`"actor_type":"Integration"`, its App ID).
- `develop`: the same, with the release app as a bypass actor, so it can merge the version bump back.

Under Settings, Features, Wiki, turn on "Restrict editing to collaborators only".

Notes:

- A user with write access cannot set variables, secrets or rulesets. Only an admin can.
- A command that uses a shell variable fails with "Problems parsing JSON" when the variable is empty. Write the value into the JSON.

Check: `gh api repos/$R/rulesets` lists both rulesets as active.

## 11. Final checks

1. Install the app on a new site with only Frappe and ERPNext. Run `migrate` and the full test suite.
2. Run the onboarding or setup page as a new user, step by step, as in section 4.2.
3. Search the repository and its wiki for client names again.
4. Open the README, every wiki page, the license and the security policy as a visitor without a login.

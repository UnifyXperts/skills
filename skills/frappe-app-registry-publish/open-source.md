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

## 4. Logo and trademarks

1. Never use the logo of another company as the app logo or a module icon, such as the Shopify bag or the EasyPost cube. Their brand rules forbid it.
2. Make an original logo. Colors and a letter in the brand's color family are fine. Copy no shape that makes the trademark.
3. Show two to four options in one comparison image, next to the brand's own icon. Let the user choose.
4. Add the logo as `<app>/public/images/logo.svg`. Set `app_logo_url` and `add_to_apps_screen` in `hooks.py`. Show the tile only to users who can read the app's settings, through a `has_permission` function that returns `True` or `False`.
5. Add one line to the README: "This project is not affiliated with or endorsed by <Company>."

Check: the apps screen shows the tile, and a test checks that a user without access does not see it.

## 5. License and metadata

1. Recommend GPL-3.0, the license of Frappe and ERPNext. Put the full text in `license.txt` (`gh api licenses/gpl-3.0 -q .body`).
2. In `pyproject.toml`, set:
   - `license = "GPL-3.0-only"`. This needs `flit_core >=3.11`.
   - A real `description` of one line. Use the same text in `app_description` in `hooks.py`.
   - `authors` with the company name and a support email.
   - `[tool.bench.frappe-dependencies]` with a lower bound, such as `frappe = ">=16.0.0,<17.0.0"`.
3. Set `app_license` in `hooks.py` to the same license.

Check: `python -m build --sdist` gives a `PKG-INFO` with `License-Expression`.

## 6. Docs

1. Write a README with basic information only: what the app does, the main selling point, requirements, install, setup, options, background jobs, common problems, license. No changelog. Do not copy the layout of a competitor's README.
2. Move the user guide to the GitHub wiki of the repository:
   - GitHub makes the wiki's git repository only after someone saves the first page in the browser. Ask the user to do this.
   - Name pages with hyphens, such as `Shipment.md`. Add `Home.md` and `_Sidebar.md`.
   - Put images in `images/` in the wiki repository and link them as `images/<name>.png`.
3. Add screenshots of the real app on a demo site. See the screenshot steps in the listing skill.
4. Write a Terms of Service page and a Privacy Policy page as wiki pages. They must say that the app runs on the user's own site and that the company receives no data. The user reviews them before they go public.
5. Link to the wiki from the README.

Check: every link in the README opens without a login.

## 7. Community files

Add these files to the repository:

- `CONTRIBUTING.md`: test site setup, how to run tests, pre-commit, commit types, the release flow.
- `SECURITY.md`: report privately through "Report a vulnerability" or the support email. Name the sensitive parts, such as guest webhooks, password fields and whitelisted methods.
- `CODE_OF_CONDUCT.md`: Contributor Covenant 2.1, with the support email.
- `.github/ISSUE_TEMPLATE/`: bug report and feature request forms, `config.yml` with blank issues off.
- `.github/pull_request_template.md`.
- `.github/CODEOWNERS`: `* @<owner1> @<owner2>`. GitHub then requests these owners as reviewers. It reads the file from the pull request's base branch.
- `.github/dependabot.yml` for `pip` and `github-actions`.

Check: GitHub's community profile shows 100 percent (`gh api repos/<repo>/community/profile -q .health_percentage`).

## 8. CI and releases

1. CI runs pre-commit, Semgrep with Frappe's rules (`https://github.com/frappe/semgrep-rules`), and the full test suite on a new site. Tests must make their own data.
2. The release flow:
   - `develop` gets the work. A workflow opens one release pull request from `develop` to `version-16`.
   - On a push to `version-16`, semantic-release reads the commit types, tags the version, writes the GitHub release and the version bump, and merges `version-16` back into `develop`.
   - The release job uses a GitHub App token (`actions/create-github-app-token`, input `client-id`), so its push starts other workflows and can bypass the branch rules.
3. Create the `version-16` branch before the first release pull request.

Check: CI passes on a pull request, and the first release pull request publishes `v1.0.0`.

## 9. GitHub settings (admin)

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

## 10. Final checks

1. Install the app on a new site with only Frappe and ERPNext. Run `migrate` and the full test suite.
2. Run the onboarding or setup page as a new user, step by step.
3. Search the repository and its wiki for client names again.
4. Open the README, every wiki page, the license and the security policy as a visitor without a login.

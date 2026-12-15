---
name: "frappe-app-registry-publish"
description: "Open source a Frappe app and list it in Frappe's app registry (Marketplace v2, the frappe/marketplace GitHub repo that Pilot reads for get-app): clean and audit the app (code security, setup page, outside APIs, install and uninstall), run the registry's schema and Semgrep checks locally, open the registry pull request from a fork, and add a workflow that lists each new release automatically. Use when the user wants an app in frappe/marketplace, in Pilot's Marketplace, or installable with Pilot's get-app."
---

# Open source a Frappe app and list it in Frappe's app registry (v2)

Frappe's app registry is the GitHub repository `frappe/marketplace`. Pilot reads it for `get-app` and for the Marketplace page of its Admin UI. An app is listed by a pull request. The registry's check tests the app, and a passing pull request that only adds apps or releases merges on its own.

The Frappe Cloud Marketplace (v1) is a different listing, in the Frappe Cloud dashboard. For v1, use the skill `frappe-cloud-marketplace-publish`. An app can be in both.

## Order of work

1. Make the app ready to open source. Follow every section of [open-source.md](open-source.md). The registry needs a public GitHub repository and a released commit on the release branch.
2. Read the registry's rules again, because they change: `README.md`, `docs/publishing/releases.md`, `docs/marketplace-check/how-it-works.md`, `docs/marketplace-check/failures.md` and `docs/auto-merge/rules.md` in `frappe/marketplace`.
3. Make the entries (section 1) and check them locally (section 2).
4. Open the registry pull request from a fork (section 3).
5. Add the publish workflow to the app (section 4).

## 1. The entries

Each app needs two things in the registry.

An object at the end of `apps.json`. The file is not sorted. Keep its two-space indent and final newline. Every field is required:

```json
{
  "name": "<app>",
  "title": "<App Title>",
  "description": "<one line, the same as pyproject description>",
  "repo": "https://github.com/<owner>/<repo>",
  "logo_url": "https://raw.githubusercontent.com/<owner>/<repo>/version-16/<app>/public/images/logo.svg",
  "website": "https://github.com/<owner>/<repo>",
  "documentation": "https://github.com/<owner>/<repo>/wiki",
  "categories": ["Integrations"],
  "category": "Integrations",
  "stars": 0,
  "releases": "apps/<app>.json"
}
```

- `name` is the Python package name. Check that no listed app has it.
- `category` is one of `Applications`, `Compliance`, `Developer Tools`, `Extensions`, `Integrations`, `Utilities`.
- `categories` are tags. Use ones that listed apps use, such as `E-Commerce`, `Accounting`, `Payments`, `Integrations`. Never add `Featured`: a reviewer adds it, and a new app with it waits for review.
- `logo_url` must be a direct, square PNG or SVG. Check: `curl -sI <url>` shows `image/svg+xml` or `image/png`.

A releases file `apps/<app>.json`:

```json
{
  "name": "<app>",
  "releases": [
    {
      "version": "1.0.0",
      "branch": "version-16",
      "commit": "<full 40-character sha on version-16>",
      "frappe_core": ">=16.0.0,<17.0.0",
      "dependencies": { "erpnext": ">=16.0.0,<17.0.0" },
      "channel": "stable"
    }
  ]
}
```

- `version` must equal the version at that commit (`__version__` or `pyproject.toml`).
- `frappe_core` must equal `[tool.bench.frappe-dependencies].frappe` at that commit, with a lower bound.
- `dependencies` lists other registry apps, such as `erpnext`. Use `{}` when there are none.
- `channel` is `stable` for a release branch. Use `nightly` only for a `develop` branch that lives next to release branches.
- Get the commit: `gh api repos/<owner>/<repo>/commits/version-16 -q .sha`.

## 2. Check locally before the pull request

Clone the registry, add the entries, and run its own checks.

```bash
gh repo fork frappe/marketplace --clone=false       # once, see section 3 for the fork's owner
gh repo clone <fork owner>/<fork name> registry && cd registry
git remote add upstream https://github.com/frappe/marketplace.git
git fetch -q upstream main && git switch -c add-<app> upstream/main
# Add the apps.json entry and apps/<app>.json. Then:
git diff --stat apps.json                            # only added lines
cd validation && python3 -I - "$PWD" <<'EOF'
import sys; from pathlib import Path
sys.path.insert(0, sys.argv[1])
from utils.diff import load_registry
from schema_check import SchemaValidator
reg = load_registry(Path(".."))
for n in ["<app>"]:
    print(n, "schema passed" if SchemaValidator(reg[n]).run() else "schema FAILED")
EOF
```

Then scan the release commit with the registry's Semgrep rules. Critical and Major findings block the listing:

```bash
git clone -q --filter=blob:none -b version-16 https://github.com/<owner>/<repo>.git /tmp/scan-app
git -C /tmp/scan-app checkout -q <commit>
uvx semgrep scan --config validation/semgrep-rules --json --quiet /tmp/scan-app \
  | python3 -c "import json,sys; r=json.load(sys.stdin)['results']; print(len(r), 'findings'); [print(x['extra']['severity'], x['check_id'].split('.')[-1], x['path'], x['start']['line']) for x in r]"
```

Fix each finding in the app, release it, and use the new commit. The registry's install test (Pilot `get-app` on a new Frappe 16 bench, asset build within 1 GiB) runs only on the pull request.

## 3. The registry pull request

1. Ask the user whose account owns the fork. Prefer the company account. It needs a public fork of `frappe/marketplace`. A fork can have any name, such as `frappe_marketplace`, when the account has a repository called `marketplace`.
2. Commit with the user's git identity: `feat: add <app>`. Push the branch to the fork.
3. Open the pull request on `frappe/marketplace`. In the body: the app, its release and commit, and the local checks you ran.

   ```bash
   gh pr create -R frappe/marketplace --base main --head <fork owner>:add-<app> \
     --title "feat: add <app>" --body-file pr.md
   ```

4. Watch the check: `gh pr checks <n> -R frappe/marketplace --watch`. The "Marketplace App Check" runs schema, Semgrep and the install test for each app. Read its log for the result of each step:
   `gh run view <id> -R frappe/marketplace --log | grep -E '=== Checking|PASSED|FAIL'`
5. A passing pull request that only adds apps merges on its own. The label `held-for-review` means a person must merge it. The Auto-merge Registry run names the reason.
6. To run the check again after a GitHub or network failure, comment `/rereview`. To test new code, list a new commit. The check validates only the commit in the entry.

## 4. Publish each new release

Pushing to `version-16` publishes nothing. Each release needs a registry pull request.

Do not use the registry's reusable workflow (`frappe/marketplace/.github/workflows/publish-release.yml`) for an app outside Frappe. It checks out `frappe/marketplace` and pushes its branch there, which only Frappe's own apps can do. Use [marketplace.yml](marketplace.yml) from this skill instead. It runs the same `tools/add_release.py`, pushes the branch to the fork, and opens or updates one pull request on `frappe/marketplace`.

1. Copy `marketplace.yml` to `.github/workflows/marketplace.yml` in the app. Set `APP` to the package name.
2. In the release workflow, give the release commit as an output, and call the new workflow only when a version was tagged:

   ```yaml
   jobs:
     release:
       outputs:
         released: ${{ steps.release.outputs.released }}
         commit: ${{ steps.release.outputs.commit }}
       steps:
         # ... in the release step, after semantic-release:
         #   echo "released=..." >> "$GITHUB_OUTPUT"
         #   echo "commit=$(git rev-parse origin/version-16)" >> "$GITHUB_OUTPUT"

     marketplace:
       needs: release
       if: needs.release.outputs.released == 'true'
       uses: ./.github/workflows/marketplace.yml
       with:
         commit: ${{ needs.release.outputs.commit }}
       secrets:
         MARKETPLACE_PR_TOKEN: ${{ secrets.MARKETPLACE_PR_TOKEN }}
   ```

3. Add a line to `CONTRIBUTING.md`, in its own `docs:` commit.
4. Run `uvx --from actionlint-py actionlint` on both workflows.
5. Dry run the steps without a push: run `add_release.py` with `APP`, `BRANCH`, `COMMIT` and `CHANNEL` set, on the listed commit (no change expected) and on a newer commit (a changed entry expected).
6. Open a pull request into `develop`.
7. Give the user the settings. They need an admin login:

   ```bash
   for R in <owner>/<repo>; do
     gh variable set MARKETPLACE_FORK -R $R --body "<fork owner>/<fork name>"
     gh secret set MARKETPLACE_PR_TOKEN -R $R    # paste the token
   done
   ```

   The token is a classic personal access token of the fork's owner with only the `public_repo` scope. A fine-grained token cannot open a pull request on a repository of another owner.
8. Check the variable: `gh variable list -R <owner>/<repo>`. It must name the fork exactly. A wrong name makes the workflow push to the wrong repository.
9. After the merge, run Actions, Marketplace, Run workflow once. It lists the newest commit of `version-16`. When the registry lists that commit already, it reports so and opens nothing. When `version-16` has moved, it lists the same version at the new commit, and the registry merges that on its own.

## Notes

- A release with no new version (only `ci:` or `docs:` commits) does not call the workflow. A manual run lists the same version at the newer commit.
- A CI failure in `apt-get update` with "403 Forbidden" from `packages.microsoft.com` comes from the GitHub runner. Run the failed job again: `gh run rerun <id> --failed`.

## Report to the user

End with: the registry pull request, the result of each check step, whether it merged, the settings the user must add, and the next release that will publish on its own.

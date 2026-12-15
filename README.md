# UnifyXperts Claude Skills

Skills for Claude Code and other agents that read `SKILL.md`.

## Install

All skills, global:

```bash
npx skills add UnifyXperts/skills -g -a claude-code -y
```

One skill:

```bash
npx skills add UnifyXperts/skills --skill <name> -g -a claude-code -y
```

Start a new Claude Code session after you install.

## Skills

| Skill | Use |
|---|---|
| `frappe-app-registry-publish` | Open source a Frappe app and list it in Frappe's app registry (Marketplace v2, frappe/marketplace, read by Pilot), with a workflow that lists each new release |
| `frappe-cloud-marketplace-publish` | Open source a Frappe app and list it on the Frappe Cloud Marketplace (v1): cleanup, license, logo, docs, GitHub settings, screenshots and listing kit |
| `frappe-load-test` | Load and stress test any Frappe/ERPNext app (or web API): auto-discover what it does, generate tests on its own plus user-given… |
| `frappe-wiki-git-sync` | Keep the user docs of a Frappe app as Markdown in its GitHub repo and publish them to a Frappe Wiki v3 space with Git Sync: page format,… |
| `frappe-wiki-images` | Add or replace screenshots and images on live Frappe Wiki v3 pages for any client site: fill placeholders, refresh outdated images,… |
| `frappe-wiki-migrate` | Move Frappe Wiki v3 pages from one Frappe Cloud site to another without SSH or GitHub, using Server Scripts, System Console and a Ch… |
| `frappe-wiki-pages` | Write client-facing ERPNext wiki pages (Markdown) with flowcharts and GL tables from training transcripts or SOPs, for any client Fr… |
| `meeting-action-items` | Turn a meeting transcript (Teams/Zoom/Fathom/docx) into detailed, owner-by-owner action items grouped by topic, with context, open… |
| `skill-github-issue` | How to create bug reports and feature requests for frappe/erpnext and frappe/frappe GitHub repositories, including structure,… |
| `skill-helpdesk-ticket` | How to create support/helpdesk tickets for Frappe and ERPNext issues, including the template structure, functional writing conventions,… |
| `unifyxperts-requirements-doc` | Write ERPNext implementation Requirements Documents in the UnifyXperts structure, voice and brand. Use when drafting, extending,… |
| `unifyxperts-uat-checklist` | Create or update ERPNext UAT checklists (.xlsx) for any UnifyXperts client and module from training/meeting recordings, in the… |

## Add or update a skill

1. Put the skill in `skills/<name>/SKILL.md`. The folder name must match `name:` in the front matter.
2. Quote `description:` if it contains `: `.
3. Commit and push to `develop`. A workflow then opens a pull request to `main`. Nobody pushes to `main` directly.

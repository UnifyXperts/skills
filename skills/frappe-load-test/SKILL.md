---
name: "frappe-load-test"
description: "Load and stress test any Frappe/ERPNext app (or web API): auto-discover what it does, generate tests on its own plus user-given scenarios, run them until it breaks, and report results and issues."
---

# Load & Stress Test Any App

App-agnostic. Point it at an app (and a staging site). It:

1. **Discovers** what the app does (DocTypes, APIs, hooks, scripts, reports, jobs, integrations).
2. **Models usage**, either derived automatically, given by the user, or both (default: both).
3. **Generates** a full test catalog and the code to run it.
4. **Runs** a test ladder from smoke up to breaking point, with an auto-abort guard.
5. **Verifies** data integrity after every write test.
6. **Reports** a plain-language RESULTS.md (verdict, where it breaks, issue cards with file/function and exact fix, fix plan), plus the technical report, issues register and a regression baseline.

Primary tool: **Locust** (Python, distributed master/worker, `FastHttpUser`). Frappe's own **Recorder** and the source code are used for root cause.

## Hard rules

1. **Staging only.** Confirm exact target URLs before every run. Refuse production.
2. **No shared hosts with live benches/sites.** If the target shares a host, CPU or DB server with anything people use, stop and say so.
3. **Frappe Cloud targets:** the user must get Frappe's approval first.
4. **Snapshot before write tests:** `bench --site <site> backup --with-files`. Cleanup = restore.
5. **Mute side effects:** `bench --site <site> set-config mute_emails 1`. Point integrations (payment, shipping, tax, e-commerce, SMS, webhooks) at sandbox/mock endpoints or disable them. Never send load to a third-party production API.
6. **Test data is identifiable:** prefix `LT-` / users `lt-*@loadtest.invalid`.
7. **Resilience steps** (restart Redis, kill workers) need explicit approval each time.
8. **Generator on a separate machine.** Generator CPU > 80% = invalid results.

## Phase 0: Scope

Collect through **Checkpoint 1** below. Show every default and have it confirmed; never apply one silently:
- App(s) under test, and where the source is: bench path (`apps/<app>`), GitHub repo, or none (API-only discovery).
- Target staging site(s) and topology (single site, multi-site same bench, multi-bench, corporate + satellites).
- Mode: `auto`, `user`, or `both` (default `both`).
- User scenarios, in plain language or YAML (see Phase 2).
- Load numbers if known (users, peak hour, growth target). If unknown, use **tiers**: S = 50 users, M = 500, L = 5,000, XL = 20,000+. The breakpoint test finds real capacity regardless.
- SLOs if known. Defaults: p95 read 800 ms, write 2,000 ms, report 5,000 ms, error rate < 1%.

## Phase 0.5: Size the target

Run on the target and record the results in `app-map.md`:

```bash
nproc; free -m; swapon --show; df -h /
grep -E "workers|threads|timeout" /etc/supervisor/conf.d/*.conf 2>/dev/null || systemctl cat 'frappe-*' 2>/dev/null | grep -E "workers|timeout"
mysql -e "SHOW VARIABLES WHERE Variable_name IN ('innodb_buffer_pool_size','max_connections')"
redis-cli info memory | grep used_memory_human
```

Derive and show:
- **Estimated web concurrency:** about gunicorn workers × 1 (sync) or workers × threads (gthread). Requests beyond that queue up.
- **Free RAM:** total minus (MariaDB buffer pool + about 150 MB per gunicorn worker + about 120 MB per RQ worker + Redis). Under 200 MB free means the target is RAM-bound before it is CPU-bound.
- **Scaled test plan.** Replace the fixed tiers with values sized to the machine:

| Target RAM | Start step | Step size | Max users | Soak length |
|---|---|---|---|---|
| ≤ 1 GB | 2 | +2 | 50 | 30 min |
| 2–4 GB | 5 | +10 | 300 | 1 h |
| 8–16 GB | 20 | +50 | 2,000 | 2 h |
| 32 GB+ | 100 | +100–500 | 20,000+ | 4 h |

These are starting values only. The breakpoint test finds the real limit.

**Small-machine rules (≤ 2 GB):**
- Warn the user before testing that out-of-memory is likely, and that MariaDB may be killed by the OOM killer.
- Run the soak only after the breakpoint is known, at 50% of it.
- Run report and PDF tests at a concurrency of 1–3 only.
- Confirm that a snapshot exists. An OOM can corrupt in-flight writes.

## Resource guard (all targets)

Besides the latency/error guard, stop the run when the target is about to run out of memory.

1. Start the Locust master with its web UI so the run can be stopped remotely: `locust ... --master --autostart --autoquit 10` (no `--headless`).
2. Run `monitor/guard.sh` on the target. It stops the run through the master's `/stop` endpoint.

```bash
#!/usr/bin/env bash
# monitor/guard.sh: usage: LT_MASTER_URL=http://<master-ip>:8089 ./guard.sh
MIN_AVAIL_MB=${MIN_AVAIL_MB:-150}
MAX_SWAP_MB=${MAX_SWAP_MB:-256}
MAX_LOAD=${MAX_LOAD:-$(( $(nproc) * 4 ))}
while sleep 3; do
  avail=$(awk '/MemAvailable/ {print int($2/1024)}' /proc/meminfo)
  swap=$(awk '/SwapTotal/ {t=$2} /SwapFree/ {f=$2} END {print int((t-f)/1024)}' /proc/meminfo)
  load=$(cut -d' ' -f1 /proc/loadavg | cut -d. -f1)
  if (( avail < MIN_AVAIL_MB || swap > MAX_SWAP_MB || load > MAX_LOAD )); then
    echo "$(date -Is) GUARD STOP avail=${avail}MB swap=${swap}MB load=${load}" | tee -a guard.log
    curl -s "$LT_MASTER_URL/stop" >/dev/null
    break
  fi
done
```

The report records the reason for every stop (latency, errors or a resource limit) and the user count at that moment. A resource stop is the breaking point for that machine, and its cause goes into the issues register (for example "RAM-bound at 18 users: MariaDB buffer pool + 3 gunicorn workers exceed 1 GB").

## Checkpoints (mandatory)

The skill never runs load without the user's explicit approval of the numbers. It never guesses a value silently: every default is shown and confirmed.

### Checkpoint 1: Intake questions (before discovery)

Ask with the question tool (AskUserQuestion in Claude Code), at most 4 per round, with the recommended option first. Skip a question only when the user already answered it.

1. **Target:** site URL(s), whether it is staging, and whether it shares a host with live sites.
2. **Scope:** whole app, specific modules/DocTypes, or specific APIs. Mode: auto / my scenarios / both.
3. **Real users:** total users, concurrent at peak, peak window (e.g. 8:00–8:15), roles and their mix.
4. **Volume:** transactions per user per day, items per document, data size in production.
5. **Load level:** expected peak (1x), growth target (e.g. 2x/5x), or "find the max".
6. **SLOs:** p95 targets for read/write/report and max error rate. Offer the defaults (800 ms / 2 s / 5 s / 1%) as one option.
7. **Limits:** max test duration, allowed time window, data to avoid, integrations to mock, and whether a snapshot restore is acceptable.
8. **Test types:** all, or pick from smoke/baseline/load/spike/step/soak/contention/abuse/mixed/resilience.

### Checkpoint 2: Pre-flight plan (after discovery + sizing, before any load)

Show this plan and **wait for an explicit "go"**. Recompute and show it again after any change.

```
PRE-FLIGHT PLAN: <app> on <site>          run_id: <id>
Target        : <url> | <vCPU> vCPU, <RAM> GB, swap <x> | gunicorn <w>x<t> | RQ <n> | DB buffer <x>
Generator     : <host>, <cores> cores, est. max <N> users
Scope         : <n> DocTypes, <n> APIs, <n> reports, <n> jobs (auto <a>, user <u>)
Real-world    : <users> users, <peak concurrent> at peak, <window>
Derived load  : <RPS avg> avg / <RPS peak> peak | read:write <r:w>
SLOs          : p95 read <x> | write <x> | report <x> | errors < <x>%
Guards        : stop at errors > <x>% or p95 > <x> ms or free RAM < <x> MB or swap > <x> MB or load > <x>
Data          : seed <n> users, <n> masters (LT- prefix) | snapshot: <path> | mute_emails: on | mocked: <list>

Stage        Users (start→max)  Step   Spawn/s  Duration  Pass if
Smoke        1→3                -      1        2m        0 errors
Baseline     <x>                -      <x>      10m       record p50/p95
Load         <x> (1x)           -      <x>      30m       SLOs met
Spike        0→<x>              -      <x>      15m       recover < <x>s
Contention   <x> on 1 record    -      <x>      5m        no duplicates, no corruption
Abuse        <x>                -      <x>      5m        no 500s
Step         <x>→<max>          +<x>   <x>      until guard   find breaking point
Mixed        <x>                -      <x>      30m       SLOs met
Soak         <x> (60–80%)       -      <x>      <x>h      no drift, no leak
Resilience   needs separate approval

Total time ≈ <x> h | Risk notes: <OOM likely / shared host / Frappe Cloud approval / ...>
Reply: go / change <field> / skip <stage>
```

### Checkpoint 3: After every stage

Print this before starting the next stage, and wait for "continue" unless the user said "run all":

```
STAGE RESULT: <stage>                    run_id/<stage>
Users       : planned <x> | reached <x> | spawn <x>/s | duration <x> (planned <x>)
Throughput  : <x> RPS avg, <x> peak | <x> transactions/h | <x> requests total
Latency p95 : read <x> | write <x> | report <x>   (SLO <x>/<x>/<x>)  → PASS/FAIL
Errors      : <x>% | top: <exc_type> <n>, <exc_type> <n>
Stopped by  : completed | latency guard | error guard | RAM guard | load guard (at <x> users)
Target peak : CPU <x>% | free RAM <x> MB | swap <x> MB | DB threads <x> | lock waits <x>/s | RQ backlog <x>
Integrity   : PASS/FAIL (<checks failed>)
New issues  : LT-0xx <title> [sev], ...
Next        : <next stage> at <users> users. Continue? (continue / change / stop)
```

### Final summary (top of report.md, and in chat)

```
SUMMARY: <app> on <site> (<hardware>)
Tested       : <stages run> | max users reached <x> | total requests <x> | total time <x>
Capacity     : breaks at <x> users / <x> RPS (<first failure mode>, <first saturated resource>)
At SLO       : <x> transactions/h while p90 < <x> | headroom vs target: <x>x
Verdict      : READY / READY WITH FIXES / NOT READY for <target users>
Top issues   : 1. ... 2. ... 3. ...
Integrity    : <pass/fail counts>
Not tested   : <skipped items + reasons>
```

## Phase 1: Discover the app

Produce `loadtest/app-map.md` and `loadtest/app-map.json`. Use source when available, and the site API otherwise. Cover every item below and mark each one found / none / not checked.

### From source (`apps/<app>/<app>/`)

| Look at | Extract | Why it matters under load |
|---|---|---|
| `modules.txt`, `*/doctype/*/*.json` | DocTypes, fields, links, child tables, `is_submittable`, `autoname`, unique fields, indexes (`search_index`) | Payload shape, naming contention, missing indexes |
| DocType controllers `*.py` | `validate`, `before_save`, `on_submit`, `on_cancel`, `on_update` logic | Hidden cost per write |
| `@frappe.whitelist` functions | Method path, args, `allow_guest`, `methods` | API surface |
| `hooks.py` | `doc_events` (incl. on core DocTypes like Sales Invoice), `scheduler_events`, `override_whitelisted_methods`, `override_doctype_class`, `permission_query_conditions`, `has_permission`, `website_route_rules`, `fixtures` | Extra work on core flows, per-row permission cost |
| `frappe.enqueue` / `enqueue_doc` | Job functions, queues | Queue backlog |
| `requests.` / `make_get_request` / `make_post_request` / SDK clients | Outbound integrations | Slow upstream blocks gunicorn workers |
| `*/report/*` | Query/script reports | Heavy reads |
| `public/js`, `*.js` client scripts | `frappe.call` / `frappe.xcall` targets, triggers per form event | What the UI really calls, and how often |
| `www/`, portal pages, web forms | Guest routes | Anonymous traffic |
| Print formats, `get_pdf` | PDF generation | Classic CPU/RAM breaker |
| `frappe.publish_realtime` | Realtime events | Socket.io load |
| File handling (`save_file`, uploads) | Upload endpoints | Disk/memory pressure |
| Fixtures: Workflows, Custom Fields, Property Setters | States, transitions, extra fields on core DocTypes | Journey steps |

Whitelisted-method extractor (`loadtest/tools/find_whitelisted.py <apps/app/app>`):

```python
import ast, json, pathlib, sys

app_dir = pathlib.Path(sys.argv[1])
pkg_root = app_dir.parent
out = []
for py in app_dir.rglob("*.py"):
    try:
        tree = ast.parse(py.read_text())
    except SyntaxError:
        continue
    module = ".".join(py.relative_to(pkg_root).with_suffix("").parts)
    for cls in [n for n in ast.walk(tree) if isinstance(n, ast.ClassDef)]:
        for fn in cls.body:
            fn.parent_class = cls.name
    for node in ast.walk(tree):
        if not isinstance(node, (ast.FunctionDef, ast.AsyncFunctionDef)):
            continue
        for dec in node.decorator_list:
            target = dec.func if isinstance(dec, ast.Call) else dec
            if not ast.unparse(target).endswith("whitelist"):
                continue
            options = {k.arg: ast.unparse(k.value) for k in dec.keywords} if isinstance(dec, ast.Call) else {}
            out.append({
                "method": f"{module}.{node.name}",
                "doc_method_of": getattr(node, "parent_class", None),
                "args": [a.arg for a in node.args.args if a.arg != "self"],
                "n_defaults": len(node.args.defaults),
                "options": options,
                "file": str(py),
                "line": node.lineno,
            })
json.dump(out, sys.stdout, indent=1)
```

Doc methods (`doc_method_of` set) are called with `POST /api/method/run_doc_method` (`dt`, `dn`, `method`, `args`).

### From the site (always, and the only source when code is unavailable)

Run on the target with `bench --site <site> console`, then `exec(open('loadtest/tools/export_meta.py').read())`. Set `APP` first.

```python
import json, frappe

APP = "my_app"
SKIP = {"Section Break", "Column Break", "Tab Break", "HTML", "Button", "Heading", "Fold", "Image"}


def field_info(doctype):
    meta = frappe.get_meta(doctype)
    fields = []
    for df in meta.fields:
        if df.fieldtype in SKIP:
            continue
        info = {k: df.get(k) for k in ("fieldname", "fieldtype", "reqd", "options", "unique", "read_only", "fetch_from", "default", "search_index")}
        if df.fieldtype == "Link" and df.options:
            info["samples"] = frappe.get_all(df.options, limit=50, pluck="name")
        if df.fieldtype in ("Table", "Table MultiSelect"):
            info["child"] = field_info(df.options)
        fields.append(info)
    return {
        "submittable": meta.is_submittable, "autoname": meta.autoname,
        "row_count": frappe.db.count(doctype) if not meta.istable else None,
        "fields": fields,
    }


modules = frappe.get_all("Module Def", filters={"app_name": APP}, pluck="name")
own = frappe.get_all("DocType", filters={"module": ["in", modules], "istable": 0}, pluck="name")
hooked = list((frappe.get_hooks("doc_events", app_name=APP) or {}).keys())
customized = frappe.get_all("Custom Field", filters={"module": ["in", modules]}, pluck="dt", distinct=True)
targets = sorted({d for d in own + hooked + customized if d != "*" and frappe.db.exists("DocType", d)})

out = {
    "app": APP,
    "doctypes": {d: field_info(d) for d in targets},
    "server_scripts": frappe.get_all("Server Script", filters={"disabled": 0}, fields=["name", "script_type", "api_method", "allow_guest", "reference_doctype", "doctype_event", "event_frequency"]),
    "client_scripts": frappe.get_all("Client Script", filters={"enabled": 1}, fields=["name", "dt", "view"]),
    "reports": frappe.get_all("Report", filters={"module": ["in", modules]}, fields=["name", "report_type", "ref_doctype"]),
    "workflows": frappe.get_all("Workflow", filters={"is_active": 1}, fields=["name", "document_type"]),
    "webhooks": frappe.get_all("Webhook", filters={"enabled": 1}, fields=["name", "webhook_doctype", "webhook_docevent", "request_url"]),
    "scheduler": frappe.get_hooks("scheduler_events", app_name=APP),
    "site_config": {k: frappe.conf.get(k) for k in ("rate_limit", "gunicorn_workers", "background_workers", "max_file_size")},
}
path = f"/tmp/app_map_{APP}.json"
with open(path, "w") as f:
    json.dump(out, f, indent=1, default=str)
print(path, len(targets), "doctypes")
```

Also check: gunicorn worker count (supervisor/systemd config), RQ worker count per queue, nginx `limit_req`, CDN/WAF, MariaDB `innodb_buffer_pool_size` and `max_connections`, and data volume of the hot tables. **IP-keyed rate limits throttle a few generator IPs unrealistically.** Decide with the user whether to mirror prod or whitelist the generator IPs, and record the decision.

### Static performance scan (source available)

Flag each hit with file:line as a **candidate issue**, to be confirmed or dismissed by the load results:
- `frappe.get_doc` / `frappe.db.get_value` / `frappe.db.sql` inside loops (N+1).
- `frappe.get_all` / `get_list` without `limit` on growing tables; `limit_page_length=0`.
- Filters/order on fields without `search_index`, `unique` or a DB index.
- `frappe.db.commit()` inside loops or controllers.
- Outbound HTTP inside request path without timeout; HTTP inside `validate` / `on_submit`.
- Heavy work in `doc_events` on high-volume core DocTypes.
- `frappe.cache` misuse: no expiry, or a full rebuild on every request.
- `ignore_permissions` missing on bulk background work, or `permission_query_conditions` doing subqueries.
- PDF generation or large exports in the request path instead of enqueued.
- **Settings that serialize writes** (check on the site, not in code): Selling Settings `sales_update_frequency = Each Transaction` (updates the Company row on every submit); one shared naming series for all users; Stock Settings `auto_insert_price_list_rate_if_missing`; heavy Notifications or Assignment Rules on hot DocTypes; `track_changes` on hot DocTypes. Report each one as an issue, with the setting to change and the trade-off.

### Output: app map

`app-map.md` has a capability inventory (one row per DocType, method, report, job, integration, page), each with read/write, cost signals, static-scan flags and a **risk score** (Low/Med/High), plus a dependency graph: masters → transactions → submit → mapped/derived docs (`make_*` mapper methods) → reports.

## Phase 2: Usage model

### Auto-derived (mode `auto` or `both`)

Build journeys from the app map:
- **CRUD journey** per main DocType: list (with typical filters) → open → create → save → submit (if submittable) → follow-on mapper (`make_*`) → submit derived doc.
- **UI-realistic journey:** replay the `frappe.call`s the client scripts fire on form load / field change / save, so one "save" costs what it costs in the browser.
- **Workflow journey:** walk each active workflow's transitions with users holding the right roles.
- **API journey** per whitelisted method / API Server Script, with args from signatures and sampled link values.
- **Read journey:** list views, link search (`frappe.desk.search.search_link`), `frappe.client.get_count`, dashboards, reports.
- **Guest journey** for `allow_guest` methods and portal/web pages.
- **Background journey:** actions that enqueue jobs, plus direct scheduler pressure (measure queue drain time).

Assign default weights: reads 70 / writes 25 / reports 5, adjusted by risk score and any user input.

### User-assigned (mode `user` or `both`)

Accept plain language ("every morning 20k users call X on corporate, then technicians create DN and SI on franchise sites") or YAML. Convert plain language to YAML, show it, then merge:

```yaml
scenarios:
  - name: morning_check
    who: all_users
    target: corporate
    steps: ["POST /api/method/app.api.dnc_check"]
    window: {at: "08:00", minutes: 15, herd_factor: 8}
  - name: technician_stop
    who: technician
    target: franchise
    per_day: 10
    steps: [route_fetch, dn_insert, dn_submit, si_make, si_insert, si_submit]
```

If a user scenario conflicts with an auto journey, the user scenario wins. Auto journeys still run for anything the user did not cover, unless mode is `user`.

### Workload file

Write `loadtest/workload.yaml` with topology, journeys (auto + user, each tagged with its source), weights, schedule, SLOs and tier. Show the **derived load table** with the math: users → arrival rates → RPS per site / bench / DB server, including herd peaks.

## Phase 3: Test catalog

Generate `loadtest/test-catalog.md` with a **coverage matrix**: every capability from the app map × every applicable test type. Each cell is generated, or skipped with a reason. Nothing is left blank.

### Test types (run in this order, see Phase 6)

| Type | Shape | Answers |
|---|---|---|
| Smoke | 1–5 users, 2 min | Scripts valid, auth OK, no 4xx from bad payloads |
| Baseline | 10% of target, 10 min | Reference latency per call |
| Load | 100% target, 30 min | SLOs met at expected load |
| Spike | 0 → target at herd rate | Survives bursts? Recovery time? |
| Step / breakpoint | +N users per step until the guard aborts | Max capacity, first failure mode, first saturated resource |
| Soak | 60–80% target, 2–4 h (time-compressed day) | Memory growth, queue backlog, drift, bloat |
| Contention | Few users on the same hot record | Locks, deadlocks, races, duplicates |
| Abuse | Invalid/extreme input at moderate rate | Graceful 4xx, no 500s, no hung workers |
| Mixed | All journeys plus reports and jobs together | Interaction effects |
| Resilience (approval) | Restart Redis/worker under load | Recovery, lost jobs, stuck docs |

### Generation rules by capability

**Every DocType in scope:**
- list with common filters, sort and pagination; `get_count`; link search on it.
- get single doc; insert minimal valid doc; insert doc with a large child table (100–500 rows).
- save/update; submit, cancel and amend if submittable; delete (on LT docs only).
- Concurrent edit of the same doc (expect `TimestampMismatchError`, never lost updates).
- Burst inserts on the same naming series (lock waits).
- Invalid link values, missing mandatory fields, wrong types (expect 417/4xx, never 500).

**Every whitelisted method / API Server Script:**
- Ramp with valid args. The same args concurrently test idempotency and double execution.
- Arg fuzzing from the signature (missing, null, huge strings, wrong type, SQL/HTML-ish strings); expect 4xx.
- `allow_guest`: unauthenticated flood, plus oversized payloads.
- Methods that write: verify the side effects in integrity checks.

**Mapper / follow-on flows:** run the same mapping twice concurrently from one source (over-billing, duplicates).

**Reports:** wide date ranges and heavy filters, alone and during write peak.

**Background jobs / scheduler:** enqueue floods; measure backlog growth and drain time; check failed jobs.

**Integrations:** a mock upstream with configurable latency (0 ms, 2 s, 10 s, timeout) shows how many gunicorn workers a slow third party can hold.

**PDF / print / exports:** concurrent PDF generation and large exports (CPU/RAM breaker).

**File uploads:** concurrent uploads near `max_file_size`.

**Permissions:** the same list/report as a user with many User Permissions vs Administrator (cost of permission queries).

**Realtime (if used):** many socket.io connections plus event fan-out (optional, `python-socketio` client in Locust).

**Guest/portal pages:** anonymous GET traffic, cache behavior.

**Contention, ERPNext-specific (when stock/accounting DocTypes are touched):** same item + warehouse with low stock; same customer credit limit; concurrent payment allocation against one invoice; stock repost queue growth.

## Phase 4: Generate code

```
loadtest/
  app-map.md  app-map.json  workload.yaml  test-catalog.md
  tools/find_whitelisted.py  tools/export_meta.py
  seed/seed_users.py  seed/seed_data.py
  locust/common.py  locust/payloads.py  locust/journeys/*.py
  locust/shapes/{step,spike,soak,day}.py
  monitor/collect.sh
  checks/integrity.py
  results/<run_id>/
  issues.md  report.md  baseline.json
```

### seed/seed_users.py

Creates `lt-*` users per company/role with User Permissions and API keys. Writes a creds CSV with columns `site, company, role, user, api_key, api_secret`, plus any context columns the journeys need (warehouse, territory, etc.). Run with bench console `exec(open(...).read())`. Generate the API secret with `frappe.generate_hash(length=15)` and save it on the User.

### seed/seed_data.py

Creates the LT masters the journeys need (derived from the Link fields of the journey DocTypes), plus enough volume to match production row counts on hot tables if the DB is small. For contention tests, deliberately scarce resources (low stock, low credit limit).

At scale (10k+ records), seed with `frappe.model.document.bulk_insert(doctype, generator, chunk_size=1000, commit_chunks=True)` and `frappe.flags.in_import = 1`, not with one `insert()` per record. Write the scale used (counts per master) to `sites/<site>/loadtest.json`, and have the journeys read it so the seed and the test always agree.

**Naming-series contention is a variable, not an accident.** Run the write tests twice: once with the site's real naming setup, and once with per-branch/per-user series (e.g. `SINV-.branch.-.######` with a `branch` field set per user). If the per-branch run is much faster, a shared naming series is the bottleneck. Report it, with the fix.

### locust/common.py

Frappe client and abort guard:

```python
import csv, json, os, random, time
from urllib.parse import urlencode

import gevent
from locust import events
from locust.runners import MasterRunner, LocalRunner, STATE_STOPPING, STATE_STOPPED, STATE_CLEANUP

TIME_SCALE = float(os.getenv("LT_TIME_SCALE", "1"))
MAX_FAIL = float(os.getenv("LT_MAX_FAIL", "0.05"))
MAX_P95_MS = float(os.getenv("LT_MAX_P95_MS", "10000"))


def load_pool(path):
    with open(path) as f:
        return list(csv.DictReader(f))


def think(lo, hi):
    return random.uniform(lo, hi) / TIME_SCALE


class Frappe:
    def __init__(self, client, base, key=None, secret=None):
        self.client = client
        self.base = base.rstrip("/")
        self.headers = {"Accept": "application/json", "Content-Type": "application/json"}
        if key:
            self.headers["Authorization"] = f"token {key}:{secret}"

    def call(self, method, label=None, expect=(200,), **data):
        url = f"{self.base}/api/method/{method}"
        with self.client.post(url, json=data, headers=self.headers, name=label or method, catch_response=True) as r:
            return _check(r, expect)

    def get_list(self, doctype, fields=None, filters=None, limit=20, order_by=None, label=None):
        params = {"fields": json.dumps(fields or ["name"]), "filters": json.dumps(filters or []), "limit_page_length": limit}
        if order_by:
            params["order_by"] = order_by
        url = f"{self.base}/api/resource/{doctype}?{urlencode(params)}"
        with self.client.get(url, headers=self.headers, name=label or f"list {doctype}", catch_response=True) as r:
            return _check(r, (200,))

    def get_doc(self, doctype, name, label=None):
        url = f"{self.base}/api/resource/{doctype}/{name}"
        with self.client.get(url, headers=self.headers, name=label or f"get {doctype}", catch_response=True) as r:
            return _check(r, (200,))


def _check(r, expect):
    body = {}
    try:
        body = r.json()
    except Exception:
        pass
    exc = body.get("exc_type", "")
    if r.status_code in expect:
        r.success()
        return body.get("message", body.get("data"))
    if r.status_code >= 500 and not exc:
        exc = "ServerError"
    r.failure(f"{r.status_code} {exc}".strip())
    return None


def _guard(env):
    while env.runner.state not in (STATE_STOPPING, STATE_STOPPED, STATE_CLEANUP):
        time.sleep(5)
        total = env.stats.total
        if total.num_requests < 200:
            continue
        p95 = total.get_current_response_time_percentile(0.95) or 0
        if total.fail_ratio > MAX_FAIL or p95 > MAX_P95_MS:
            print(f"ABORT: fail_ratio={total.fail_ratio:.3f} p95={p95}ms users={env.runner.user_count}")
            env.runner.quit()
            return


@events.init.add_listener
def _on_init(environment, **_):
    if isinstance(environment.runner, (MasterRunner, LocalRunner)):
        gevent.spawn(_guard, environment)
```

Abuse tests pass `expect=(400, 403, 404, 409, 417)`, so a correct rejection counts as a success and a 500 counts as a failure.

**Use the desk APIs for UI journeys.** `frappe.client.insert` skips work that the browser triggers. For any journey that stands for a human in Desk, call the same endpoints as the network tab (pattern from `frappe/caffeine`):

```python
    def savedocs(self, doc, action="Save", label=None):          # action: Save | Submit | Cancel
        res = self.call("frappe.desk.form.save.savedocs", label=label or f"{doc['doctype']} {action}",
                        doc=json.dumps(doc), action=action)
        return None if res is None else self._last_docs
    def getdoc(self, doctype, name, label=None):
        return self.call("frappe.desk.form.load.getdoc", label=label or f"getdoc {doctype}", doctype=doctype, name=name)
    def list_view(self, doctype, page_length=20, filters=None):
        args = {"doctype": doctype, "fields": ["*"], "filters": filters or [], "order_by": f"`tab{doctype}`.creation desc",
                "start": 0, "page_length": page_length, "view": "List", "with_comment_count": 1}
        self.call("frappe.desk.reportview.get", label=f"list {doctype}", **args)
        self.call("frappe.desk.reportview.get_count", label=f"count {doctype}", doctype=doctype, filters=filters or [], fields=[], distinct=False, limit=1001)
    def make_mapped(self, mapper_method, source_name, label=None):
        return self.call("frappe.model.mapper.make_mapped_doc", label=label or mapper_method.rsplit(".", 1)[-1],
                         method=mapper_method, source_name=source_name)
```

- New docs sent to `savedocs` need `__islocal: 1`, `__unsaved: 1` and a temporary `name` such as `new-<doctype-slug>-<random>`. Child rows need the same, plus `parent`, `parentfield`, `parenttype` and `idx`.
- `savedocs` returns the saved doc in the response's `docs[0]`. Keep the raw response body in `_check` and expose `docs`.
- Keep `frappe.client.*` / `/api/resource` for **API-integration** journeys. Label each journey `ui` or `api` in `workload.yaml`.
- **Site header:** send `X-Frappe-Site-Name: <site>` so the base URL can be an IP:port. This hits one bench's gunicorn directly and skips DNS and nginx when you need to isolate them.
- **Sessions vs API keys:** UI journeys may log in with `/api/method/login` once per user (in `on_start`) and reuse the `sid` cookie. Session handling is part of the real cost. API journeys use token auth.

### locust/payloads.py

Build valid docs from exported meta:

```python
import json, os, random, uuid
from datetime import date

META = json.load(open(os.getenv("LT_META", "app-map.json")))["doctypes"]
OVERRIDES = json.load(open(os.getenv("LT_OVERRIDES", "overrides.json"))) if os.path.exists(os.getenv("LT_OVERRIDES", "overrides.json")) else {}


def value_for(f):
    ft = f["fieldtype"]
    if f.get("unique") or ft in ("Data", "Small Text", "Text", "Long Text", "Text Editor"):
        return f"LT-{uuid.uuid4().hex[:10]}"
    if ft in ("Int",):
        return random.randint(1, 10)
    if ft in ("Float", "Currency", "Percent"):
        return round(random.uniform(1, 100), 2)
    if ft == "Date":
        return date.today().isoformat()
    if ft == "Select":
        opts = [o for o in (f.get("options") or "").split("\n") if o]
        return random.choice(opts) if opts else None
    if ft == "Link":
        samples = f.get("samples") or []
        return random.choice(samples) if samples else None
    if ft == "Check":
        return 0
    return None


def build(doctype, child_rows=(1, 3), meta=None, **fixed):
    meta = meta or META[doctype]
    doc = {"doctype": doctype} if doctype else {}
    for f in meta["fields"]:
        if f.get("read_only") or f.get("fetch_from"):
            continue
        if f["fieldtype"] in ("Table", "Table MultiSelect"):
            if f.get("reqd"):
                doc[f["fieldname"]] = [build(None, meta=f["child"]) for _ in range(random.randint(*child_rows))]
            continue
        if f.get("reqd") and f.get("default") in (None, ""):
            doc[f["fieldname"]] = value_for(f)
    doc.update(OVERRIDES.get(doctype or "", {}))
    doc.update(fixed)
    return doc
```

Business validations will reject some generated docs. During smoke, read the `exc_type` and `_server_messages`, then fix by adding defaults to `overrides.json` or fixed kwargs in the journey. Never count smoke-phase payload errors as system findings.

### locust/journeys

One file per journey, generated from `workload.yaml`. Pattern:

```python
import os, random
from locust import FastHttpUser, task
from common import Frappe, load_pool, think
from payloads import build

CREDS = load_pool(os.getenv("LT_CREDS", "creds.csv"))


class CrudJourney(FastHttpUser):
    weight = 25
    host = os.environ["LT_HOST"]
    DOCTYPE = "My DocType"

    def wait_time(self):
        return think(5, 30)

    def on_start(self):
        c = random.choice(CREDS)
        self.ctx = c
        self.api = Frappe(self.client, c["site"], c["api_key"], c["api_secret"])

    @task(5)
    def browse(self):
        rows = self.api.get_list(self.DOCTYPE, ["name", "modified"], limit=20, order_by="modified desc")
        if rows:
            self.api.get_doc(self.DOCTYPE, random.choice(rows)["name"])

    @task(2)
    def create_submit(self):
        doc = self.api.call("frappe.client.insert", label=f"{self.DOCTYPE} insert", doc=build(self.DOCTYPE, company=self.ctx.get("company")))
        if doc and doc.get("docstatus") == 0:
            self.api.call("frappe.client.submit", label=f"{self.DOCTYPE} submit", doc=doc)
```

Multi-site targets: each user builds `Frappe(...)` clients for every site its journey touches (absolute URLs work with `FastHttpUser`). Windowed or herd journeys run their step in `on_start`, so **spawn rate = arrival rate**. Contention journeys pin all users to one record and live in their own file.

### locust/shapes

- `step.py`: +`LT_STEP_USERS` every `LT_STEP_TIME` s up to `LT_MAX_USERS` (the guard ends it at the break).
- `spike.py`: jump to `LT_USERS` at `LT_SPAWN_RATE`, hold `LT_HOLD` s.
- `soak.py`: a constant level for `LT_DURATION`.
- `day.py`: piecewise schedule from `workload.yaml`, compressed by `LT_TIME_SCALE`.

```python
import os
from locust import LoadTestShape

class StepShape(LoadTestShape):
    step_users = int(os.getenv("LT_STEP_USERS", "100"))
    step_time = int(os.getenv("LT_STEP_TIME", "120"))
    max_users = int(os.getenv("LT_MAX_USERS", "20000"))
    spawn_rate = float(os.getenv("LT_SPAWN_RATE", "20"))

    def tick(self):
        t = self.get_run_time()
        if t > (self.max_users // self.step_users + 1) * self.step_time:
            return None
        return min(self.max_users, (int(t // self.step_time) + 1) * self.step_users), self.spawn_rate
```

### Running

```bash
pip install locust
locust -f journeys/crud.py --headless -u 3 -r 1 -t 2m --csv results/$RUN/smoke
locust -f journeys/crud.py,journeys/api.py,shapes/step.py --master --headless \
  --expect-workers 8 --csv results/$RUN/step --html results/$RUN/step.html
locust -f journeys/crud.py,journeys/api.py --worker --master-host <master-ip>   # one per core
```

Sizing: roughly 500–2,000 `FastHttpUser`s per core with realistic think time. Add workers/machines before trusting high-tier numbers.

**Scale-down rule:** when production topology (e.g. 100 sites) can't be reproduced, send the **full aggregate rate** at shared resources (shared bench, DB server, Redis, central/corporate site) through a few representative sites. Never extrapolate linearly from a small test, and state this in the report.

## Phase 5: Monitor

`monitor/collect.sh` runs on the target. Every 5 s it writes to `results/<run>/monitor.csv`:
- CPU, RAM and load (`vmstat`); gunicorn process count and RSS; generator CPU (on the generator).
- MariaDB `SHOW GLOBAL STATUS`: `Threads_running`, `Threads_connected`, `Innodb_row_lock_waits`, `Innodb_row_lock_time`, `Slow_queries`. At the end, `SHOW ENGINE INNODB STATUS` for the latest deadlock.
- Redis: `LLEN` of each `rq:queue:*` key; used memory.
- Logs: `WORKER TIMEOUT` count in `logs/web.error.log`; `logs/worker.error.log`; new **Error Log** DocType rows in the run window.

**Root cause:** for the 5 slowest or most-failing endpoints, rerun them at light load with Frappe **Recorder** on (Desk → Recorder, or `frappe.recorder.start` / `stop`). Capture SQL count, duplicate queries and slow queries per request, then map them back to source file:line.

### Deep profiling (bench host access)

When you have shell access to the target bench, add these to every load stage (technique from `frappe/caffeine`):

- **py-spy** on gunicorn and RQ workers: `py-spy record --pid <pid> --subprocesses --format raw -o web.pyspy`. Rank functions by CPU share. Group the samples into app code, DB driver (`pymysql`/`MySQLdb`), Redis and framework.
- **MariaDB slow log for the run only:** `SET GLOBAL slow_query_log=1, long_query_time=0.2, log_output='FILE', slow_query_log_file='<run>/slow.log'` at start, and `slow_query_log=0` at the end. Normalize the queries (strip literals), then rank by total time.
- **Row-lock waits** during the run: `information_schema.INNODB_LOCK_WAITS` (MariaDB) or `performance_schema.data_lock_waits`.
- **Redis:** `INFO commandstats` and `used_memory` before and after the run, reported as the delta in calls per command and cache memory growth. Also the RQ queue lengths and `rq:failed:*` counts.
- **CPU steal** from `/proc/stat`. Over about 5% on a cloud VM means noisy neighbours: results are not comparable between runs.
- **Error Log export** for the run window (`creation >= run_start`).

**Recorder row-scaling profile.** Run each write journey with 1 user, no think time, and Recorder on, twice: with 1 child row and with 11. Then, per endpoint:
- queries per request (1 row) = the fixed cost
- (queries at 11 rows - queries at 1 row) / 10 = **queries per child row**. Anything above about 2 per row is an N+1. Report it with the call site from the recorder stack.

Use `capture_doc_events=False, explain=False`, and export the recorder requests yourself, without `recorder.stop()`, which queues an EXPLAIN for every query.

### Standard benchmark mode (frappe/caffeine)

When the user wants to **compare hardware, server tuning, or Frappe/ERPNext versions**, not test a custom app, use Frappe's own benchmark instead of generating one:

```bash
bench get-app https://github.com/frappe/caffeine && bench new-site lt-bench.local --install-app erpnext --install-app caffeine
bench --site lt-bench.local setup-loadtest-data            # options: --n-warehouses --users-per-warehouse --n-items
k6 run --vus 100 --duration 10m -e BASE_URL=http://127.0.0.1:8000 -e SITE=lt-bench.local apps/caffeine/caffeine/loadtest/script.js
# profiled runs and A/B compare (stop the bench web/worker processes first; the harness starts its own):
H=apps/caffeine/caffeine/loadtest/harness/lt.py
./env/bin/pip install py-spy
./env/bin/python $H reset --bench . --site lt-bench.local --save
./env/bin/python $H load --bench . --site lt-bench.local --label base --reset --duration 10m --vus 20
./env/bin/python $H compare logs/loadtest/<base> logs/loadtest/<new>
```

- It needs a **fresh site** (it creates its own company) and k6.
- Reference result: about 130K transactions/hour with P90 < 1 s on 16 vCPU / 32 GB (v16). Use it only to check the order of magnitude.
- Run it on a client's staging hardware as a **platform baseline** before the custom-app tests. If the platform baseline is already low, the problem is the server or its config, not the app.
- caffeine is AGPL-3.0. Use it as a tool; don't copy its code into client apps.

## Phase 6: Run ladder

Smoke → Baseline → Load → Spike → Contention → Abuse → Step/breakpoint → Mixed → Soak → (Resilience with approval).

Gate rules:
- Smoke must pass clean. Fix the test code until it does.
- Restore the snapshot between write-heavy stages when the data drift would skew the next stage.
- After each stage: integrity checks, then add issues, then decide whether to continue. Stop and report if a stage shows data corruption.
- Change one variable at a time when the user asks to retest after a fix.

## Phase 7: Integrity checks

`checks/integrity.py` runs per site after every write stage. It always runs the generic checks, and the module checks for the DocTypes the app touches:

**Generic:**
- LT drafts left at `docstatus=0` that a journey meant to submit (partial failures).
- Duplicate docs from idempotency or double-tap tests (same business key, more than one submitted).
- Child rows without a parent; derived docs whose source link is broken.
- Error Log rows and failed RQ jobs in the run window.
- App-specific invariants inferred from controllers (totals = sum of rows, status consistent with docstatus, counters), listed in the catalog.

**ERPNext accounting/stock (if touched):**
- GL balanced per voucher.
- No duplicate GL/SLE per voucher.
- `per_billed` / `per_delivered` ≤ 100.
- No negative `tabBin.actual_qty` when negative stock is disabled.
- Repost Item Valuation backlog.

## Phase 8: Results and issues

### `issues.md` (issues register)

One entry per finding:

```
### LT-007: Sales Invoice submit deadlocks above 300 concurrent users  [High]
- Found by: step test run lt-20261126-b, stage 6 (300 users)
- Evidence: 4.2% `500 QueryDeadlockError` on "SI submit"; Innodb_row_lock_waits 40/s; deadlock trace in results/.../innodb.txt
- Reproduce: locust -f journeys/contention_si.py -u 50 -r 50 -t 3m
- Cause: apps/my_app/my_app/hooks/sales_invoice.py:42 updates a shared counter row on every on_submit
- Fix: move counter update to an enqueued job or use an atomic UPDATE ... SET x = x + 1
- Static-scan link: S-03
```

Severity:
- **Critical:** data corruption or loss, or duplicate posting.
- **High:** errors or SLO breach at or below target load.
- **Medium:** breaks between 1× and 2× target, or a slow leak in soak.
- **Low:** inefficiency with headroom left.
- **Info:** a confirmed static-scan hit with no impact yet.

Static-scan candidates that the load results did not confirm are listed as **Info**, with the reason.

### `report.md` (offer it as a doc to share)

1. Scope, app summary, environment, rate-limit decision, generator size, scale-down caveats.
2. Coverage matrix summary: capabilities found vs tested vs skipped (with reasons).
3. Derived load table vs achieved.
4. Per stage: users, RPS, p50/p95/p99 per labeled call, error rate, SLO pass/fail.
5. **Capacity:** breaking point (users/RPS), first failure mode, first saturated resource, and headroom vs target.
6. Error taxonomy by `exc_type`.
7. Integrity results.
8. Top issues (from the register), ranked fixes, and the expected gain from each.

### Reporting conventions

- **Headline capacity metric:** business transactions per hour (one submitted document = one transaction) **while P90 stays under the SLO**, alongside the peak throughput with no latency limit.
- Report **write p95 per minute** across a run, to show drift during soak tests.
- Report speedups and slowdowns as **ratios**, never percentages: latency `before / after`, throughput `after / before` (e.g. "submit is 1.8x faster").
- In comparisons, list **regressions first**, then improvements.
- For A/B runs on hardware you control (not cloud VMs), reduce noise: fixed CPU governor (`performance`), turbo off, the same data snapshot (reset before each run), and the same gunicorn worker/thread count. Note which of these you could not control.

### `baseline.json`

Per-endpoint p50/p95/p99, error rate, breakpoint users/RPS, run config and git commit of the app. On later runs, compare against it and flag regressions > 20% in the report.

## Phase 8.5: Plain-language results (always)

Every run ends with `results/<run_id>/RESULTS.md`, shown in chat as well. It is written so that a functional consultant or a client can read it, and a developer can fix from it, **without opening any raw logs**. Rules:

- No unexplained jargon. When a technical term is needed (deadlock, p95, N+1, gunicorn worker), explain it in brackets once, in plain words.
- Talk in **business flows and user actions** ("submitting a Delivery Note"), not endpoints, first. Put the endpoint/function in the developer part.
- Every number has a meaning: "2.8 s (users notice a delay above 1 s)".
- Every problem has: what the user sees → where in the code → why → exact fix → how to check the fix worked.

### 1. Verdict (3–5 lines)

```
Can <app> on <site> handle <target> users?  → YES / YES AFTER FIXES / NO
- Works well up to ~<x> users at the same time.
- From ~<x> users, <business action> becomes slow (<x> s); at ~<x> users, <action> starts failing (<x>% of attempts).
- Main reason: <one sentence, plain>.
- After the top <n> fixes, expected capacity: ~<x> users (estimate, needs a retest).
```

### 2. Where it breaks (map by business flow)

One row per business flow / journey step. Status: OK (meets target), SLOW (works but over the target), FAILING (errors), BROKEN DATA (integrity problem).

```
Flow / step                         Status        Starts at   What the user sees                      Issue
Login + open dashboard              OK            -           -                                        -
Sales Invoice list                  SLOW          150 users   list takes 3 s to load                   LT-004
Create Delivery Note → Submit       FAILING       180 users   "Document has been modified" / error     LT-001
Make Sales Invoice from DN          BROKEN DATA   contention  same DN billed twice                     LT-002
Morning DNC check (corporate)       SLOW          spike       first 2 minutes take 8–10 s              LT-003
```

### 3. Issue cards (one per issue, most severe first)

```
LT-001  Submitting a Delivery Note fails under load            Severity: HIGH
────────────────────────────────────────────────────────────────────────────
WHAT IS HAPPENING (plain)
  When more than ~180 technicians submit Delivery Notes at the same time,
  about 4 in 100 submissions fail with an error. The user has to retry.
  Below 150 users this does not happen.

WHO / WHEN
  Technicians on franchise sites, at peak (morning route start).

WHERE IN THE SYSTEM (developer)
  App/file : pushplastic/hooks/delivery_note.py
  Function : update_route_status()  (runs on Delivery Note on_submit, line 42)
  Endpoint : frappe.desk.form.save.savedocs (action Submit)
  Evidence : 412 x QueryDeadlockError in run lt-20261126-b stage Step @180 users;
             Innodb_row_lock_waits 40/s; deadlock trace: results/.../deadlock.txt

WHY (plain, then technical)
  Every submission updates the same shared record, so submissions queue behind
  each other and some time out.
  Technical: on_submit does UPDATE on one Route row for all technicians → row-lock
  contention → deadlocks (two transactions waiting on each other).

FIX
  1. Move the route-status update to a background job:
       frappe.enqueue("pushplastic.route.update_status", route=doc.route,
                      enqueue_after_commit=True, deduplicate=True, job_id=f"route-{doc.route}")
  2. Or update with a single atomic query instead of get_doc().save():
       frappe.db.sql("UPDATE `tabRoute` SET done = done + 1 WHERE name=%s", doc.route)
  Effort: ~1–2 h. Risk: low (status becomes eventually consistent, seconds).

HOW TO VERIFY
  Re-run:  locust -f journeys/contention_dn.py -u 50 -r 50 -t 3m
  Pass if: 0 QueryDeadlockError, DN submit p95 < 2 s at 180 users.

EXPECTED GAIN
  DN submit failures 4% → ~0%; breaking point ~180 → ~300+ users (estimate).
```

Rules for cards:
- **Where** must name the app, file, function and line when source is available. Without source, name the endpoint/DocType/Server Script and say "source not available".
- **Fix** must be concrete: a code change, a setting (with its Desk path, e.g. *Selling Settings → Sales Update Frequency → Daily*), a Server/Client Script change, an index (`ALTER TABLE ... ADD INDEX` or "tick *Index* on field X in Customize Form"), or server config (gunicorn workers, RAM). Prefer Desk-configurable fixes when they solve it equally well.
- Give the **trade-off** of each fix in one line.
- If the cause is not certain, say so and list the next check that would confirm it. Never present a guess as fact.
- Infrastructure limits (RAM, CPU, too few workers) are issues too, with the sizing needed: "Needs ~2 GB more RAM, or reduce gunicorn workers from 5 to 3."

### 4. Fix plan

```
Order  Issue   Fix (short)                                 Effort   Gain                     Who
1      LT-002  Block double billing of DN (validation)    1 h      stops duplicate invoices  Dev
2      LT-001  Enqueue route status update                 2 h      failures → 0, +60% users  Dev
3      LT-004  Index customer + posting_date on SI         10 min   list 3 s → 0.4 s          Dev/Desk
4      LT-003  Cache DNC response for 5 min                1 h      morning spike 8 s → 0.5 s Dev
5      -       Gunicorn workers 3 → 5 (RAM allows)         5 min    +40% throughput           Server
Fix data-integrity issues first, then failures, then slowness, then infrastructure.
```

### 5. What was tested

Plain list: flows covered, max users reached, test duration, what was **not** tested and why (e.g. "Payment gateway not tested: mocked"). Link to `report.md` (full technical report) and `issues.md` for details.

### 6. Retest offer

End with: "Fix any of these and say `retest LT-001` (or `retest all`). I will re-run only the affected tests and show before → after as ratios."

## Phase 9: Cleanup

Restore the pre-run snapshot. Otherwise cancel and delete `LT-` docs in reverse dependency order, then LT masters, User Permissions and users. Unset `mute_emails` only if it was not set before. Re-enable any integrations you disabled.

## Non-Frappe targets

Same phases. Discovery uses an OpenAPI/Swagger spec, the framework route table (FastAPI `app.routes`, Django `urls.py`, Express routers) or recorded browser traffic (HAR) instead of DocType meta. The payload factory uses JSON schemas from the spec. Integrity checks come from the app's own invariants, agreed with the user.
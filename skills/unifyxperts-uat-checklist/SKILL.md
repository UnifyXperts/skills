---
name: "unifyxperts-uat-checklist"
description: "Create or update ERPNext UAT checklists (.xlsx) for any UnifyXperts client and module from training/meeting recordings, in the UnifyXperts × Frappe design with logos and a Sign-Off roll-up."
---

# UnifyXperts UAT Checklist

Use this skill to build User Acceptance Testing checklists for any UnifyXperts client and any ERPNext module (Sales, Purchase, Stock, Manufacturing, Accounts, HR, custom apps…), in one fixed UnifyXperts × Frappe design.

- The deliverable is always an `.xlsx` file named `<Module> - UAT Checklist - <Client>.xlsx`.
- Nothing in this skill is client-specific. Fill in the client, module, roles and terms each time.

## 1. Content rules (most important)

- **Source of truth is the training session(s) for the module.**
  - Find them in the meeting recorder (e.g., Fathom: `search_meetings` / `scan_meeting_summaries` with the client and module name, recorded_by "anyone").
  - Read the **full transcript** of every relevant session (`get_meeting_transcript`).
  - If the user names a meeting, a file or notes, use that instead.
  - Never write test cases from summaries or memory.
- **Later meetings override earlier ones.**
  - When asked to update "as per the last meeting", read the newest review / weekly / UAT meeting for that client and apply what was decided: rewrite tests whose logic changed and add tests for new behaviour.
  - Turn a removed feature into a short **regression check** ("confirm X no longer appears").
- **Only test what was shown or agreed.**
  - Do not introduce features the client was not trained on, and leave out items deferred to after go-live.
  - If you add a standard step that was not demoed, say so in the reply.
- **Always include, for each module:**
  - Creation of the master data the module uses.
  - Creating each document **from scratch** as well as from its upstream document.
  - The validations shown (blocked submits, warnings, mandatory serial/batch, etc.).
  - Prints, list-view filters/columns and reports that were demoed.
- **Customised fields:** if an MCP connection to the client's site exists, check them against the live schema (custom Select options, naming series, custom buttons).
- **Use the client's own terms** (warehouse names, item groups, roles, people) as said in the meetings.
- **"Simple / important only"** means fewer tests, not vaguer tests.
- **Project context:** if the session has project docs (requirements document, latest context), read them for terms and scope.

## 2. Structure

Sheets, in order:
1. **Cover**: brand bar with the UnifyXperts logo, the title "UAT Sign-Off Checklist" with the client logo on the right, the subtitle "<Module> | User Acceptance Testing", and the tagline "Frappe-Certified ERPNext Implementation Partner". Then an info table (Client, Module scope, UAT Version, Prepared By = UnifyXperts, Date Prepared, UAT Start/End TBD, Final Sign-Off By TBD, Sign-Off Date), Instructions, and the Status Legend.
2. **One tab per document/area.** Each DocType gets its own tab (e.g., Purchase Receipt, Pick List, Packing Slip and Delivery Note are separate tabs, never combined). Master Data gets its own tab when there are more than a few master records. Reports can be a tab.
3. **Sign-Off**: a summary table (Total TCs / Pass / Fail / Blocked / Pass % per tab plus TOTAL, live formulas), the Formal Sign-Off table (Role, Name, Signature/Initials, Date, Comments) with roles relevant to the module (Key User – <area>, Project Champion (<Client>), Project Manager (UnifyXperts)), and the closing confirmation paragraph.

Test sheet columns (fixed): Functional Area · Test Case ID · Test Case Objective · Pre-requisites · Test Steps · Expected Result · Priority · Status · Actual Results / Comments · Tested By · Date Checked.

- Test IDs: a 2–3 letter prefix per tab plus 3 digits (e.g., MD-001, PO-001, DN-001). Renumber after inserting rows.
- Steps are numbered lines separated by `\n`.
- Priority is High / Medium / Low. High = core flow or a go-live blocker.
- Status starts as "Not Tested".
- The Module scope on the Cover lists the tabs.
- Several modules can share one workbook (one tab per document); Sign-Off rolls them all up.

## 3. Design (do not change)

- Font **Inter** everywhere (`apt-get install -y fonts-inter` for previews). No gridlines.
- Palette: navy `#16223D` (bars, titles), Frappe blue `#2490EF` (accent lines, Instructions / Formal Sign-Off bars, tagline), ink `#1F272E`, slate `#5A6472`, hairline `#E3E6EA`, zebra band `#F7F9FB`.
- Priority chips: High `#FCE8E6`/`#B3261E`, Medium `#FFF4DE`/`#8A5A00`, Low `#E6F4EA`/`#1E7B34`. Not Tested `#F1F3F4`/`#5A6472`. The legend reuses them (Pass = Low colours, Fail = High, Blocked = Medium).
- Test sheets: a navy title bar (row 1) with the white UnifyXperts logo at the right, a 4px blue line (row 2), white headers with a blue underline (row 3), zebra rows with hairline bottom borders, panes frozen at A4, landscape, fit to width, print titles rows 1–3.
- Logos (always real images, never a text wordmark):
  - `ux_white.png`: the UnifyXperts logo with its dark text recoloured to white, for navy bars.
  - `client.png`: the client's logo with a transparent background, on the Cover title row.

## 4. Getting the logos

Look for logos in this order. Do not invent or redraw one.

1. **Images the user attached.**
2. **A UnifyXperts-prepared document for the client** (requirements document, proposal, earlier deliverable) in the project files. These usually carry both logos in the page header.
   - List the images with `pdfimages -list <file.pdf>`, extract page 1 with `pdfimages -png -f 1 -l 1 <file.pdf> <dir>/raw`, then look at each image.
   - An image followed by an `smask` entry has its transparency in that mask; pass the mask as the 4th argument.
   - For .docx, unzip and look in `word/media/`.
3. **The client's or UnifyXperts' website**, if fetchable.
4. Otherwise, ask the user for the logo file before building.

Then:
```
python3 make_logos.py ux <unifyxperts_logo.png> <logos_dir> [mask.png]
python3 make_logos.py client <client_logo.png> <logos_dir>
```
Check `ux_white.png` on a navy background and `client.png` on white before building. Reuse the same `logos_dir` for every checklist of that client.

## 5. Build

1. Gather the content (section 1) before writing any code.
2. Prepare the logos (section 4).
3. Write the rows as Python lists of `(area, id, objective, prereq, steps, expected, priority)` and call `build()` from `uat_build.py`.
4. QA: convert with `soffice --headless --convert-to pdf`, render the pages with `pdf2image`, and look at them.
   - Check: no clipped text, logos not overlapping the subtitle, correct Sign-Off totals.
   - Fix anything you find and rebuild.
5. Save to `/mnt/user-data/outputs/<Module> - UAT Checklist - <Client>.xlsx` (or where the user asks) and send it with `SendUserFile`.
6. Reply briefly:
   - Sources used.
   - Tabs with counts.
   - Anything added that was not trained.
   - Anything that must be live on staging before testing.

When updating an existing checklist, rebuild it from the script rather than patching cells, and keep IDs stable where tests did not change. Apply design changes to all of that client's checklists so they stay consistent.

## 6. Cover email

When asked to draft the email that sends the checklist, keep it short:
- Say the checklist is attached and based on the recent training.
- Add: "If you come across any bugs or issues while testing, feel free to let us know. We will fix them on priority before go-live."
- Address it to the client contact from the meetings and sign off with the user's name.
- No feature lists.

## make_logos.py

```python
"""Prepare the two logos the builder needs.
Usage:
  python3 make_logos.py ux <unifyxperts_logo.png> <out_dir> [alpha_mask.png]
  python3 make_logos.py client <client_logo.png|jpg|svg-rendered png> <out_dir>
Writes <out_dir>/ux_white.png (dark text recoloured white, for navy bars)
and <out_dir>/client.png (near-white background made transparent, trimmed)."""
import os, sys
from PIL import Image


def prepare_ux(src, out_dir, mask=None):
    img = Image.open(src).convert("RGBA")
    if mask:
        img.putalpha(Image.open(mask).convert("L"))
    px = img.load()
    for y in range(img.height):
        for x in range(img.width):
            r, g, b, a = px[x, y]
            if a and max(r, g, b) < 120:
                px[x, y] = (255, 255, 255, a)
            elif a and min(r, g, b) > 235:
                px[x, y] = (255, 255, 255, 0)
    img.crop(img.getbbox()).save(f"{out_dir}/ux_white.png")


def prepare_client(src, out_dir):
    img = Image.open(src).convert("RGBA")
    px = img.load()
    for y in range(img.height):
        for x in range(img.width):
            if min(px[x, y][:3]) > 235:
                px[x, y] = (255, 255, 255, 0)
    img.crop(img.getbbox()).save(f"{out_dir}/client.png")


if __name__ == "__main__":
    kind, src, out = sys.argv[1], sys.argv[2], sys.argv[3]
    os.makedirs(out, exist_ok=True)
    if kind == "ux":
        prepare_ux(src, out, sys.argv[4] if len(sys.argv) > 4 else None)
    else:
        prepare_client(src, out)
    print(kind, "->", out)
```

## uat_build.py

```python
"""UnifyXperts UAT checklist builder. Usage:
    from uat_build import build
    build(out_path, spec, logos_dir)
spec = {"client": "<Client>", "module": "<Module>", "scope": "...", "version": "1.0",
        "date": datetime, "instructions": [...], "sheets": [(tab_name, rows), ...],
        "roles": [...], "signoff_text": "<module> module"}
row = (functional_area, test_id, objective, prerequisites, steps, expected, "High"|"Medium"|"Low")
"""
import datetime
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side
from openpyxl.utils import get_column_letter, column_index_from_string
from openpyxl.worksheet.page import PageMargins
from openpyxl.drawing.image import Image
from openpyxl.drawing.spreadsheet_drawing import OneCellAnchor, AnchorMarker
from openpyxl.drawing.xdr import XDRPositiveSize2D

NAVY, BLUE, INK, SLATE, LINE, BAND, WHITE = "FF16223D", "FF2490EF", "FF1F272E", "FF5A6472", "FFE3E6EA", "FFF7F9FB", "FFFFFFFF"
PRIO = {"High": ("FFFCE8E6", "FFB3261E"), "Medium": ("FFFFF4DE", "FF8A5A00"), "Low": ("FFE6F4EA", "FF1E7B34")}
NOT_TESTED = ("FFF1F3F4", "FF5A6472")
FONT = "Inter"
HAIR = Border(bottom=Side(style="thin", color=LINE))
ACCENT = Border(bottom=Side(style="medium", color=BLUE))
NONE = Border()
EMU = 9525
WIDTHS = {"A": 18, "B": 11, "C": 30, "D": 24, "E": 44, "F": 42, "G": 11, "H": 13, "I": 28, "J": 16, "K": 14}
HEADERS = ["Functional Area", "Test Case ID", "Test Case Objective", "Pre-requisites", "Test Steps",
           "Expected Result", "Priority", "Status", "Actual Results / Comments", "Tested By", "Date Checked"]


def build(out_path, spec, logos_dir):
    wb = Workbook()
    wb.remove(wb.active)
    ux, client = f"{logos_dir}/ux_white.png", f"{logos_dir}/client.png"
    _cover(wb, spec, ux, client)
    for name, rows in spec["sheets"]:
        _test_sheet(wb, name, f"UAT Checklist – {name}", rows, ux)
    _signoff(wb, [n for n, _ in spec["sheets"]], spec["roles"], spec["signoff_text"], ux)
    wb.save(out_path)
    return sum(len(r) for _, r in spec["sheets"])


def _fill(color):
    return PatternFill("solid", fgColor=color)


def _put(ws, ref, value=None, size=10, bold=False, color=INK, bg=None, h="left", border=HAIR, italic=False, indent=0):
    cell = ws[ref]
    if value is not None:
        cell.value = value
    cell.font = Font(name=FONT, size=size, bold=bold, color=color, italic=italic)
    if bg:
        cell.fill = _fill(bg)
    cell.alignment = Alignment(horizontal=h, vertical="center", wrap_text=True, indent=indent)
    cell.border = border
    return cell


def _page(ws, orientation, margin, title_rows=None):
    ws.page_setup.orientation = orientation
    ws.page_setup.fitToWidth, ws.page_setup.fitToHeight = 1, 0
    ws.sheet_properties.pageSetUpPr.fitToPage = True
    ws.page_margins = PageMargins(left=margin, right=margin, top=margin, bottom=margin)
    if title_rows:
        ws.print_title_rows = title_rows


def _brand_bar(ws, title, cols, size):
    ws.row_dimensions[1].height, ws.row_dimensions[2].height, ws.row_dimensions[3].height = 6, 50, 3
    for col in range(1, cols + 1):
        ws.cell(1, col).fill = _fill(BLUE)
        ws.cell(3, col).fill = _fill(BLUE)
    ws.merge_cells(f"A2:{get_column_letter(cols)}2")
    _put(ws, "A2", title, size, True, WHITE, NAVY, border=NONE, indent=1)


def _col_px(ws, letter):
    return int((ws.column_dimensions[letter].width or 8.43) * 7 + 5)


def _row_px(ws, row):
    return int((ws.row_dimensions[row].height or 15) * 96 / 72)


def _image(ws, path, col, row, height, x_off=0, y_off=0):
    img = Image(path)
    width = int(height * img.width / img.height)
    marker = AnchorMarker(col=column_index_from_string(col) - 1, colOff=x_off * EMU, row=row - 1, rowOff=y_off * EMU)
    img.anchor = OneCellAnchor(_from=marker, ext=XDRPositiveSize2D(width * EMU, height * EMU))
    ws.add_image(img)


def _right_aligned(ws, path, last_col, row, height, pad=16):
    img = Image(path)
    width = int(height * img.width / img.height)
    target = sum(_col_px(ws, get_column_letter(i)) for i in range(1, column_index_from_string(last_col) + 1)) - pad - width
    x = 0
    for i in range(1, column_index_from_string(last_col) + 1):
        cw = _col_px(ws, get_column_letter(i))
        if x + cw > target:
            return _image(ws, path, get_column_letter(i), row, height, target - x, (_row_px(ws, row) - height) // 2)
        x += cw


def _cover(wb, spec, ux, client):
    ws = wb.create_sheet("Cover")
    ws.sheet_view.showGridLines = False
    for col, w in zip("ABCDEFGH", [3, 30, 46, 4, 4, 4, 4, 4]):
        ws.column_dimensions[col].width = w
    _brand_bar(ws, None, 8, 20)
    _image(ws, ux, "A", 2, 38, 14, (_row_px(ws, 2) - 38) // 2)
    ws.merge_cells("B5:G5")
    _put(ws, "B5", "UAT Sign-Off Checklist", 18, True, NAVY, border=NONE)
    ws.row_dimensions[5].height = 46
    _right_aligned(ws, client, "G", 5, 50, pad=4)
    ws.merge_cells("B6:G6")
    _put(ws, "B6", f"{spec['module']}  |  User Acceptance Testing", 11, color=SLATE, border=NONE)
    ws.merge_cells("B7:G7")
    _put(ws, "B7", "Frappe-Certified ERPNext Implementation Partner", 9, color=BLUE, border=NONE, italic=True)
    info = [("Client / Company:", spec["client"]), ("Module:", spec["scope"]), ("UAT Version:", spec["version"]),
            ("Prepared By:", "UnifyXperts"), ("Date Prepared:", spec["date"]), ("UAT Start Date:", "TBD"),
            ("UAT End Date:", "TBD"), ("Final Sign-Off By:", "TBD"), ("Sign-Off Date:", None)]
    row = 9
    for label, value in info:
        _put(ws, f"B{row}", label, bold=True, color=NAVY)
        cell = _put(ws, f"C{row}", value)
        if isinstance(value, datetime.datetime):
            cell.number_format = "mmmm d, yyyy"
        ws.row_dimensions[row].height = 22 if len(str(value or "")) < 45 else 32
        row += 1
    row += 1
    ws.merge_cells(f"B{row}:G{row}")
    _put(ws, f"B{row}", "Instructions", 11, True, WHITE, BLUE, border=NONE)
    for i, text in enumerate(spec["instructions"]):
        row += 1
        ws.merge_cells(f"B{row}:G{row}")
        _put(ws, f"B{row}", f"{i + 1}.  {text}", bg=BAND if i % 2 == 0 else WHITE)
        ws.row_dimensions[row].height = 20
    row += 2
    ws.merge_cells(f"B{row}:G{row}")
    _put(ws, f"B{row}", "Status Legend", 11, True, WHITE, NAVY, border=NONE)
    legend = [("Pass", "Test case executed successfully — expected result matched actual result.", PRIO["Low"]),
              ("Fail", "Test case failed — actual result did not match expected result.", PRIO["High"]),
              ("Blocked", "Test case could not be executed due to a dependency or blocker.", PRIO["Medium"]),
              ("Not Tested", "Test case not yet executed.", NOT_TESTED)]
    for tag, desc, (bg, fc) in legend:
        row += 1
        _put(ws, f"B{row}", tag, bold=True, color=fc, bg=bg, h="center")
        ws.merge_cells(f"C{row}:G{row}")
        _put(ws, f"C{row}", desc, color=SLATE)
        ws.row_dimensions[row].height = 26
    _page(ws, "portrait", 0.4)


def _lines(text, width):
    per_line = max(8, int(width * 1.7))
    return sum(max(1, -(-len(part) // per_line)) for part in text.split("\n"))


def _test_sheet(wb, name, title, rows, ux):
    ws = wb.create_sheet(name)
    ws.sheet_view.showGridLines = False
    for col, w in WIDTHS.items():
        ws.column_dimensions[col].width = w
    ws.row_dimensions[1].height = 34
    ws.merge_cells("A1:K1")
    for col in range(1, 12):
        ws.cell(1, col).fill = _fill(NAVY)
    _put(ws, "A1", title, 15, True, WHITE, NAVY, border=NONE, indent=1)
    ws.row_dimensions[2].height = 4
    for col in range(1, 12):
        ws.cell(2, col).fill = _fill(BLUE)
    ws.row_dimensions[3].height = 28
    for i, header in enumerate(HEADERS):
        _put(ws, f"{get_column_letter(i + 1)}3", header, bold=True, color=NAVY, bg=WHITE, h="center", border=ACCENT)
    for n, (area, tid, objective, prereq, steps, expected, priority) in enumerate(rows):
        r, bg = 4 + n, BAND if n % 2 == 0 else WHITE
        _put(ws, f"A{r}", area, 9.5, True, SLATE, bg)
        _put(ws, f"B{r}", tid, 9.5, True, NAVY, bg, "center")
        for col, value in zip("CDEF", (objective, prereq, steps, expected)):
            _put(ws, f"{col}{r}", value, 9.5, bg=bg)
        pbg, pfc = PRIO[priority]
        _put(ws, f"G{r}", priority, 9.5, True, pfc, pbg, "center")
        _put(ws, f"H{r}", "Not Tested", 9.5, color=NOT_TESTED[1], bg=NOT_TESTED[0], h="center")
        _put(ws, f"I{r}", None, 9.5, bg=bg)
        for col in "JK":
            _put(ws, f"{col}{r}", None, 9.5, bg=bg, h="center")
        tallest = max(_lines(objective, WIDTHS["C"]), _lines(prereq, WIDTHS["D"]),
                      _lines(steps, WIDTHS["E"]), _lines(expected, WIDTHS["F"]))
        ws.row_dimensions[r].height = max(46, min(240, 16 * tallest + 22))
    ws.freeze_panes = "A4"
    _right_aligned(ws, ux, "K", 1, 24)
    _page(ws, "landscape", 0.3, "1:3")


def _signoff(wb, modules, roles, module_text, ux):
    ws = wb.create_sheet("Sign-Off")
    ws.sheet_view.showGridLines = False
    for col, w in zip("ABCDEFGH", [3, 34, 14, 12, 12, 30, 11, 4]):
        ws.column_dimensions[col].width = w
    _brand_bar(ws, "UAT Sign-Off Summary", 7, 16)
    _right_aligned(ws, ux, "G", 2, 30)
    hr = 5
    for col, text in zip("BCDEFG", ["Module / Sheet", "Total TCs", "Pass", "Fail", "Blocked", "Pass %"]):
        _put(ws, f"{col}{hr}", text, bold=True, color=WHITE, bg=NAVY, h="center", border=NONE)
    for i, sheet in enumerate(modules):
        r, bg = hr + 1 + i, BAND if i % 2 == 0 else WHITE
        _put(ws, f"B{r}", sheet, bold=True, color=NAVY, bg=bg)
        _put(ws, f"C{r}", f"=COUNTA('{sheet}'!B4:B1048576)", bg=bg, h="center")
        for col, status in zip("DEF", ["Pass", "Fail", "Blocked"]):
            _put(ws, f"{col}{r}", f"=COUNTIF('{sheet}'!H4:H1048576,\"{status}\")", bg=bg, h="center")
        _put(ws, f"G{r}", f"=IF(C{r}=0,0,D{r}/C{r})", bg=bg, h="center").number_format = "0%"
    t = hr + 1 + len(modules)
    _put(ws, f"B{t}", "TOTAL", bold=True, color=WHITE, bg=NAVY, border=NONE)
    for col in "CDEF":
        _put(ws, f"{col}{t}", f"=SUM({col}{hr + 1}:{col}{t - 1})", bold=True, color=WHITE, bg=NAVY, h="center", border=NONE)
    _put(ws, f"G{t}", f"=IF(C{t}=0,0,D{t}/C{t})", bold=True, color=WHITE, bg=NAVY, h="center", border=NONE).number_format = "0%"
    s = t + 2
    ws.merge_cells(f"B{s}:F{s}")
    _put(ws, f"B{s}", "Formal Sign-Off", 11, True, WHITE, BLUE, "center", NONE)
    for col, text in zip("BCDEF", ["Role", "Name", "Signature / Initials", "Date", "Comments"]):
        _put(ws, f"{col}{s + 1}", text, bold=True, color=WHITE, bg=NAVY, h="center", border=NONE)
    ws.row_dimensions[s + 1].height = 28
    for i, role in enumerate(roles):
        r, bg = s + 2 + i, BAND if i % 2 == 0 else WHITE
        _put(ws, f"B{r}", role, bold=True, color=NAVY, bg=bg)
        for col in "CDEF":
            _put(ws, f"{col}{r}", None, bg=bg)
        ws.row_dimensions[r].height = 30 if len(role) > 30 else 22
    c = s + 2 + len(roles) + 1
    ws.merge_cells(f"B{c}:F{c}")
    _put(ws, f"B{c}", ("By signing above, the authorised representatives confirm that User Acceptance Testing for the "
                      f"ERPNext {module_text} has been completed, all critical test cases have passed, outstanding "
                      "defects (if any) have been documented, and the module is accepted for go-live."), color=SLATE, bg=BAND)
    ws.row_dimensions[c].height = 58
    _page(ws, "landscape", 0.4)
```

## Example call

```python
import datetime, sys
sys.path.insert(0, "<dir with uat_build.py>")
from uat_build import build
spec = {
    "client": "<Client>",
    "module": "<Module>",
    "scope": "<Module> (<Tab 1>, <Tab 2>, ...)",
    "version": "1.0",
    "date": datetime.datetime.now(),
    "instructions": [
        "Complete every test case in each sheet.",
        "For each test, record the actual result and mark Status: Pass / Fail / Blocked.",
        "If a test Fails, note the issue in Comments.",
        "Final sign-off requires all High priority test cases to Pass.",
        "Return the completed file to the Project Manager for consolidation.",
    ],
    "sheets": [("Master Data", MASTER_ROWS), ("<Document>", DOC_ROWS)],
    "roles": ["Key User – <Area>", "Project Champion (<Client>)", "Project Manager (UnifyXperts)"],
    "signoff_text": "<Module> module",
}
build("/mnt/user-data/outputs/<Module> - UAT Checklist - <Client>.xlsx", spec, "<logos_dir>")
```
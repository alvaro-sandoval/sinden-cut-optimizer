<p align="center">
  <img src="assets/icon.png" alt="SINDEN Cut Optimizer" width="88" height="88" />
</p>

<h1 align="center">SINDEN Cut Optimizer</h1>

<p align="center">
  <strong>Free Windows desktop application for 2D guillotine rectangular cut optimization.</strong><br />
  100% Offline · No Account Required · No Subscriptions · 6 Languages (EN, ES, PT, FR, DE, IT)
</p>

<p align="center">
  <a href="https://github.com/alvaro-sandoval/sinden-cut-optimizer/releases/latest"><strong>⬇️ Download v1.9.3 for Windows (.exe / .msi)</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/MANUAL.md"><strong>📖 User Manual</strong></a>
</p>

---

![SINDEN Cut Optimizer main interface in English](screenshots/08-interfaz-ingles.png)

## Why I built and shared this

I have benefited enormously from free software on the internet over the years. **SINDEN Cut Optimizer** is my way of giving back: a fast, practical, workshop-ready 2D cutting optimizer for woodworking, melamine, MDF, plywood, glass, acrylic, and sheet metal — **completely free for personal and commercial use**, with no sign-ups or artificial limits.

> **About this repository:** this repository distributes the **official Windows installers** and user documentation. The source code remains private.

---

## ⬇️ Download & Installation (Windows 10 / 11 — 64-bit)

Go to [**Releases (latest version)**](https://github.com/alvaro-sandoval/sinden-cut-optimizer/releases/latest) and download the installer you prefer:

| File | Best for | Approx. size |
|---|---|---:|
| **`SINDEN Cut Optimizer_1.9.3_x64-setup.exe`** | Most users (fast standard Windows installer) | ~4.7 MB |
| **`SINDEN Cut Optimizer_1.9.3_x64_en-US.msi`** | Enterprise / MSI Windows deployments | ~6.5 MB |

### System Requirements
- **OS:** Windows 10 or Windows 11 (64-bit).
- **Internet:** Not required — runs 100% locally offline.
- **Privacy:** No login, no telemetry, and your projects never leave your computer.

> **Windows SmartScreen notice:** because this is an independent free application without a paid commercial code-signing certificate, Windows may display *"Windows protected your PC"* the first time you run the installer. Click **"More info"** → **"Run anyway"** to install. **SHA-256 checksums** are published with every release so you can verify file integrity.

### 🆕 What's new in v1.9.3
- **Start Menu shortcut fix on in-app updates:** when updating from inside the app (*Check for updates*), the installer now ensures the **SINDEN Cut Optimizer** Start Menu shortcut is always created.
- **How to update:** *Menu (⋮) → About → Check for updates*. Save your project before installing.

### What's new in v1.9.2 (previous)
- **English default installed name:** the app now installs on Windows as **SINDEN Cut Optimizer** (in the Start Menu and in both `.exe` and `.msi` installers). When upgrading from an older version installed under the Spanish name, the previous entry is replaced automatically without losing your settings or projects.
- **How to update:** *Menu (⋮) → About → Check for updates*. Save your project before installing.

### What's new in v1.9.1 (previous)
- **Wider & maximizable User Manual:** fixed the built-in User Manual window width (now opens wide with no horizontal scrollbar) and added a **Maximize / Restore** button right next to `×` (also works by double-clicking the manual header).
- **How to update:** *Menu (⋮) → About → Check for updates*. Save your project before installing.

![Built-in User Manual in dark mode](screenshots/11-manual-usuario.png)

### What's new in v1.9.0 (previous)
- **6 full languages (English default on fresh installs):** now available in **English, Spanish, Portuguese, French, German, and Italian**, translated with natural woodworking terminology (plus automatic Excel/CSV header recognition across all 6 languages). Existing users keep their saved language preference.
- **Inches (`in`) with fraction input:** alongside `mm` and `cm`, you can now work in decimal inches (`24.5`) or type fractions (`24 1/2`, `24-1/2`, `3/8`, `5/16"`), with areas in `in²` and square feet (`ft²`) equivalents. Your selected unit is now remembered across restarts.
- **Built-in & GitHub User Manual (all 6 languages):** new **`?`** button in the top bar (also in Menu `⋮` and via **`F1`**) opens a minimalist 100% offline manual with instant search, light/dark themes, button icon miniatures, and visual area schematics. Also available online in [`docs/MANUAL.md`](docs/MANUAL.md) ([Español](docs/MANUAL.es.md) · [Português](docs/MANUAL.pt.md) · [Français](docs/MANUAL.fr.md) · [Deutsch](docs/MANUAL.de.md) · [Italiano](docs/MANUAL.it.md)).
- **Polite reminder every 100 launches:** every 100 uses, a short window invites you to support the project with a voluntary PayPal donation (never blocks your work or opens your browser automatically).
- **How to update:** from v1.7.0 use *Menu (⋮) → About → Check for updates*. Save your project before installing.

### What's new in v1.8.1 (previous)
- **Easier donations:** the *Donate with PayPal* button now opens a donation page that lets you give **with a debit or credit card**, without using a PayPal account.

### What's new in v1.8.0 (previous)
- **Support the project:** a new option at the bottom of the *Menu (⋮)* (plus a link in *About*) to make a **voluntary donation** via PayPal. The app stays free and complete; no pop-ups or reminders. Payment happens in your browser: the app handles no payment data.
- **How to update:** from v1.7.0 use *Menu (⋮) → About → Check for updates*. Save your project before installing.

!["Support the project" window](screenshots/10-support-the-project.png)

### What's new in v1.7.0 (previous)
- **Updates from within the app:** *Menu (⋮) → About* now has a **"Check for updates"** button. If a new version exists, it downloads it, installs it and restarts the app; no more carrying installers between computers. Updates are **signed** and downloaded only from this repository.
- **Privacy unchanged:** the app only contacts the internet when you press the button; it never checks for updates on its own. Everything else still works 100% offline.
- **Important:** v1.7.0 is the first version with this feature, so you must install it **manually once**; from then on you can update with the button. Save your project before installing (the app closes).

### What's new in v1.6.0 (previous)
- **Part placement (replaces "Cut orientation"):** a new option in *Settings → Optimization* to leave the offcut as **one large, reusable piece** instead of scattered across many fragments. You can choose:
  - **Automatic:** no preference (the usual behavior).
  - **Pack against the long side:** parts are packed against one long side of the sheet and the offcut is left as a **strip along the length**, against the other long side.
  - **Pack against the short side:** parts are packed against one short side and the offcut is left as one **large block** against the other short side (edge to edge if possible).
- It is defined by the **physical sides of the sheet**, not by how you see it on screen, so it does not depend on the *Rotate view* button. **It never uses more sheets than Automatic mode:** it only rearranges the sheet with the most offcut (normally the last one), and sheets with the same layout are still stacked with `×N`. Designed mainly for single-sheet jobs; it usually adds only fractions of a second.
- **More compact offcuts on small jobs** (includes the v1.5.2 changes, which were not released separately): with 40 parts or fewer, the app also tries its own engine and uses it when it needs less sheet area or leaves the offcut more consolidated.
- **Edge-trimming fix:** in some cases the cut reordering could move parts into the trimmed edge strip; edge trimming is now always respected.

### What's new in v1.5.1
- **PDF export fix:** when choosing 4 or 6 sheets per page and there are fewer sheets than slots, the grid is now laid out correctly on the page instead of leaving empty gaps or misplaced sheets. Sheets on the same page are also kept aligned when one of them shows the ×N repeat badge.

### What's new in v1.5.0 (previous)
- **Import prompt (Merge or Replace):** when the target table (*Parts* or *Sheets*) already contains rows, the app now asks whether to **Merge** the imported data with existing rows or **Replace** the entire table (always reversible with `Ctrl+Z`).
- **Visual guide for "Cut orientation"** (in v1.6.0 this option became *Part placement*): hovering over *Optimal*, *Horizontal first*, or *Vertical first* in Settings displays a schematic diagram showing how strips are cut and where leftovers tend to stay.
- **Confirmation before clearing tables:** clicking the trash button on *Parts* or *Sheets* now asks for confirmation showing how many rows will be deleted, while remaining undoable with `Ctrl+Z`.

---

## ✨ Key Features

### 1. Fast Local Multi-Core Optimization Engine
- Runs natively on your PC using multiple CPU cores (configurable in **Settings → Performance**), with a live progress bar and instant **Cancel** button.
- Evaluates multiple part orderings in parallel so the layout quality does not depend on how rows are ordered in your table.
- Consolidates leftover material into **large, reusable offcuts** instead of slicing them into unusable strips.
- Built for real workshop constraints:
  - **Cut width (kerf)** for saw blade thickness.
  - **Independent edge trimming** on all 4 sides (top, bottom, left, right).
  - **Minimum offcut size** (separates reusable offcuts from narrow waste in the summary).
  - **Optimization priority** (*Least waste* or *Fewer cuts*) and **Part placement** (*Automatic*, *Pack against the long side*, or *Pack against the short side*).
  - **Fit on one sheet** option to test single-sheet layouts.

### 2. Clean, Fast Data Entry & Live Validation
- **Resizable 3-column workspace:** drag the dividers between *Inputs*, *Diagram*, and *Summary* (double-click to reset); layout widths are remembered across sessions.
- **Single-line table rows** for *Parts* and *Sheets*: narrowing the panel cleanly hides secondary columns without losing data, and hidden fields stay editable from each row.
- **Up/down steppers** for Quantity and Priority, drag-and-drop row reordering, enable/disable checkboxes without deleting rows, and clear-table button with confirmation dialog (undoable with `Ctrl+Z`).
- **Optional per-project fields:**
  - **Part labels** (e.g. *Door*, *Side Panel*, *Shelf*).
  - **Materials** (matches parts to stock sheets by material and displays the material right next to each sheet title).
  - **Edge banding** (mark which of the 4 edges require banding).
  - **Grain direction** (*Free*, *Length*, *Width*).
  - **Per-part priority** (optional, `1` to `99`, where `1` is highest priority).
- **Live pre-calculation validation:** instant warning icons if a part won't fit, lacks a matching material sheet, or has invalid dimensions.
- **Post-calculation status indicators:** color-coded + accessible rows in **green** (all placed), **amber** (partially placed, e.g. `35/40`), or **red** (none placed), plus an interactive Summary alert that jumps directly to any unplaced part.
- **Millimeters, centimeters & inches (`mm` / `cm` / `in`)** with lossless conversion, fraction input in inches (`24 1/2`, `3/8`), remembered unit preference, and **no forced rounding** on editable input fields.
- **Undo & Redo** up to 100 steps (`Ctrl+Z` / `Ctrl+Y`).

### 3. Layout Locks & Step-by-Step Guided Cut Sequence

![Guided cut sequence and layout locks](screenshots/02-secuencia-guiada-y-candados.png)

- **Lock favorite layouts:** click the **lock** icon on any sheet layout you want to keep, then click **Recalculate (N unlocked)** to re-optimize only the remaining parts and sheets. If locking a sheet costs extra sheets or material, the app notifies you how much you could save without locks.
- **Stack identical sheets (`×N`):** identical layouts are shown once with a **`×N`** badge in the top-right corner, while summary totals and printed labels still count every physical sheet and part.
- **Guided cut sequence:** numbered table (`#`, `Part`, `Cut`, `Result`) synced directly with the diagram. Click **Start** to step through cuts one by one (*Previous* / *Next*) with the active cut highlighted directly on the sheet.
- **Detailed area breakdown:** shows part area, reusable offcuts, narrow waste, blade kerf & trim loss (in `mm²`/`cm²`/`in²` and `m²` or `ft²`), total cuts, and total cut length.

### 4. Interactive Viewer, Dark Mode & Readable Rotated View

![Dark mode and 90-degree rotated view with horizontal readable labels](screenshots/03-modo-oscuro-y-rotar.png)

- **View all sheets at once** or fit full width with **Justify**; zoom all sheets together with `Ctrl + wheel` and scroll vertically with the mouse wheel.
- **Rotate view (90° / 180° / 270°):** rotate sheets to match your panel saw while keeping **all labels and dimensions horizontal and easy to read**.
- **Light, Dark, and System themes** (follows Windows appearance).
- **4 color palettes** (*Standard*, *Soft*, *High Contrast*, *Monochrome*), adjustable label font size, and toggles for dimensions/labels.
- **Instant multi-language UI:** switch between 6 full languages (English, Spanish, Portuguese, French, German, and Italian) in one click, plus a built-in searchable **User Manual** (`?` or `F1`).

### 5. Workshop-Ready Exports (PDF, PNG, SVG & Excel)

![Export modal with live preview](screenshots/04-exportar-reportes.png)

- **Customizable vector PDF reports:** summary page, one page per layout or **2, 4, or 6 sheets per page**, automatic/landscape/portrait orientation, top or centered alignment, numbered cut tables, custom header/notes, and **company logo** (PNG/JPG).
- **PNG images** (1600 px or high-res 2400 px) and **vector SVG** on a clean white background with live preview.
- **Excel workbooks (`.xlsx`)** with up to 3 editable sheets: *Summary*, *Parts & Sheets*, and *Cut Sequence & Offcuts*.
- **Open `.json` project files** to save and reload projects anytime.

### 6. Printable QR Code Part Labels with 100% Calibration Sheet

![Printable QR code adhesive labels modal](screenshots/05-etiquetas-qr.png)

- Generate adhesive label sheets as **PDF** or **PNG images**, each with a **QR code** encoding part ID, label, dimensions, sheet, material, edge banding, and optional work order.
- **7 standard Avery / commercial sheet presets** (A4 & Letter) plus full **Custom** grid measurements in mm.
- **Use partially-used label sheets:** click any slot on the interactive sheet preview to choose which label to start from.
- **Exact printer calibration:** horizontal/vertical X/Y offset in `mm` (supports negatives) plus a **100% Scale Test Page** with `100 mm` and `50 mm` physical rulers.

### 7. Import from Excel, CSV, or Direct Copy-Paste

![Import parts or sheets from CSV, Excel, or direct paste](screenshots/06-importar-excel-csv.png)

- Drop an **`.xlsx`**, **`.csv`**, or **`.tsv`** file, or simply **copy rows from Excel and paste them** directly into the app.
- Automatically detects separators, column headers in all 6 languages, and enables extra columns found in your data (labels, material, edge banding, grain, or priority).
- Live preview table with column mapping, clear **Merge or Replace** prompt when existing rows are present (undoable with `Ctrl+Z`), and row-by-row error reporting.

### 8. Flexible Optimization Settings

![Optimization settings window](screenshots/07-configuracion.png)

Configure units, dimension order (*Length × Width* or *Width × Length*), display decimals (without rounding user inputs), identical-sheet stacking, priority, part placement (with interactive schematic preview), minimum offcut size, 4-side edge trimming, and CPU core count.

---

## 📊 Performance: 100-Case Benchmark

To evaluate the optimization engine of **SINDEN v1.4.0**, we ran a suite of **100 varied test cases** (23 to 124 parts per project, `2400 × 1200 mm` stock sheets, `0 mm` kerf, *least waste* priority) using identical parameters against **CutList Optimizer PRO**:

| Metric | SINDEN v1.4.0 (local) | CutList Optimizer PRO (cloud) | SINDEN Wins | Ties | CutList PRO Wins | Overall Result |
|---|---:|---:|---:|---:|---:|---|
| **Sheet usage** (total / avg. %) | **754 sheets** (80.68%) | 770 sheets (79.37%) | 17 | 82 | 1 | **SINDEN (16 fewer sheets)** |
| **Number of cuts** (total / avg.) | 7,519 (75.2) | **7,343 (73.4)** | 41 | 11 | 48 | **CutList PRO (176 fewer cuts)** |
| **Response time** (avg. / median) | **923 ms** (678 ms) | 9,268 ms (9,258 ms) | 100 | 0 | 0 | **SINDEN (10.0× faster)** |

*Notes:* Both tools placed 100% of parts across all 100 cases. SINDEN ran locally on Windows using 8 logical cores; CutList Optimizer PRO runs in the cloud and includes network latency. Measured on cases without grain direction or per-part priorities; when per-part priorities are enabled, SINDEN uses its built-in priority engine to enforce strict ordering.

---

## ♥ Support the project

SINDEN Cut Optimizer is free and will stay free. If it saves you material and time, you can support its development with a [**voluntary donation via PayPal**](https://www.paypal.com/donate/?hosted_button_id=9SQFTA57UALT6). Thank you!

---

## 📄 License & Credits

- **SINDEN Cut Optimizer** is released as **freeware**: you may download, install, and use it free of charge for both personal and commercial projects. Selling the installer or redistributing it as your own work is not permitted.
- The optimization engine incorporates [**PackingSolver**](https://github.com/fontanf/packingsolver) by **Florian Fontan**, licensed under the **MIT License** (the full license text is bundled inside the installer and available in [`LICENSE_PackingSolver.txt`](LICENSE_PackingSolver.txt)).
- Developed by SINDEN with the help of the AI assistants Claude (Anthropic) and Gemini (Google).

---

## 💬 Feedback & Bug Reports

Found a bug or have a suggestion? Feel free to open an [**Issue**](https://github.com/alvaro-sandoval/sinden-cut-optimizer/issues). The app includes an optional local diagnostic log under **Menu (⋮) → About → Export diagnostic log** that you can review before sharing to help troubleshoot any issue.

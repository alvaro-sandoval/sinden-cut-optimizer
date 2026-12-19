# SINDEN Cut Optimizer — User Manual

**Language:** **English** | [Español](./MANUAL.es.md) | [Português](./MANUAL.pt.md) | [Français](./MANUAL.fr.md) | [Deutsch](./MANUAL.de.md) | [Italiano](./MANUAL.it.md)

_Complete guide to every screen, button, checkbox, alert, and setting_

## Contents

- [1. Workspace & Quick Start](#primeros-pasos) — How the 3-column screen is organized, resizable dividers, units, and your first cut plan.
- [2. Top Bar & Main Menu](#barra-superior) — Every button in the header and every action inside the three-dot menu (⋮).
- [3. Parts & Sheets Tables](#tablas-entradas) — How to enter dimensions, checkboxes, reordering, hidden columns (+N), and row/table menus.
- [4. Cut Options Panel](#opciones-corte) — Saw blade kerf and all 6 project switches.
- [5. Alerts, Row Colors & Validation](#avisos-y-colores) — What every color, badge, warning triangle, and banner means — before and after calculating.
- [6. Cutting Diagram & Layout Padlocks](#visor-y-candados) — Zoom, pan, View all layouts, rotation, palettes, and locking favorite layouts before recalculating.
- [7. Summary & Guided Cut Sequence](#resumen-y-cortes) — Understanding efficiency metrics, leftover breakdown, and step-by-step guillotine cuts.
- [8. Settings Window](#configuracion) — Detailed reference for General, Optimization, and Performance tabs.
- [9. Import, Export & QR Part Labels](#importar-exportar-etiquetas) — Importing from Excel/CSV, generating workshop PDF/PNG/SVG/Excel reports, and printing calibrated QR stickers.
- [10. Keyboard Shortcuts, Privacy & Updates](#atajos-y-soporte) — Every keyboard shortcut, offline privacy guarantees, diagnostic logs, and checking for updates.

---

<a id="primeros-pasos"></a>
## 1. Workspace & Quick Start

_How the 3-column screen is organized, resizable dividers, units, and your first cut plan._

SINDEN Cut Optimizer calculates 2D guillotine cutting layouts for sheet materials (wood, MDF, melamine, acrylic, glass, metal) 100% offline on your computer. Every project is stored internally in millimeters (mm), while you can freely work in millimeters (mm), centimeters (cm), or inches (in).

> **Three-column workspace with adjustable dividers** — Left: Parts, Sheets, and Cut Options. Center: Interactive cutting diagram. Right: Summary metrics and Cut Sequence.

| Area | What it contains | How to adjust it |
| --- | --- | --- |
| Left column (Inputs) | Collapsible panels for Parts, Sheets, and Options. | Drag the vertical divider between Left and Center. Double-click the divider (or press Enter while focused) to reset. |
| Center column (Diagram) | Toolbar, scaled sheet layouts, dimensions, labels, leftovers, and active cut highlight. | Always keeps a minimum viewing width so the diagram never disappears. |
| Right column (Results) | Collapsible panels for Summary (Total / Settings tabs) and Cut Sequence. | Drag the vertical divider between Center and Right. Column widths are remembered automatically. |

- Quick start in 3 steps: (1) Enter your stock sheet sizes in Sheets, (2) Enter the pieces you need in Parts, (3) Click the green Calculate button in the top bar.
- Want to try the app right away? Click Load sample project in the empty center diagram to load a 40-part test case.
- Fresh installations open in English by default and start in mm. Both your language and your chosen unit (mm, cm, or in) are remembered next time you open the program.

> [!TIP]
> **Working in inches (in):** When inches are selected in Settings, you can type decimals (24.5 or 0.125) or fractions (24 1/2, 24-1/2, 3/8, 5/16"). Fractions are converted automatically on exit, and Summary areas switch to in² and ft².

---

<a id="barra-superior"></a>
## 2. Top Bar & Main Menu

_Every button in the header and every action inside the three-dot menu (⋮)._

> **Top toolbar layout** — Left: Project name and primary actions. Right: Undo/Redo, Language, Theme, Settings, Help (?), and Main Menu (⋮).

### Top bar buttons

| Control / Button | Description |
| --- | --- |
| **Calculate (green)** | Runs the optimizer from scratch using all active parts, active sheets, options, and settings. If padlocked layouts exist, it asks for confirmation before clearing locks. |
| **Recalculate (N free)** | Appears only when at least one sheet layout is locked with a padlock. Keeps locked layouts intact and re-optimizes only the remaining parts on free layouts. |
| **Save / Save as…** (`Ctrl+S / Ctrl+Shift+S`) | Saves the open .json project file (parts, sheets, cut options, optimization settings, and last calculation). A small dot next to the project name marks unsaved changes. Click the arrow for Save as… |
| **Undo** (`Ctrl+Z`) | Reverts the last project change (up to 100 steps), including cell edits, row reordering, imports, table clears, and New blank project. |
| **Redo** (`Ctrl+Y / Ctrl+Shift+Z`) | Re-applies an undone change. |
| **Language (EN / ES)** | Switches the entire interface, diagram labels, exports, and this manual live between installed languages. |
| **Theme (Light / Dark / System)** | Switches between Light mode, Dark mode, or following your Windows appearance automatically. |
| **Settings (gear)** | Opens the Settings modal (Units, Dimension order, Decimals, Optimization rules, Piece packing, Trim, and CPU cores). |
| **User Manual (?)** (`F1`) | Opens this built-in offline manual at any time. |
| **Main menu (⋮)** | Opens file, import/export, labels, diagnostics, update check, and support options. |

| Main menu (⋮) option | What it does |
| --- | --- |
| New blank project | Clears the current project to start fresh. Prompts if there are unsaved changes, and can still be undone with Ctrl+Z. |
| Load project (Ctrl+O) | Opens a saved SINDEN .json project file, restoring parts, sheets, options, optimization settings, and saved layout results (resets undo history). |
| Import… | Opens the Excel (.xlsx), CSV/TSV, and paste-from-Excel importer for Parts or Sheets. |
| Export… | Opens the Export modal to save PDF reports, PNG images, SVG vector graphics, or Excel (.xlsx) workbooks. |
| Print part labels | Opens the QR adhesive label generator (PDF sheets + 100% printer calibration test page). |
| User manual (F1) | Opens this built-in manual. |
| Report a problem | Exports a local diagnostic text file (recent actions and technical errors) to help troubleshoot issues. Nothing is sent over the internet automatically. |
| About | Shows the program version, license info, and the Check for updates button (connects to GitHub only when you click it). |
| ♥ Support the project | Opens a short appreciation window with a voluntary PayPal donation link (opens in your web browser). Every 100 program launches, a polite reminder invites you to support development without blocking your work. |

---

<a id="tablas-entradas"></a>
## 3. Parts & Sheets Tables

_How to enter dimensions, checkboxes, reordering, hidden columns (+N), and row/table menus._

Both Parts and Sheets work as fast spreadsheet-style tables. Press Enter to jump through cells smoothly; pressing Enter on the last row creates a new row automatically. The badge in each panel header shows the total active units (sum of quantities of checked, valid rows).

| Column / Control | Where | Function |
| --- | --- | --- |
| Header checkbox | Parts & Sheets | Checks or unchecks every row in the table at once. |
| Row checkbox | Parts & Sheets | Includes (checked) or temporarily excludes (unchecked) that row from calculations without deleting it. Unchecked rows never show result colors. |
| Length / Width | Parts & Sheets | Dimensions in the active unit (mm, cm, or in). Order can be changed to Width × Length in Settings. Accepts dot or comma decimals, plus fractions in inches. |
| Qty (Quantity) | Parts & Sheets | Integer count (minimum 1). Hover or focus to reveal up/down stepper arrows, or use keyboard Up/Down arrows. Mouse wheel is blocked so scrolling never alters numbers by accident. |
| Prio. (Priority) | Parts only (when enabled) | Integer from 1 to 99 where 1 is the HIGHEST priority (placed first on early sheets). Uses the same up/down stepper arrows. |
| Label | Parts only (when enabled) | Custom name (e.g. Side Left, Door A) shown inside the diagram, cut sequence, exports, and QR labels. |
| Material | Parts & Sheets (when enabled) | Material name with autocomplete from values already used in the project. Parts are placed ONLY on sheets with the exact same material. |
| Edges | Parts only (when enabled) | 4-side edge banding selector (Top, Right, Bottom, Left). Drawn as thick marks on the diagram, PDFs, and QR labels. |
| Grain | Parts only (when enabled) | Controls whether a part may be rotated 90°: Any (free rotation), Along length (horizontal grain), or Along width (vertical grain). |

### Table & row action buttons

| Control / Button | Description |
| --- | --- |
| **Add row (+)** | Adds a new blank row at the bottom of Parts or Sheets. |
| **Quick import** | Opens the Import modal directly targeting that table (Parts or Sheets). |
| **Clear table (trash)** | Removes all rows from the table after showing a confirmation dialog telling you how many rows will be deleted. Still reversible with Ctrl+Z. |
| **Drag handle** | Drag vertically to reorder rows. Row order is also available via Move up / Move down in the row menu. |
| **Duplicate row** | Creates an exact copy of the row directly underneath (inside the row ⋮ menu). |
| **Swap Length ↔ Width** | Exchanges Length and Width of that row in one click (inside the row ⋮ menu). |

> [!NOTE]
> **Hidden columns (+N indicator) when the left column is narrow:** Every row always stays on one clean single line. If you narrow the left column while extra options are active, columns hide progressively in this order: Grain → Edges → Label → Material → Priority (checkbox, Length, Width, and Qty never hide). A +N badge appears in the header and a small dot appears on each row (highlighted when a hidden field has a custom value). Click the dot or the row ⋮ menu to edit hidden fields without widening the panel.

---

<a id="opciones-corte"></a>
## 4. Cut Options Panel

_Saw blade kerf and all 6 project switches._

The Options panel at the bottom of the left column controls cutting rules that are saved inside each project file.

> **Edge banding (4 sides) and Grain direction** — Edges mark which sides receive banding tape; Grain locks part orientation against the sheet grain.

| Option | Default | What it does |
| --- | --- | --- |
| Saw blade width (kerf) | 0 mm | Thickness removed by the saw blade on every cut (e.g. 3 mm or 1/8 in). Stored in mm and converted to your active unit. |
| Fit on one sheet | Off | Restricts optimization to at most 1 sheet total. Any pieces that do not fit on that single sheet are reported as unplaced. |
| Part labels | Off | Shows the Label column in Parts so you can name pieces and see those names on diagrams, exports, and QR labels. |
| Materials | Off | Shows the Material column in both Parts and Sheets. Each material is optimized separately and printed next to each sheet title. |
| Edge banding | Off | Shows the 4-side edge selector in Parts so banded edges are marked on the diagram, PDFs, and labels. |
| Grain direction | Off | Shows the Grain selector in Parts (Any / Along length / Along width). Parts with fixed grain cannot be rotated against the sheet. |
| Part priority | Off | Shows the Prio. column (1 = highest, 99 = lowest). When off, all parts share equal priority and the fastest main engine (PackingSolver) is used. When on with differing priorities, the engine places priority 1 first and fills remaining gaps. |

> [!WARNING]
> **Priority convention (1 = first):** Lower numbers have HIGHER priority: Priority 1 parts are placed first on the earliest sheets, then 2, 3, and so on. Leave Part priority turned OFF unless you specifically need certain parts placed before others, because equal priority lets the main engine achieve the tightest sheet usage.

---

<a id="avisos-y-colores"></a>
## 5. Alerts, Row Colors & Validation

_What every color, badge, warning triangle, and banner means — before and after calculating._

> **Visual states of rows in the Parts table** — Pre-calculation warning (dashed border) vs post-calculation placement results (green, amber, red, or uncolored if disabled).

### Icons and row states explained

| Control / Button | Description |
| --- | --- |
| **Pre-calculation warning (dashed border + yellow triangle)** | Appears live BEFORE you click Calculate whenever an active part has an obvious problem: missing/zero dimension, no active sheet of that material, or the part cannot fit inside any active sheet's usable area (accounting for rotation, grain, and trim). Hover for the exact reason. Calculate is still allowed. |
| **Green row (all placed, e.g. 4/4)** | Every requested copy of this part was placed in the current calculation. |
| **Amber row (partially placed, e.g. 2/4)** | Some copies fit and others were left out. Hover or read the inline note for the reason. |
| **Red row (none placed, e.g. 0/4)** | Zero copies of this part could be placed. Hover or click the Summary alert to see why. |
| **Calculation progress bar & Cancel** | Shown under the top bar while optimizing. Displays real progress (%) and active CPU cores. Clicking Cancel stops the calculation cleanly without losing your previous valid result. |

| Unplaced part reason | What caused it | How to fix it |
| --- | --- | --- |
| Larger than sheet | The piece exceeds every active sheet's usable area (after subtracting top/bottom/left/right trim and respecting grain). | Add a larger sheet, reduce trim in Settings, or allow rotation (Grain = Any). |
| No sheet with matching material | Materials is on and no active sheet has the exact same material name. | Add an active sheet with that material or fix a spelling difference. |
| Does not fit on one sheet | Fit on one sheet is turned on and the sheet ran out of room. | Turn off Fit on one sheet in Options or reduce part quantities. |
| No more sheets available | All stock sheets entered in the Sheets table were used up. | Increase the Qty of your sheets in the Sheets table. |

> [!NOTE]
> **Why row colors disappear as soon as you edit:** Whenever you edit any part, sheet, option, or optimization setting, all green/amber/red result colors clear immediately and the Diagram/Summary show an 'Inputs changed since last calculation' notice. That way you never confuse an old result with your edited numbers. Click Calculate to refresh.

Tip: If the Summary panel shows the alert 'N parts were not placed', click any part in that list to automatically expand the Parts panel (if collapsed), scroll straight to its row, and highlight it.

---

<a id="visor-y-candados"></a>
## 6. Cutting Diagram & Layout Padlocks

_Zoom, pan, View all layouts, rotation, palettes, and locking favorite layouts before recalculating._

### Diagram toolbar controls

| Control / Button | Description |
| --- | --- |
| **Lock / Unlock view** | Freezes zoom and panning on the canvas so accidental clicks or wheel gestures do not move the view. Does NOT lock sheet layouts during calculation (use the sheet padlock for that). |
| **Reset view** | Restores default zoom and centers the sheet diagram. |
| **View all layouts** | Shows every distinct sheet layout at once in a scrollable overview grid. Click any sheet card or use the arrows to focus a single layout. |
| **Fit width** | Scales the diagram so the sheets fill the available viewport width cleanly. |
| **Zoom in (+) / Zoom out (−)** | Adjusts magnification. You can also use Ctrl + mouse wheel to zoom toward the cursor, or plain mouse wheel to scroll through layouts. |
| **Text size (+ / −)** | Increases or decreases the font size of dimensions and labels on the diagram. |
| **Color palette** | Cycles through built-in part color palettes (adapted for both light and dark modes). |
| **Show / Hide dimensions** | Toggles part measurements and red outer cut dimensions on the diagram. |
| **Show / Hide labels** | Toggles part labels on the diagram (useful when many small parts are packed closely). |
| **Rotate view 90°** | Rotates the displayed sheet between horizontal and vertical orientation. All part dimensions, labels, and leftover texts stay upright and readable. |
| **Quick Export** | Shortcut to open the Export modal (PDF, PNG, SVG, Excel). |
| **Quick Labels** | Shortcut to open the QR Part Labels modal. |

> **Locking layouts with padlocks and recalculating free layouts** — Locked layouts stay fixed; Recalculate re-optimizes only the remaining pieces on unlocked layouts.

### Layout padlocks (protecting good layouts)

| Control / Button | Description |
| --- | --- |
| **Unlocked layout** | Click the padlock icon on any layout card to freeze that exact cutting pattern. |
| **Locked layout** | Protected from changes. When you click Recalculate (N free) in the top bar, locked layouts stay untouched and only the remaining parts are re-optimized. |

> [!NOTE]
> **Identical layouts (×N badge) and padlock savings banner:** When Stack identical sheets is active, identical layouts are grouped into a single card with a ×N badge (e.g. ×3 means cut this exact pattern 3 times). After using Recalculate with locks, SINDEN compares the result against a full free optimization in the background: if removing locks could save sheets or significant waste, an informational banner appears at the top letting you decide whether to keep your locks or click Calculate from scratch.

---

<a id="resumen-y-cortes"></a>
## 7. Summary & Guided Cut Sequence

_Understanding efficiency metrics, leftover breakdown, and step-by-step guillotine cuts._

The right column holds two collapsible panels: Summary (with Total and Settings tabs) and Cut Sequence.

| Summary metric | Meaning |
| --- | --- |
| Efficiency bar & badge (%) | Percentage of total sheet area turned into usable parts vs leftovers/waste. |
| Sheets used | Total number of physical sheets needed (including repeated ×N layouts). |
| Parts area | Total area of all placed parts in mm², cm², or in². Hover for the equivalent in m² (or ft² when in inches). |
| Leftover / waste area | Total sheet area not occupied by parts, broken down below into Usable leftovers (above minimum leftover size), Narrow waste, and Saw kerf & trim loss. |
| Total cuts & Cut length | Number of guillotine saw cuts and total linear distance the blade travels. |
| Parts cut | Placed parts out of total requested parts (e.g. 40 / 40). |
| Leftovers generated | Count of leftover rectangles produced across all sheets. |

> **Guided step-by-step cut sequence** — Selecting any cut row—or clicking Start—highlights the exact dashed cut line #N directly on the diagram.

- Each row in Cut Sequence lists: # (step number), Piece (dimensions being cut), Cut (axis and exact position from the edge), and Result (part label/size or leftover produced).
- Click any row in the table to highlight that exact cut line on the center diagram with a #N badge.
- Click Start to enter Guided step-by-step mode: a compact step card displays the active cut with Previous, Next, and Stop buttons, automatically advancing to the next sheet when you finish the current one.
- The Settings tab inside Summary gives a read-only snapshot of the active unit, kerf, packing mode, and rules used for quick verification.

---

<a id="configuracion"></a>
## 8. Settings Window

_Detailed reference for General, Optimization, and Performance tabs._

| Tab | Setting | Options & Effect |
| --- | --- | --- |
| General | Display and input unit | Millimeters (mm), Centimeters (cm), or Inches (in). Internal storage is always exact mm. Your chosen unit is remembered on restart. In inches, decimals and fractions (24 1/2, 3/8) are both accepted. |
| General | Dimension order | Length × Width or Width × Length. Updates table columns, diagram captions, and exports. |
| General | Visible decimals | 0, 1, 2, or 3 decimals for displaying calculated dimensions and areas (input fields preserve up to 4 decimals so typed values are never truncated). |
| General | Language | Changes the interface and manual language immediately (English default on new installs; extensible for additional languages). |
| General | Appearance (Theme) | Light, Dark, or Follow Windows theme. |
| Optimization | Stack identical sheets | Auto (groups identical layouts under ×N), Yes, or No (shows every sheet individually). |
| Optimization | Optimization priority | Less waste (prefers fewer sheets and larger consolidated leftovers) or Fewer cuts (prefers simpler cut trees with fewer saw passes). |
| Optimization | Piece packing | Automatic (leaves the largest possible offcut, on whichever side), Pack against long side (leaves a long strip leftover along the opposite long edge), or Pack against short side (leaves a large rectangular block leftover against the opposite short edge). |
| Optimization | Minimum leftover dimension | Shortest side a leftover must have to count as a usable offcut rather than narrow waste. |
| Optimization | Sheet trim (Top / Bottom / Left / Right) | Margin trimmed off each edge of raw sheets before cutting parts (useful for rough factory edges). Subtracts from the usable area automatically. |
| Performance | CPU cores | Number of parallel threads used during optimization (defaults to half of available cores). More cores test multiple part orderings simultaneously on larger jobs. |

> **Piece packing modes (physical sheet sides)** — Long side and Short side always refer to the physical edges of the sheet, regardless of whether you rotate the diagram view.

> [!TIP]
> **Piece packing never wastes extra sheets:** In all three modes (Automatic, long side and short side) the program first works out the sheet count and then re-packs only the sheet with the most leftover of each material (plus any identical ×N copies), so switching modes does not change the number of sheets. Automatic keeps the largest single offcut; with the Fewer cuts priority, cuts come first.

Use Reset defaults at the bottom left of Settings to restore all settings to factory values.

---

<a id="importar-exportar-etiquetas"></a>
## 9. Import, Export & QR Part Labels

_Importing from Excel/CSV, generating workshop PDF/PNG/SVG/Excel reports, and printing calibrated QR stickers._

### Supported file formats

| Control / Button | Description |
| --- | --- |
| **Import (Excel .xlsx, CSV/TSV, or Paste)** | Select target (Parts or Sheets) and source unit (mm, cm, or in). Drag-and-drop a file or paste cells straight from Excel. Columns are auto-detected and editable in the preview. |
| **Export PDF Report** | Vector PDF ready to print: customizable header, optional logo (PNG/JPG), optional Summary page, 1 / 2 / 4 / 6 layouts per page, orientation (Auto / Landscape / Portrait), top or centered diagram alignment, font size, cut tables, dates, and page numbers. |
| **Export PNG Image** | Crisp white-background image of the active layout or all layouts at Normal (1600 px) or High (2400 px) resolution. |
| **Export SVG Vector** | Scalable vector diagram of the active layout or all layouts for CAD, vector editors, or sharp printing at any size. |
| **Export Excel (.xlsx)** | Formatted workbook with up to 3 selectable sheets: General Summary, Parts & Sheets list, and Numbered Cut Sequence with leftovers. |
| **Print Part Labels (QR PDF)** | Generates one sticker per cut piece with a crisp vector QR code, dimensions, sheet number, material, edge banding sketch, and optional work order. |
| **100% Printer Calibration Test Page** | Available even before calculating. Prints the label grid with corner alignment marks and exact 100 mm × 50 mm verification rulers. |

> [!NOTE]
> **Importing into a non-empty table: Merge or Replace:** If the target table already has rows, clicking Import asks whether you want to Merge (append new rows at the end), Replace (clear existing rows and keep only imported ones), or Cancel. Any extra columns detected (Labels, Materials, Edges, Grain, Priority) turn on automatically, and the whole import can be undone in one step with Ctrl+Z.

> **Calibrating adhesive label sheets with the 100% Test Page** — Print at 100% scale (Actual Size), hold the test page over your sticker sheet against light, and adjust X/Y offset in 0.5 mm steps.

- Label presets include 7 standard A4 and Letter Avery layouts (3×7, 3×8, 2×7, 2×4, 3×10, 2×5, 3×7 Letter) plus a fully Custom grid.
- Click any cell in the interactive first-sheet diagram to start printing at label #N (so you can reuse partially used sticker sheets without waste).
- Choose label sort order: Sheet by sheet, By part, By material, or By size.
- Your X/Y printer alignment offset (in mm, supports negative values) is saved automatically on your computer.

---

<a id="atajos-y-soporte"></a>
## 10. Keyboard Shortcuts, Privacy & Updates

_Every keyboard shortcut, offline privacy guarantees, diagnostic logs, and checking for updates._

| Shortcut | Action |
| --- | --- |
| F1 | Open or close this User Manual. |
| Ctrl + S | Save the current project (or open Save as… if new). |
| Ctrl + Shift + S | Save project as a new .json file. |
| Ctrl + O | Load an existing .json project file. |
| Ctrl + Z | Undo last project edit (up to 100 steps). |
| Ctrl + Y  or  Ctrl + Shift + Z | Redo undone edit. |
| Ctrl + Mouse Wheel | Zoom the cutting diagram in or out centered on the cursor. |
| Mouse Wheel (diagram) | Scroll smoothly through layouts. |
| Enter (inside tables) | Move to the next cell; on the last row, add a new row. |
| Up / Down arrows (Qty / Prio.) | Increase or decrease the integer value by 1. |
| Escape | Close any open modal dialog or dropdown menu. |

> [!NOTE]
> **100% Offline & Privacy:** All cutting calculations, imports, PDF/Excel exports, and QR label generation happen locally on your PC. Nothing is uploaded to the cloud. The app connects to the internet ONLY when you explicitly click Check for updates (in About) or Donate with PayPal (which opens your web browser).

| Support tool | Location | What you should know |
| --- | --- | --- |
| Export diagnostic log | Main menu (⋮) → Report a problem | Saves a plain text file on your PC with recent UI actions and technical errors. It omits part labels and project names, but includes dimensions from recent calculations—review it before sharing. |
| Check for updates | Main menu (⋮) → About | Checks the official public GitHub Releases page for a newer signed Windows installer. Always save your project before installing an update. |
| Voluntary support | Main menu (⋮) → ♥ Support the project | SINDEN Cut Optimizer is free and will stay free. Donations are strictly voluntary via PayPal in your browser. |

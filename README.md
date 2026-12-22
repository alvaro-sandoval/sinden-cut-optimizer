<p align="center">
  <img src="assets/icon.png" alt="SINDEN Cut Optimizer" width="88" height="88" />
</p>

<h1 align="center">SINDEN Cut Optimizer</h1>

<p align="center">
  <strong>Free Windows program for 2D rectangular guillotine cutting: wood, melamine, MDF, glass, acrylic and sheet metal.</strong><br />
  Works offline · No accounts · No subscriptions · 6 languages (EN, ES, PT, FR, DE, IT)
</p>

<p align="center">
  <a href="https://github.com/alvaro-sandoval/sinden-cut-optimizer/releases/latest"><strong>⬇️ Download for Windows</strong></a>
  &nbsp;·&nbsp;
  <a href="docs/MANUAL.md"><strong>📖 User manual</strong></a>
  &nbsp;·&nbsp;
  <a href="README.es.md"><strong>🇪🇸 Leer en español</strong></a>
  &nbsp;·&nbsp;
  <a href="https://www.sinden.com.co"><strong>🌐 www.sinden.com.co</strong></a>
</p>

---

<p align="center">
  <img src="screenshots/08-interfaz-ingles.png" alt="Main window" width="900" />
</p>

| Guided cut sequence and locks | Reports with live preview | QR part labels |
|---|---|---|
| <img src="screenshots/02-secuencia-guiada-y-candados.png" alt="Guided cut sequence and locks" /> | <img src="screenshots/04-exportar-reportes.png" alt="Reports with live preview" /> | <img src="screenshots/05-etiquetas-qr.png" alt="QR part labels" /> |

---

## Why this program exists

At **SINDEN** we have benefited for many years from free and open-source software. **SINDEN Cut Optimizer** is our way of giving back: a shop-ready cutting optimizer, **free for personal and commercial use**, with no sign-up and no artificial limits. It is the companion of our [SINDEN Nesting Optimizer](https://github.com/alvaro-sandoval/sinden-nesting-optimizer) (DXF parts of any shape).

> **About this repository:** it hosts the Windows installer and the documentation. The source code is private.

---

## ⬇️ Download and installation

From [**Releases**](https://github.com/alvaro-sandoval/sinden-cut-optimizer/releases/latest) download:

| File | For | Size |
|---|---|---:|
| `SINDEN.Cut.Optimizer_…_x64-setup.exe` | Most users | ~5 MB |
| `SINDEN.Cut.Optimizer_…_x64_en-US.msi` | Company (MSI) deployments | ~7 MB |

**Requirements:** Windows 10 or 11, 64-bit. No internet needed to work.

> ⚠️ **This program has no Windows certificate** (commercial certificates are paid and the program is free). During installation the blue **“Windows protected your PC”** screen may appear: click **“More info”** and then **“Run anyway”**. Download it only from this page; each release lists **SHA-256** codes so you can check the file is the original.

Calculations run on your computer: your parts and projects are never uploaded. It only connects when you press “Check for updates” or “Donate”. What changed in each version is in [Releases](https://github.com/alvaro-sandoval/sinden-cut-optimizer/releases).

---

## ✨ Main features

- **Fast local optimization** using several CPU cores, with kerf, trim on the 4 sides, minimum offcut size and part placement.
- **Parts and sheets** with labels, materials, edge banding and grain direction; several sheet sizes per material; validation before calculating.
- **Required and optional parts**: priority 1 parts are all placed; the rest only fill gaps without opening new sheets.
- **Locks**: keep the sheets that came out well and recalculate the rest.
- **Guided cut sequence**, numbered and synced with the diagram.
- **Import** from Excel, CSV or copy-paste.
- **Export** PDF report, PNG, SVG, Excel and QR labels with a printer calibration page.
- **Millimetres, centimetres and inches** (with fractions), light and dark theme, built-in manual (`F1`).

---

## 📊 Performance: 100-case benchmark

100 test cases (23 to 124 parts, 2400 × 1200 mm sheets, 0 mm kerf, *least waste*) measured with **SINDEN v1.4.0** against **CutList Optimizer PRO** with the same parameters:

| Metric | SINDEN v1.4.0 (local) | CutList Optimizer PRO (cloud) | SINDEN Wins | Ties | CutList PRO Wins | Overall Result |
|---|---:|---:|---:|---:|---:|---|
| **Sheet usage** (total / avg. %) | **754 sheets** (80.68%) | 770 sheets (79.37%) | 17 | 82 | 1 | **SINDEN (16 fewer sheets)** |
| **Number of cuts** (total / avg.) | 7,519 (75.2) | **7,343 (73.4)** | 41 | 11 | 48 | **CutList PRO (176 fewer cuts)** |
| **Response time** (avg. / median) | **923 ms** (678 ms) | 9,268 ms (9,258 ms) | 100 | 0 | 0 | **SINDEN (10.0× faster)** |

Both placed 100% of the parts. SINDEN ran locally on 8 logical cores; CutList Optimizer PRO runs in the cloud and its time includes network latency. Cases had no grain direction or per-part priorities.

---

## ♥ Support the project

The program is free and will stay free. If it saves you material and time, you can support it with a [voluntary PayPal donation](https://www.paypal.com/donate/?hosted_button_id=9SQFTA57UALT6). Thank you!

---

## 📄 License and credits

- **SINDEN Cut Optimizer** is **freeware**: you may download, install and use it at no cost for personal or commercial purposes. Selling the installer or passing it off as your own work is not allowed. It comes without warranty: you must check the results before cutting.
- The optimization engine uses [**PackingSolver**](https://github.com/fontanf/packingsolver) by Florian Fontan (MIT license). The license is in [`LICENSE_PackingSolver.txt`](LICENSE_PackingSolver.txt) and inside the installer.
- Developed by SINDEN with the help of the AI assistants Claude (Anthropic) and Gemini (Google).

---

## 💬 Feedback and bugs

Open an [Issue](https://github.com/alvaro-sandoval/sinden-cut-optimizer/issues) in this repository. **Menu → About** shows the version; the program's diagnostic log helps review any failure.

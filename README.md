# OpenVector

An open-source hardware and data repository for **VectorCam** — an AI-enabled mosquito-imaging tool built around a smartphone and a 3D-printed lens/light attachment. This repo holds everything needed to build your own device: the bill of materials, reference documents, and 3D-printable parts. It also contains the source of the public **build guide** web app.

The full build guide — with an interactive parts list, cost calculator, and step-by-step instructions — is here: **[Build VectorCam](https://build-vectorcam.org/)**

Visit the official [vectorcam.org](https://vectorcam.org) for more details. Email inquiries to vectorcamhardware@gmail.com.

---

## Table of contents

- [What's in this repo](#whats-in-this-repo)
- [How the build guide works](#how-the-build-guide-works)
- [Tech stack](#tech-stack)
- [Repository structure](#repository-structure)
- [Printing a device](#printing-a-device)
- [Updating the catalog or parts](#updating-the-catalog-or-parts)
- [Tools](#tools)
- [Security & privacy](#security--privacy)
- [License](#license)

## What's in this repo

This is both a **data/hardware repository** and the **website** that publishes it:

- The **bill of materials** (`catalog/catalog.csv`) — the single source of truth for the build's parts and costs.
- The **reference documents** (`docs/`) — assembly, printing, qualification, and app-install PDFs.
- The **3D-printable parts** (`stl/`) — the current universal model plus archived, phone-specific versions.
- The **build guide app** (`index.html`) — a single-page site, hosted at [build-vectorcam.org](https://build-vectorcam.org/), that turns the above into an interactive guide.

## How the build guide works

`index.html` is a self-contained single-page web app. At runtime it reads the repository's own data — the parts list from `catalog/catalog.csv` and the printable files directly in `stl/Universal/` — and renders the interactive parts list, cost calculator, and instructions. Because the data lives in the repo, updating a part or a price is a data edit, not a code change: the guide re-syncs from `catalog.csv` and the `stl/Universal/` folder automatically.

The site is published with **GitHub Pages** on the custom domain in `CNAME` (`build-vectorcam.org`).

## Tech stack

| | |
|---|---|
| Front end | Hand-written HTML, CSS, and vanilla JavaScript (single page, no build step) |
| Data source | `catalog/catalog.csv` + the file listing of `stl/Universal/`, loaded at runtime via `fetch()` |
| Hosting | GitHub Pages, custom domain via `CNAME` |
| Image-quality tool | Client-side computer vision (ChArUco calibration board), library loaded on demand |
| Assets | 3D-printable `.stl` files, PDF documentation |

## Repository structure

```
index.html            The build-guide single-page app (reads catalog + stl at runtime)
CNAME                 Custom domain for GitHub Pages (build-vectorcam.org)
favicon.* , apple-touch-icon.png   Site icons

catalog/
└── catalog.csv       Bill of materials — hardware, filament, field equipment
                      (the phone is builder-supplied), with sourcing links and
                      cost. SOURCE OF TRUTH for the guide's parts list.

docs/
├── tool-specifications.pdf
├── assembly-instructions.pdf       (v2.0, VectorCam 2.0)
├── print-specifications.pdf
├── app-install.pdf
├── qualification-instructions.pdf
├── documentation-guidelines.pdf
└── archive/                        Earlier versions (e.g. assembly-instructions-v1.pdf)

stl/
├── Universal/        Current VectorCam 2.0 print plates (what the guide publishes)
├── Archive/          Earlier & phone-specific parts, kept but not published
└── README.md         Folder layout, naming convention, and print details

tools/
└── image-calibration/   "Image Quality Test" web page (see Tools below)
```

## Printing a device

VectorCam is universal — one set of printed parts fits every compatible phone. The current model is **VectorCam 2.0**, with print plates in `stl/Universal/`. Print one of each:

- `VectorCam-2.0.stl` — the body parts (white PETG)
- `TransparentDiffuser-2.0.stl` — the light diffuser (transparent PETG)
- `SpecimenTrayAndTubeTray.stl` — specimen tray and tube tray (white PETG)

Each device uses roughly **102.1 g** white PETG and **3.1 g** transparent PETG. See [`stl/README.md`](./stl/README.md) for the full folder layout and what the build guide does and does not publish.

## Updating the catalog or parts

- **Parts/prices:** edit `catalog/catalog.csv`. The build guide re-syncs from it.
- **Printable parts:** the guide publishes every file directly in `stl/Universal/`. To retire a part without deleting it, move it into `stl/Archive/` (archived folders and files outside `stl/Universal/` are not published).

## Tools

**Image Quality Test** (`tools/image-calibration/`) — a web page that checks a photo taken with a VectorCam device against a ChArUco calibration board and reports focus, exposure, and white balance. Open it at [build-vectorcam.org/tools/image-calibration/](https://build-vectorcam.org/tools/image-calibration/). It downloads its image-analysis library (~13 MB) on first use. This was previously the separate `ImageCalibration` repository; its history is kept here.

## Security & privacy

- The build guide is a **static site with no backend** — there is no server, database, login, or user data collection. It only reads this repo's own data files.
- The **Image Quality Test runs entirely in the browser**; photos are analyzed client-side and are not uploaded.
- Everything here is public by design (open hardware). Keep anything genuinely sensitive out of the repository, since the whole thing is world-readable and published to the web.

## License

Open-source hardware and documentation for VectorCam. See [vectorcam.org](https://vectorcam.org) for project details and contact vectorcamhardware@gmail.com with questions.

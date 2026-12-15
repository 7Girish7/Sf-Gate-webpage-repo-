# SF-GateNet project page

A single-page project site for *SF-GateNet: A Spatial-Frequency Fusion Network for Facial
Deepfake Detection* (Girish GH & Alwin Poulose, IISER Thiruvananthapuram), built from the
poster presented at IndoML plus supporting figures and data from the manuscript and lab
notebooks.

## Deploying to GitHub Pages

1. Push this folder's contents to the root of a GitHub repository (or to a `/docs` folder —
   either works, see step 2).
2. In the repo, go to **Settings → Pages**, and under "Build and deployment" set **Source** to
   "Deploy from a branch," pick the branch (e.g. `main`) and the folder (`/` or `/docs`) that
   holds `index.html`.
3. Save. GitHub will publish at `https://<username>.github.io/<repo-name>/` within a minute
   or two — the Pages settings page shows the exact URL once it's live.
4. If you use a **custom domain**, add a `CNAME` file at the root containing just the domain
   name, and set it in the same Pages settings page.

No build step is required — it's a static HTML/CSS file plus images, nothing to compile.

## Folder structure

```
.
├── index.html              the entire page
├── assets/
│   ├── css/style.css       all styling (one file)
│   └── img/                every figure and logo (optimized WebP) and the favicon
└── README.md                this file
```

## Updating content

- **Figures** are named by where they appear in reading order (`fig1-…`, `fig2-…`, …,
  with letter suffixes for sub-figures like `fig3b-…`). If you reorder sections, consider
  renaming to match so the files stay easy to find later.
- **Fonts** (Source Serif 4, Inter, IBM Plex Mono) load from Google Fonts via the `<link>`
  in `index.html`'s `<head>` — no local font files to manage. If you need the page to work
  fully offline, download those families and point the `@import` in `style.css` at local files
  instead.
- The **BibTeX block** and citation note near the bottom of the page should be updated once
  the manuscript is accepted (venue, year, DOI) — currently it reads "manuscript submitted
  for peer review."

## A note on the numbers

Three sources exist for this project's results — the printed IndoML poster, the full
manuscript (currently in preparation), and exploratory supplementary charts from earlier
screening runs — and they don't all agree to the last decimal (most visibly: macro-F1 and
whether "AUROC" or "binary accuracy" is reported). **This page follows the printed poster's
numbers wherever the two disagree.** A few supplementary/exploratory figures (architecture
and loss-ablation screening sweeps, the source-held-out robustness check) are included for
depth and are captioned as such — they're single-seed screening runs, not the 3-seed
headline results, and shouldn't be read as replacing them.

If the manuscript is published with revised figures, the cleanest fix is to:
1. Update the "Results & observations" table.
2. Update the "Cross-domain generalization" and "FaceForensics++ in context" tables if the
   final version changes them.
3. Add the DOI/venue to the BibTeX block and the "under peer review" mentions.

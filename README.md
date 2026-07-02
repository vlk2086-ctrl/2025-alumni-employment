# Creative Field Employment by Major (2021–2025)

An interactive dashboard of SCAD alumni creative-field employment rates by program, built as a single self-contained web page. It has two views:

- **Program table** — every program in a sortable, searchable table with year-by-year rates (2021–2025), trend indicators for the last year and the full five years, and click-to-reveal student counts (N) plus a five-year trend line.
- **Compare programs** — select programs to overlay their five-year trends on a line chart with a side-by-side data table.

The underlying spreadsheet is downloadable from the page itself.

---

## What's in this folder

```
creative-field-dashboard/
├── index.html                  the dashboard (open this)
├── data/
│   └── YOY_2021-2025.xlsx       source spreadsheet (the download link points here)
├── .nojekyll                   tells GitHub Pages to serve files as-is
└── README.md                   this file
```

Everything is static. There is no build step, no server code, and no dependencies to install. Fonts load from Google Fonts over the internet.

---

## Preview it on your own computer first

You can just double-click `index.html` to open it in a browser. That works for viewing.

If the "Download data (Excel)" button doesn't work when opening the file directly (some browsers block local file downloads), run a tiny local server instead:

1. Open a terminal in this folder.
2. Run: `python3 -m http.server 8000`
3. Visit `http://localhost:8000` in your browser.

Press `Ctrl+C` in the terminal to stop it.

---

## Host it free on GitHub Pages

GitHub Pages turns a repository into a public website. Pick whichever method matches how you like to work.

### Method A — GitHub website only (no command line)

1. Go to https://github.com and click **New** to create a repository. Name it something like `creative-field-dashboard`. Set it to **Public**. Do **not** add a README (you already have one). Click **Create repository**.
2. On the new repo page, click **uploading an existing file**.
3. Drag in **all the contents of this folder** — `index.html`, the `data` folder, `.nojekyll`, and `README.md`. Keep the `data` folder as a folder so the path stays `data/YOY_2021-2025.xlsx`.
4. Click **Commit changes**.
5. Go to **Settings → Pages** (left sidebar).
6. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Set **Branch** to **main** and the folder to **/ (root)**. Click **Save**.
7. Wait about a minute, then refresh. GitHub shows your live URL near the top of the Pages settings, in the form:
   `https://YOUR-USERNAME.github.io/creative-field-dashboard/`

That link is your dashboard. Share it with anyone.

### Method B — Command line (Git)

From inside this folder:

```bash
git init
git add .
git commit -m "Creative field employment dashboard"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/creative-field-dashboard.git
git push -u origin main
```

Then follow steps 5–7 from Method A to enable Pages.

---

## Updating the data later

The dashboard reads its numbers from data baked into `index.html`, and the **download button** serves the file in `data/`. When your numbers change:

1. Replace `data/YOY_2021-2025.xlsx` with the new spreadsheet (keep the same file name, or update the two links in `index.html` that point to it).
2. If the on-screen numbers also need to change, send the new spreadsheet back and I'll regenerate `index.html` for you.
3. Commit and push (or re-upload) the changed files. GitHub Pages redeploys automatically within a minute or two.

---

## Optional: use your own web address

In **Settings → Pages → Custom domain**, enter a domain you own (for example `dashboards.example.org`) and follow GitHub's prompt to add the DNS record with your domain registrar. This is optional; the free `github.io` link works immediately.

---

## Notes on the data

- **N** = graduates employed, not pursuing further education, and working in a creative or related field.
- **2023 forward** reflects U.S. Department of Education guidelines that remove internships and continued pre-graduation employment from the calculation. Trends that cross that boundary partly reflect this methodology change.
- Programs with no 2021 value are marked **New** and are sorted to the bottom of trend sorts rather than shown as large changes.

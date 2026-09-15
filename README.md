# Alumni Outcomes by Major (2021–2025)

An interactive dashboard of SCAD alumni outcomes by program, built as a single self-contained web page. It tracks two metrics, switchable with a toggle:

- **Creative field** — the share of employed graduates working in a creative or related field.
- **Employed / further ed** — the share of graduates employed and/or pursuing further education (the positive-outcome rate).

It has two views:

- **Program table** — every program in a sortable, searchable table with year-by-year rates (2021–2025), trend indicators for the last year and the full five years, and click-to-reveal student counts (N) plus a five-year trend line. The metric toggle at the top flips the whole table between the two metrics.
- **Compare programs** — select programs to overlay their five-year trends on a line chart with a side-by-side data table. A metric toggle chooses which metric is charted.

Both source spreadsheets are downloadable from the page.

---

## What's in this folder

```
creative-field-dashboard/
├── index.html                       the dashboard (open this)
├── data/
│   ├── YOY_2021-2025.xlsx            creative-field source spreadsheet
│   └── EMP_FE_YOY_2021-2025.xlsx     employed / further-ed source spreadsheet
├── .nojekyll                        tells GitHub Pages to serve files as-is
└── README.md                        this file
```

Everything is static. There is no build step, no server code, and no dependencies to install. Fonts load from Google Fonts over the internet.

---

## Preview it on your own computer first

You can double-click `index.html` to open it in a browser for viewing.

If the "Download data (Excel)" buttons don't work when opening the file directly (some browsers block local file downloads), run a tiny local server instead:

1. Open a terminal in this folder.
2. Run: `python3 -m http.server 8000`
3. Visit `http://localhost:8000` in your browser.

Press `Ctrl+C` in the terminal to stop it.

---

## Host it free on GitHub Pages

GitHub Pages turns a repository into a public website. Pick whichever method matches how you like to work.

### Method A — GitHub website only (no command line)

1. Go to https://github.com and click **New** to create a repository. Name it something like `alumni-outcomes-dashboard`. Set it to **Public**. Do **not** add a README (you already have one). Click **Create repository**.
2. On the new repo page, click **uploading an existing file**.
3. Drag in **all the contents of this folder** — `index.html`, the `data` folder (with both spreadsheets), `.nojekyll`, and `README.md`. Keep `data` as a folder so the paths stay `data/YOY_2021-2025.xlsx` and `data/EMP_FE_YOY_2021-2025.xlsx`.
4. Click **Commit changes**.
5. Go to **Settings → Pages** (left sidebar).
6. Under **Build and deployment**, set **Source** to **Deploy from a branch**, **Branch** to **main**, folder **/ (root)**. Click **Save**.
7. Wait about a minute, then refresh. Your live URL appears near the top of the Pages settings, in the form:
   `https://YOUR-USERNAME.github.io/alumni-outcomes-dashboard/`

Share that link with anyone.

### Method B — Command line (Git)

From inside this folder:

```bash
git init
git add .
git commit -m "Alumni outcomes dashboard"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/alumni-outcomes-dashboard.git
git push -u origin main
```

Then follow steps 5–7 from Method A to enable Pages.

---

## Updating the data later

The dashboard reads its numbers from data baked into `index.html`, and the **download buttons** serve the files in `data/`. When your numbers change:

1. Replace the spreadsheet(s) in `data/` with the new file(s), keeping the same file names (or update the links in `index.html` that point to them).
2. If the on-screen numbers also need to change, send the new spreadsheet(s) back and I'll regenerate `index.html` for you.
3. Commit and push (or re-upload) the changed files. GitHub Pages redeploys automatically within a minute or two.

---

## Optional: use your own web address

In **Settings → Pages → Custom domain**, enter a domain you own and follow GitHub's prompt to add the DNS record with your registrar. This is optional; the free `github.io` link works immediately.

---

## Notes on the data

- **Creative field**: graduates employed in a creative or related field. N = students in that group.
- **Employed / further ed**: graduates employed and/or pursuing further education. N = students in that group.
- **2023 forward** reflects U.S. Department of Education guidelines that remove internships and continued pre-graduation employment from the calculation. Trends that cross that boundary partly reflect this methodology change. (2021–2022 counts are 10-month; 2023 forward are 12-month.)
- Trend indicators are computed from the whole-number percentages shown, so a trend always equals the difference of the two displayed rates.
- Programs with no starting-year value are marked **New** and sort to the bottom of trend sorts. Programs available under one metric but not the other are shown only under the metric where they have data (in the Compare list they appear greyed out and disabled for a metric they lack).

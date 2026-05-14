# EJC Bid Pipeline

Live, hosted bid pipeline tracker for EdJustice Collective. Read-only dashboard backed by a private Google Sheet.

## Architecture

```
[ Google Sheet (private)  ]  →  [ Published CSV URL  ]  →  [ index.html on GitHub Pages ]
        ↑                                                              ↓
        └────────  Tyra edits here from any device  ──────────────────┘
```

The HTML file in this repo contains **no client data**. All bid info lives in your private Google Sheet. The dashboard fetches the latest CSV every time you open or click Refresh.

## One-Time Setup

### 1. Create the Google Sheet

1. Open Google Sheets → **+ Blank**
2. File → Import → Upload → select `ejc-bid-pipeline-seed.csv`
3. "Import location" → **Replace spreadsheet** → Import data
4. Rename the sheet (top-left) to something like `EJC Bid Pipeline`

### 2. Publish the Sheet as CSV

1. File → Share → **Publish to web**
2. Link tab → **Entire document** → format **Comma-separated values (.csv)**
3. Click **Publish** → confirm
4. Copy the URL it gives you (looks like `https://docs.google.com/spreadsheets/d/e/.../pub?output=csv`)

> **Privacy note:** "Publish to web" makes the data available to anyone who knows the URL. The URL is long and random — it won't show up in search engines and isn't guessable. But don't share it.

### 3. Deploy to GitHub Pages

1. Create new GitHub repo (suggest: `ejc-bid-pipeline`)
2. Upload `index.html` and this `README.md` to the repo
3. Repo Settings → **Pages** → Source: **main branch** / root → Save
4. Wait ~30 seconds → your site is live at `https://[your-username].github.io/ejc-bid-pipeline/`

### 4. Configure the Dashboard

1. Open your GitHub Pages URL in a browser
2. The setup overlay appears on first visit
3. Paste your CSV URL from step 2
4. Click **Save and load** — your pipeline appears

The CSV URL is stored in your browser's localStorage. You'll need to paste it once per device (Mac, iPad, iPhone).

## Daily Use

- **Edit data:** Click **Edit Sheet** in the dashboard header. Make changes in Google Sheets (works on phone, iPad, anywhere).
- **See latest:** Click **Refresh** in the dashboard.
- **Add a new opportunity:** Add a row in the Sheet. Refresh.
- **Change status:** Edit the `status` column in the Sheet. Refresh.

## Sheet Schema

The Sheet must have these columns (header row, in this order):

| Column | Required | Values |
|---|---|---|
| `lane` | yes | `direct`, `partner`, or `watch` |
| `id` | yes | unique slug, no spaces (e.g. `ccs-kim-robertson`) |
| `title` | yes | short title |
| `issuer` | yes | who's issuing it |
| `url` | no | source URL |
| `deadline` | yes | `YYYY-MM-DD`, `rolling`, `varies`, `verify`, `annual cycle`, or `TBD ...` |
| `rolling` | yes | `TRUE` or `FALSE` |
| `value` | no | estimated dollar value (integer) |
| `fit` | yes | `GO`, `MAYBE`, or `NO-GO` |
| `status` | yes | `NEW`, `TRIAGE`, `ACTIVE`, `BLOCKED`, `SUBMITTED`, `WON`, `LOST`, `NO-BID`, or `FUTURE` |
| `confidence` | no | freeform note about source confidence |
| `why` | no | why it fits / next action |
| `notes` | no | running notes |

## Privacy Model

| What | Who can see it |
|---|---|
| GitHub repo (with `index.html`) | Public (anyone with the GitHub URL) |
| The dashboard at your GitHub Pages URL | Public (anyone with the GitHub Pages URL) |
| Your CSV URL | Only you (and anyone you paste it to) |
| The pipeline data itself | Only people with the CSV URL |
| Your Google Sheet (edit access) | Only you |

The data is private as long as you don't share the CSV URL. If you ever need to revoke it, go back to File → Share → Publish to web → **Stop publishing**, then republish to get a new URL.

## Files

- `index.html` — the dashboard (open in any browser)
- `ejc-bid-pipeline-seed.csv` — initial data, one-time import to Sheets
- `README.md` — this file

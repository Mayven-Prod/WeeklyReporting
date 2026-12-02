# Weekly Report

A single-file weekly report form for software developers. Fill it in the browser, let it autosave your draft, and export to PDF with a consistent filename. No build step, no dependencies, no backend.

## Features

- **Fillable template** with the same sections as the Word report: header details, KPI scorecard, key activities, risks and blockers, cross-functional feedback, and priorities for next week.
- **Autosave** to your browser's localStorage as you type.
- **Add and remove rows** in the activities, risks and priorities tables.
- **Status dropdowns** (On track / At risk / Off track).
- **Export to PDF** through the browser's print dialog, in A4 landscape, with buttons and controls hidden.
- **Automatic filename.** The page title is set from your prefix and reporting week, so the PDF is named like `NAME-WeeklyReport(9-13Nov).pdf`, or `NAME-WeeklyReport(30Nov-4Dec).pdf` when the week spans two months.
- **Start next week** moves the dates forward 7 days, carries your priorities into the new week's key activities, and keeps your names and KPI targets. It warns you if you haven't opened the export dialog since your last edit, and keeps a copy of the old report that you can restore.

## Usage

1. Open the page and set your filename prefix in the top bar. It is remembered.
2. Pick the Monday of the reporting week. Friday fills in automatically.
3. Fill in the report. Everything saves as you type.
4. Click **Export PDF** and choose **Save as PDF** in the print dialog. If page headers or footers appear in the PDF, turn off **Headers and footers**.
5. Next week, click **Start next week**.

## How your data is stored

Drafts are kept in your browser's localStorage, on your device only. Nothing is sent anywhere. This means:

- Your draft is tied to the browser and the web address you use. A different browser, device or URL starts with a blank report.
- Clearing your browser's site data deletes the draft.
- The browser can't confirm that a PDF was actually saved. It only knows the print dialog was opened, which is why **Start next week** keeps a restorable copy.

## Run locally

There is nothing to install. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy on Render

1. In Render, choose **New → Static Site** and connect this repository.
2. Leave the build command empty.
3. Set the publish directory to `.`
4. Deploy. Every push to the main branch redeploys automatically.

## Customizing

Everything is in `index.html`. To change the sections, edit the HTML tables. To change the KPI list, edit the `KPIS` array in the script. To change the default filename prefix, edit the `ls.get(KP,'...')` call near the end of the script.
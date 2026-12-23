# Activity Performance Dashboard

A browser-based analytics dashboard for exploring smart-meter installation activity. Load an installation report to turn operational records into a clear view of team performance, installation trends, and workload patterns.

## Live demo

[View the live dashboard](https://trek2terminal.github.io/Activity-performance-dashboard/)

## Why this project exists

Installation data is often delivered as a spreadsheet or export that is difficult to interpret at a glance. Managers may need to manually total records, compare installers, find changes between months, or look for busy periods across teams and subdivisions.

This dashboard addresses that gap by transforming a supported report into interactive charts, rankings, summaries, and filters—without requiring a separate analytics service or a manual spreadsheet workflow. It is designed to help teams answer questions such as:

- How many installations were recorded, and how many distinct accounts were included?
- Which installers or subdivisions contributed the most?
- How has installation volume changed over time?
- Which days, weeks, or hours were busiest?
- How does performance compare across installers and reporting periods?

## Features

- **Two analysis views:** Performance Overview and Detailed Analysis.
- **Key performance indicators:** total installations, unique accounts, active months or days, top installer, peak period, and top-three contribution.
- **Trend and contribution charts:** monthly activity, monthly share, installer or meter distribution, and subdivision contribution.
- **Performance tables:** top ten installers, monthly summaries, and an individual performance heatmap.
- **Detailed monthly analysis:** daily pace, week-by-week activity, month-on-month comparisons, installer rankings, and time-of-day distribution.
- **Interactive filters:** month, subdivision, installer, phase, and meter type; visualizations update to reflect the selected data.
- **Month-by-month replay:** play, pause, or select a period on the replay timeline to follow the data over time.
- **Sample scenarios:** explore the dashboard without preparing a report.
- **Drag-and-drop file loading**, responsive layouts, and light and dark themes.
- **Browser-local data processing:** the selected report is read and analyzed in the browser; the application does not upload report contents to a project backend.

## Getting started

There is no build step, package installation, or backend service required.

1. Clone or download this repository.
2. Open `index.html` in a modern web browser, or serve the repository as a static site.
3. Choose **Try demo data** to explore sample scenarios, or select an installation report using **Browse File** or drag and drop.
4. Use the view tabs and filters to explore the results.

The page loads Chart.js and SheetJS from jsDelivr and fonts from Google Fonts, so an internet connection is needed for those external resources unless the dependencies are made available locally. The dashboard itself is a static client-side application and can be hosted on any static web host, including GitHub Pages.

## Supported input files

The dashboard accepts `.xlsx`, `.xls`, `.csv`, and `.json` files smaller than 35 MB. Excel workbooks are read from their first worksheet. CSV input supports comma, semicolon, or tab delimiters.

### Data columns

Column names are matched without regard to capitalization using the aliases below:

| Field | Required | Accepted column names | Used for |
| --- | --- | --- | --- |
| Installation date/time | Yes | `Installed Time`, `Installation Time`, `Installed Date`, `Date` | Monthly, daily, weekly, and hourly analysis |
| Installer | Yes | `Installed By`, `Installer`, `InstalledBy` | Installer rankings and performance |
| Account | No | `Account No`, `Account Number`, `Account` | Unique-account count |
| Subdivision | No | `Sub-Division`, `Sub Division`, `Subdivision` | Subdivision charts and filtering |
| Phase | No | `Phase` | Phase filtering |
| Meter type | No | `Updated Meter Type`, `Meter Type`, `MeterType` | Meter analysis and filtering |

The date/time and installer columns must be present. Other fields are optional; when subdivision, phase, or meter type is absent or blank, records are grouped under **Unspecified**. If the account field is absent, unique-account counts cannot be derived.

For JSON, provide an array of objects, for example:

```json
[
  {
    "Installed Time": "2025-01-15T10:30:00",
    "Installed By": "Alex Morgan",
    "Account No": "10001234",
    "Sub-Division": "ESD-I",
    "Phase": "1PH",
    "Updated Meter Type": "Smart Meter"
  }
]
```

The application also accepts JSON Lines (one JSON object per line) and common object wrappers containing an array under keys such as `data`, `rows`, `records`, or `items`.

## Technology stack

| Technology | Role |
| --- | --- |
| HTML5 | Single-page application structure and semantic controls |
| CSS3 | Responsive dashboard layout, themes, charts layout, and motion |
| Vanilla JavaScript (ES6+) | File ingestion, data normalization, filtering, calculations, and UI behavior |
| [Chart.js](https://www.chartjs.org/) 4.4.4 | Interactive charts and visualizations |
| [SheetJS](https://sheetjs.com/) 0.18.5 | Reading Excel workbooks and CSV data |
| Google Fonts | DM Sans and Space Grotesk typography |
| Browser File API and localStorage | Local file reading and saved theme preference |

The project currently consists of a single `index.html` file. It does not use a JavaScript framework, package manager, build pipeline, or server-side component.

## Privacy and data handling

Installation records are parsed and analyzed in the user's browser and are not sent to an application backend. The page does request third-party resources (libraries from jsDelivr and fonts from Google Fonts); these requests do not include the selected report contents. The selected file is subject to the browser's in-memory processing and file-size limits.

For environments that require fully offline operation or prohibit third-party resource requests, host the library and font assets locally and update the references in `index.html`.

## Project structure

```text
Activity-performance-dashboard/
├── index.html    # Application markup, styles, and client-side dashboard logic
└── README.md     # Project overview and usage documentation
```

## Limitations

- Only the first worksheet in an Excel workbook is analyzed.
- Date-based insights depend on usable values in the required installation date/time column.
- The dashboard does not persist uploaded reports between sessions or provide a server-side data store.
- External CDN and font resources are used by default.

## License

No license file is currently included in this repository. Contact the repository owner for permission and licensing information before redistributing or reusing the project.

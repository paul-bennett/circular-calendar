# Circular Calendar

A single-file, perpetual annual calendar rendered as an interactive SVG wheel. The entire application—HTML, CSS, JavaScript, and SVG—lives in [`circular-calendar.html`](circular-calendar.html) with zero external dependencies.

## Features

- **Perpetual 12-Month, 48-Week Dial**: Displays January through December clockwise starting at 12 o'clock, with each month occupying 1/12 of the circle and subdivided into 4 weeks (`W1`–`W4`). Events wrap seamlessly across the December → January boundary.
- **Non-Overlapping Event Arcs & Milestone Diamonds**:
  - **Events** render as rounded, colour-coded arcs spanning from their start week to end week.
  - **Milestones** render as diamonds with curved side labels.
  - Concentric track packing automatically arranges all arcs, diamonds, and milestone labels so nothing overlaps.
- **Direct On-Diagram Editing**:
  - **Drag** any event arc or milestone diamond around the wheel to move it week-by-week (radial distance stays frozen while dragging and rearranges cleanly on release).
  - **Drag start/end handles** on hovered or selected event arcs to resize their duration.
  - **Click or drag** across the `W1`–`W4` week ring to create a new event spanning those weeks.
  - **Double-click** any event or milestone on the wheel to rename it inline.
- **Categories & Filtering**: Create, rename, recolour, and delete categories (with automatic item reassignment), and filter the wheel using the category pills below the diagram.
- **Today Indicator**: Toggle a crimson radial line from the centre hub to the outer rim marking today's position in the year.
- **Lock Mode**: Lock the calendar to prevent accidental edits across both the diagram and sidebar.
- **JSON Import/Export & Self-Contained HTML Save**:
  - Export or import raw calendar data as `.json` via the **Data** menu.
  - Click **Save** to download a standalone `.html` file with your current dataset embedded in place of the sample data. When the calendar is **Locked**, **Save** downloads a **read-only** `.html` file with all editing controls removed.

---

## Quick Start

No build step, server, or installation is required:

1. Download or clone this repository.
2. Open `circular-calendar.html` directly in any modern desktop or mobile browser.
3. Edit the pre-populated sample calendar, or open **Data → Clear Calendar** to start from a blank wheel.

Changes are saved automatically in your browser's `localStorage` as you work.

---

## Using the Top Bar Controls

| Control | Purpose |
| --- | --- |
| **Title pill** | Click to rename your calendar (also updates the centre hub and downloaded filenames). |
| **Today** | Toggles the red radial line and outer pointer triangle indicating today's date. |
| **Lock / Locked** | Disables all diagram and sidebar edits. While locked, **Save** exports a read-only HTML file. |
| **Data ▾** | Opens the dataset menu: **Import Data…** (JSON), **Export Data** (JSON), **Load Sample Data**, and **Clear Calendar** (two-click confirmation). |
| **Save** | Downloads a standalone `.html` file with your current data embedded. Saves as editable when unlocked, or read-only (no sidebar or edit controls) when locked. |

---

## Hosting on Your Own Site

Because `circular-calendar.html` is a completely self-contained static HTML file with no external scripts, stylesheets, or fonts, you can host it anywhere static files are served (GitHub Pages, Netlify, Cloudflare Pages, S3, Nginx, Apache, or an internal intranet).

### Practical Considerations

1. **Publishing a Read-Only Public / Team Calendar**
   - Edit your calendar locally, click **Lock**, and then click **Save** to generate `<your-title>-readonly.html`.
   - Upload that read-only file to your web server (optionally renaming it to `index.html` if it is the default page for a directory).
   - Viewers will see a clean, full-width circular calendar with hover tooltips, category filter pills, and the **Today** toggle—with all editing controls, sidebar panels, and `localStorage` writes completely removed.

2. **Hosting the Editable Version & Browser `localStorage`**
   - The editable app has no backend database: edits made by a visitor are stored **only in that visitor's own browser `localStorage`**, keyed by the document's `data-snapshot-id` attribute on `#embedded-calendar-data`.
   - Updating the hosted file with a freshly saved `.html` file (from the **Save** button) automatically generates a new `data-snapshot-id`, ensuring returning visitors immediately see your newly published dataset rather than stale `localStorage` from a previous version.
   - If you want multiple people to collaborate on a shared source of truth, keep the exported `.json` file (or saved `.html` file) in Git or shared storage, and use **Data → Import Data…** / **Export Data** or **Save**.

3. **Content Security Policy (CSP)**
   - Everything is embedded inline in one file, so if your web server enforces a strict CSP header, make sure your policy allows:
     - `style-src 'unsafe-inline'` (embedded `<style>`)
     - `script-src 'unsafe-inline'` (embedded `<script>`)
     - `img-src data:` (inline SVG favicon)
     - `connect-src` / `default-src` requires **no** external network access at all; the app works 100% offline.

4. **Renaming to `index.html`**
   - You can freely rename `circular-calendar.html` (or any exported `-readonly.html` file) to `index.html` when deploying to a root directory or GitHub Pages—nothing in the code depends on the filename.

---

## License

Copyright © 2026 Paul Bennett. Licensed under the [Apache License, Version 2.0](LICENSE).

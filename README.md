# InOfficeTracker
An at-a-glance yearly calendar to track in office days
# Office Days Tracker — 2026

A self-contained, single-file web app for tracking how many days you spend in the office across the year. Set a yearly target, log the days you've been in, plan future days, and see at a glance the average number of days per week you need to stay on track.

No installation, no server, no accounts. Just open the HTML file in a browser.

---

## What it does

The app shows the whole of 2026 as a grid of months, weekdays only (Monday–Friday). Each working day is a clickable cell. You set a target number of office days for the year, and the app continuously calculates the pace you need to maintain to hit that target — accounting for weeks you're away.

It's designed for a hybrid working pattern where the requirement is an annual total rather than a fixed days-per-week rule, so a light week now can be balanced by a heavier week later.

---

## Getting started

1. Download `office-days-tracker-2026.html`.
2. Double-click it to open in your default browser (Chrome, Edge, Firefox, Safari — all fine).

That's it. There's nothing to install and it works fully offline.

---

## How to use it

### Setting your target

Enter your annual office-day target in the **Target days / year** box at the top left. Everything recalculates instantly as you change it. The default placeholder is 120 — replace it with your actual figure.

### Logging and planning days

Click any day cell to cycle it through three states:

| Click | State | Colour | Meaning |
|-------|-------|--------|---------|
| 1st | Office day | Green | A day you have actually been (or definitely will be) in the office |
| 2nd | Planned day | Amber | A day you intend to go in but haven't committed yet |
| 3rd | Empty | — | Clears the day |

The distinction matters for the calculations: green days count as logged/actual, amber days count only toward your projected total so you can model scenarios before committing.

### Marking weeks away

Click the week label (e.g. `W12`) at the left of any row to mark that entire week as **away** — holiday, leave, a conference, anything that takes the week out of your in-office calculation. The week greys out, any day markings in it are cleared, and it's excluded from the "working weeks left" count. Click the label again to undo.

### Reading the metrics

The cards along the top give you the live picture:

- **Current week** — the ISO week number today falls in, out of the total weeks in the year.
- **Working weeks left** — weeks remaining in the year, minus any you've marked away.
- **Days needed / week** — the key number. It's the average office days per week you need from here on to hit your target: `(target − days logged) ÷ working weeks left`. If it reads 2.4, you need to average 2.4 office days per week for the rest of the year.
- **Office days logged** — count of green (actual) days.
- **Planned (future)** — count of amber (planned) days.
- **Projected total** — green + amber combined, compared against your target. This is your modelling number: paint in planned days and watch whether the projection lands on, above, or below target.
- **Away weeks marked** — how many weeks you've excluded.

Each month also shows a small day count (`12d`) in its header, summing both office and planned days for that month.

---

## Saving your data

Your data is stored automatically in the browser using `localStorage`. It persists between sessions, so you can close the tab and come back later.

A few things to know about this:

- Data is tied to **the specific browser and device** you use. It won't sync across machines on its own.
- Clearing your browser's site data / cache will erase it.
- Opening the file from a different folder or as a different local path may create a separate store.

To guard against losing data, the app includes a backup mechanism:

- **Export as JSON** — downloads a small backup file (`office-tracker-2026-backup.json`) containing all your days, away weeks, and target.
- **Import from JSON** — restores from a previously exported backup. This is also how you'd move your data to another device: export on one, import on the other.

The **Reset all data** button clears all logged days, planned days, and away weeks (your target is kept). It asks for confirmation first.

---

## Hosting it online (optional)

If you'd like to reach the tracker from any device without carrying the file around, you can host it for free. Because it's a single static HTML file, the easiest options are:

- **Netlify Drop** — drag the file onto <https://app.netlify.com/drop> and you get a live URL in seconds.
- **GitHub Pages** — commit the file to a repo and enable Pages in the settings.
- **Vercel** — import a repo or drag-and-drop via the dashboard.

Note that hosted and local copies keep separate `localStorage`, so use Export/Import to carry data between them.

---

## Technical notes

- **Single file.** All HTML, CSS, and JavaScript live in `office-days-tracker-2026.html`. No build step, no dependencies, no external libraries or network calls.
- **Week numbering** uses the ISO 8601 standard (weeks run Monday–Sunday; week 1 is the week containing the first Thursday of the year). This is why some early-January or late-December days may fall outside the year's first/last full weeks.
- **Dark mode** is automatic, following your operating system's appearance setting via the `prefers-color-scheme` media query.
- **Responsive layout** — the month grid shows four columns on a wide screen and collapses to three, two, or one column as the window narrows, so it's usable on a phone.
- **Privacy** — everything runs locally in your browser. Nothing is sent anywhere; there is no analytics, tracking, or server component.

---

## Customising it

The file is plain, readable HTML/CSS/JS, so it's straightforward to adjust. Common tweaks:

- **Change the year** — update the `YEAR` constant near the top of the `<script>` block (and the page title/heading text).
- **Change the colours** — the green/amber/away colours are set in the `.day-cell.office`, `.day-cell.planned`, and `.day-cell.away` CSS rules.
- **Change the default target** — update the `value="120"` on the target input and the `target: 120` default in the `state` object.

---

## Quick reference

| Action | How |
|--------|-----|
| Set yearly target | Type in the **Target days / year** box |
| Mark an office day | Click a day cell once (turns green) |
| Mark a planned day | Click the same cell again (turns amber) |
| Clear a day | Click a third time |
| Mark a week away | Click the `W##` label on the left of the row |
| Back up your data | **Export as JSON** |
| Restore your data | **Import from JSON** |
| Start over | **Reset all data** |

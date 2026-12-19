# Team Timezone Map

Interactive support team schedule visualization across time zones.

## Features

- Visual 24-hour timeline with UTC columns and each member's local time in the cells
- Four team views: Support team, Technical support team, Support operations team, and Incident specialists
- Live "now" marker across the current hour, refreshed every 30 seconds
- "On shift" coverage row showing the fewest people on shift each hour (red = nobody, amber = one person)
- "Who's on shift" panel for the current hour, or for any hour you click
- Column labels in UTC or in your own time zone
- Editable shift start, end, and lunch time, entered in the member's local time
- Edits are saved only in your browser, marked "Edited", and can be reset per member or per view
- Yellow country labels for time zones that observe daylight saving time (detected automatically)
- Keyboard accessible: tabs, hour columns, edit buttons, and the edit dialog

## Team Views

### Support team

UTC offsets are calculated live from each member's time zone, so they follow daylight saving changes automatically.

1. Mitali (India)
2. Ranjana (India)
3. Luca (Ireland)
4. Aleksandar (Serbia)
5. Tamara (Serbia)
6. Milena (Serbia)
7. Renata (Portugal)
8. Everton (Brazil)
9. Hannes (Brazil)
10. Fede (Argentina)
11. Cesar (Costa Rica)
12. João (Brazil)
13. Marci (Costa Rica)
14. Marco (Costa Rica)

### Technical support team

Mitali, Ranjana, Aleksandar, Renata, Everton, Hannes, João, and Marco.

### Support operations team

Luca, Tamara, Fede, Cesar, and Marci.

### Incident specialists

Mitali, Ranjana, Aleksandar, Tamara, Cesar, João, Marci, and Marco.

## Working Hours

Each shift is 7 hours 40 minutes of work plus a 1-hour lunch break (8 hours 40 minutes in total). Lunch is shown as a striped amber block, 4 hours after the shift starts unless edited.

Default schedules are defined in UTC in `index.html` (the `data` array). Each member's local hours are shown in the member column.

## Daylight Saving Time

Countries whose time zone observes daylight saving time (currently Ireland, Serbia, and Portugal) are highlighted in yellow, with a tooltip explaining the indicator. This is detected automatically from the time zone, so no list needs to be maintained.

## How to Use

1. Open `index.html` in a browser.
2. Select a team view using the tabs.
3. Check the panel above the table to see who is on shift now; click any hour column to check another time.
4. Use the "On shift" row at the bottom to spot coverage gaps.
5. Click **Edit** on a member's row to change their shift or lunch time (in their local time).
6. Edits are saved only in your browser. Use **Reset my edits** to return to the default schedule.

## How to Run Locally

This is a standalone static website, so no installation or build step is required.

### Option 1: Open the file directly

Double-click `index.html`, or open it in your browser from the file system.

### Option 2: Use a local HTTP server

From the project directory, run:

```bash
python3 -m http.server 8000
```

Then open [http://localhost:8000](http://localhost:8000) in your browser. Stop the server with `Ctrl+C`.

### Option 3: Run with Vercel

Install the Vercel CLI if it is not already installed, then run the project from its directory:

```bash
npm install --global vercel
vercel dev
```

Open the local URL shown in the terminal.

## Technical Notes

- The project is a standalone HTML file with inline CSS and JavaScript.
- No build step or external dependencies are required.
- Only edited members are stored in browser `localStorage` (one key per team view), so changes to the defaults in code show up for everyone who hasn't edited that member.
- The table uses UTC columns and displays each member's corresponding local time.

---

Developed by Renata Farago.

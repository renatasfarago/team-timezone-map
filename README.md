# Team Timezone Map

Interactive support team schedule visualization across time zones.

## Features

- Visual 24-hour timeline with UTC reference
- Three team views: Support team, Technical support team, and Support operations team
- Editable work windows for each team member
- Separate browser-persisted schedules for each team view
- Local time display based on each member's UTC offset
- Yellow country labels for countries that observe daylight saving time
- Tooltips explaining the daylight saving time indicator

## Team Views

### Support team

1. Mitali (India, UTC+4.5)
2. Ranjana (India, UTC+4.5)
3. Luca (Ireland, UTC+1)
4. Aleksandar (Serbia, UTC+2)
5. Tamara (Serbia, UTC+2)
6. Milena (Serbia, UTC+2)
7. Renata (Portugal, UTC+1)
8. Juan (Argentina, UTC-4)
9. Hannes (Brazil, UTC-4)
10. Fede (Argentina, UTC-4)
11. Cesar (Costa Rica, UTC-6)
12. João (Brazil, UTC-4)
13. Marco (Costa Rica, UTC-6)
14. Marci (Costa Rica, UTC-6)
15. Everton (Brazil, UTC-4)

### Technical support team

Mitali, Ranjana, Aleksandar, Renata, Juan, Hannes, João, Marco, and Everton.

### Support operations team

Luca, Tamara, Fede, Cesar, and Marci.

### Incident specialists

Mitali, Ranjana, Aleksandar, Tamara, Juan, Cesar, João, Marco, and Marci.

## Working Hours

Each team member's schedule displays a 7-hour-and-40-minute work window, with lunch marked in orange.

The current local schedules include:

- Luca: 04:00-11:40 (Ireland, UTC+1)
- Tamara: 07:00-15:40 (Serbia, UTC+2)
- Milena: 07:00-15:40 (Serbia, UTC+2)
- Fede: 08:10-16:50 (Argentina, UTC-4)
- Hannes: 08:00-16:40 (Brazil, UTC-4)
- Cesar: 07:00-15:40 (Costa Rica, UTC-6)
- Marci: 09:00-16:40 (Costa Rica, UTC-6)

## Daylight Saving Time

The following countries in the roster observe daylight saving time:

- Ireland
- Serbia
- Portugal

These countries are highlighted in yellow in the interface, with a tooltip explaining the indicator. India, Argentina, Brazil, and Costa Rica do not currently observe daylight saving time.

## How to Use

1. Open `index.html` in a browser.
2. Select a team view using the tabs.
3. Click a team member's name to edit their work window.
4. Changes are saved automatically in the browser for the selected team view.
5. Green cells represent working hours; orange cells represent lunch.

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
- Schedule data is stored in browser `localStorage`.
- The table uses UTC columns and displays each member's corresponding local time.

---

Developed by Renata Farago.

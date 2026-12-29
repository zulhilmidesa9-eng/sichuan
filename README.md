# Sichuan in Winter — The Healink

A responsive, single-page travel website created from the supplied **WINTER TRIP SICHUAN THE HEALINK.pdf**.

## Features

- Responsive layout for desktop and mobile
- Eight day-by-day itinerary tabs
- Quick Google Maps searches for each destination
- Copy trip summary, daily itinerary and travel reminders
- Preparation checklist saved in the browser
- Downloadable `.ics` calendar file
- Print / save as PDF
- Official China arrival-card link from the source guide

## Publish with GitHub Pages

1. Create a new GitHub repository (for example, `sichuan-winter-trip`).
2. Upload `index.html`, `README.md`, and the complete `assets/` folder to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. GitHub Pages will show the website URL in the Pages settings once deployment finishes. It usually follows this format: `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Local preview

Open `index.html` in a modern browser. For the best experience, use a local static server, for example:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Source notes

- The trip overview is presented as **14–21 January 2027**, because the itinerary shows arrival in Kuala Lumpur on 21 January even though the cover shows 14–20 January.
- Transit airport names and some destination details are obscured in the supplied PDF and are intentionally left unspecified.
- The source PDF includes an insurance page but no readable policy details; the site does not invent coverage or contact information.
- Check the airline booking, local transport and attraction information for the latest details before travel.

# Highland Escape — Weekend Itinerary + Poll

A cinematic single-page experience for planning a group hill station trip.  
Ooty Classic Weekend vs Kodaikanal Offbeat Escape — scroll through the itinerary, vote for your destination.

## Features
- Cosmic scroll experience: clouds → galaxy → meteor shower → constellations
- Ooty / Kodaikanal itinerary toggle
- Live group poll with Google Sheets backend
- Duplicate vote prevention (by device + by name)
- Live standings visible before voting

## Stack
- Pure HTML/CSS/JS — zero dependencies, zero build step
- Google Apps Script as the poll backend
- Vercel for hosting

## Deploy
1. Push this repo to GitHub
2. Import to Vercel — it auto-detects static
3. Done. Share the URL.

## Poll Backend
Votes are written to Google Sheets via Apps Script.  
The Sheets URL is embedded in `index.html` → search for `SHEETS_URL`.

To update the Apps Script (if you redeploy it):
1. Replace the `SHEETS_URL` value in `index.html`
2. Push to GitHub → Vercel auto-redeploys

## Local testing
Just open `index.html` in a browser. Votes save to localStorage.
The Google Sheets push also fires from localhost — it will work.

## Admin
Press `Shift + R` anywhere on the page to see live vote counts.

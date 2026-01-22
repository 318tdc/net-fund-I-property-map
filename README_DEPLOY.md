# Net Fund I — Clean Mobile Asset Map (Leaflet + OpenStreetMap)

This package contains:
- `index.html` (the map app)
- `properties.json` (your property dataset)

## Why this is reliable on mobile
This is a standard web map (Leaflet + OpenStreetMap). Popups are rendered by the page (not Google My Maps),
so they do not produce "_toggle/no source data_" behavior on mobile.

## Google Maps link per property
Each popup includes an **Open in Google Maps** link, which opens the Google Maps app on most phones.

## Hosting (free)
Any static host works. Two easy options:

### Option A — Netlify (fastest)
1. Create a folder containing:
   - `index.html`
   - `properties.json`
2. Drag-and-drop the folder into Netlify
3. Share the resulting URL

### Option B — GitHub Pages
1. Create a repo
2. Upload `index.html` and `properties.json` to the repo root
3. Settings → Pages → Deploy from branch → `main` / root
4. Share the resulting URL

## Geocoding note (important)
Pins are created by geocoding addresses using the public OpenStreetMap Nominatim service.
- Requests are throttled to ~1/second
- Results are cached per device in `localStorage`

For light usage and a small portfolio, this is typically fine.

If you expect high traffic or want instant pins for every user, the professional approach is:
- pre-geocode once (store lat/lng in `properties.json`), or
- use a paid geocoder with an API key.

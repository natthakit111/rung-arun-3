# Rung Arun 3 Neighborhood Guide — Source handoff

Exported 19 December 2026 from published Site source version 3. Original public URL: https://rung-arun-3-neighborhood-guide.atomicmanta64.chatgpt.site

## Run locally
This is a static HTML/JavaScript project. In this folder run:

    python3 -m http.server 8000

Open http://localhost:8000 in a browser. External network access is needed for Leaflet, OpenStreetMap tiles and Google Maps links. No account credentials or API keys are included.

## Files
- index.html: page structure, CSS and external Leaflet references.
- app.js: places, language strings, map and search interactions.

## Development
Work on this independent copy, preferably a private repository under the company's account. The current project reference coordinate is at village level, not a verified house-level pin. Existing data, coordinates, distances and hours need independent verification before adding or changing entries. This export does not grant permission to edit the current ChatGPT-hosted site. Do not publish over the existing live website or change its URL/QR without owner approval.

Target: harmonize with Royal View (https://neighborhood-map-sigma.vercel.app) and Karnkanok Ville 11 (https://karnkanok-neighborhood-guide.vercel.app); 10 languages, verified place data, category filters, map pins, 2/5 km rings, driving estimates, favorites, copyable itinerary and tenant summary, sources and last-checked date. Current source is the existing 5-language version, not the upgraded target.

# Vehicle Registry

A small web app for registering and finding residents' vehicles by flat, built for a residential society gate.

## Features

- **Flat-wise gate search:** pick a tower and flat to see the vehicles registered to it.
- **Resident details per flat:** name and contact number stored against each flat.
- **Vehicle records with photos**, including iPhone HEIC/HEIF photos (converted in the browser).
- **Photo library or camera** selection when adding a photo.
- **Soft vehicle limit** per flat that warns instead of blocking.
- **Dark theme by default**, remembered between visits.
- Handles Firebase load errors without leaving an endless spinner.

## Tech stack

React 18, Vite, Firebase (Firestore), `heic2any`. Deployed on Netlify.

## Getting started

```bash
npm install
npm run dev      # local dev server
npm run build    # production build
npm run lint
```

You need your own Firebase project. Add its web configuration in `src/firebase.js` and deploy the Firestore rules and indexes (`firestore.indexes.json`, `firebase.json`). Do not commit real credentials or private data.

## Project layout

- `src/components/` : `VehicleRegistry`, `FlatView`, `GateLookup`, `VehicleForm`, `VehicleCard`, `Plate`, `PhotoThumb`
- `src/storage/` and `src/utils/` : Firestore access, flat and image helpers
- `docs/` : project notes

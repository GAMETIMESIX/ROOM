# ROOM

ROOM is a pocket listening-party experience. This repository contains the current room-environment prototype.

## Current prototype
- Fixed isometric room view; no camera rotation.
- Miniature listening venue with walls, windows, floor, city backdrop, stage, ring light, speakers, and ambient haze.
- Lighting presets: soft white, red, blue, and dark.
- Tap either speaker to toggle its visual playback state.
- Responsive layout for desktop and mobile.

## Current scope
This pass intentionally focuses on the room itself. There are no characters or audience yet. Speaker interaction is visual only; real audio playback, shared rooms, accounts, and event hosting are not connected yet.

## Run locally
Open `index.html` in a browser. Service-worker installation requires HTTPS or localhost.

## Deploy
GitHub Pages deployment is configured through `.github/workflows/deploy-pages.yml`.

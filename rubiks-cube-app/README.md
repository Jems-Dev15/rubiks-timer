# CubeLab — Rubik's Cube Speedcubing Studio

A browser-based 3×3 speedcubing workspace built with HTML, CSS and vanilla JavaScript.

## Run
Open `index.html` in a modern browser. For best results, use a local static server (for example VS Code Live Server). Chart.js, Font Awesome and Cube.js are loaded from CDNs, so an internet connection is required for those libraries. Solve history, timer and preferences are stored in browser LocalStorage.

## Features
- Competition-style timer with Spacebar hold-to-ready, release-to-start and press-to-stop.
- Automatic scramble generation, copy and refresh.
- Persistent solve history, penalties, filtering, sorting and CSV/JSON export.
- Ao5/Ao12, personal records, charts and practice activity.
- Cube facelet editor and Cube.js two-phase solver integration.
- Dark/light theme and timer preferences.

## Notes
- Browser LocalStorage is specific to the browser and device. Clearing site data removes saved solves.
- The solver uses the Cube.js two-phase solver API and needs the Cube.js CDN script to load.
- Inspection mode is retained as a preference; the current timer workflow does not yet enforce a 15-second inspection countdown.
- The facelet editor is a 2D net for reliable sticker editing; the solving interface displays the computed move sequence and step playback.

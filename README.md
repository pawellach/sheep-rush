# Sheep Rush 🐾

A playful browser game: guide a border collie and herd all 12 sheep through the meadow gate.

## Play
- **WASD / Arrow keys** — move the dog
- **Space** — bark and scatter nearby sheep
- **Shift** — sprint (uses energy)
- **Touch** — drag on the field to steer; use on-screen controls on mobile

Sheep flock together, avoid collisions, react to the dog's proximity and move toward the open gate. Keep a little distance: crowding the flock makes sheep panic and scatter.

## Run locally
No build step or package install is required. Run `python -m http.server 8000` in this folder and visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select `main` and `/ (root)`, then save.
4. The game will be available at https://pawellach.github.io/sheep-rush/.

## Files
- `index.html` — responsive game shell and HUD
- `style.css` — visual design and mobile layout
- `game.js` — rendering, controls, flock AI, scoring and level flow
- `assets/meadow-bg.svg` — illustrated meadow background

## License
MIT. See `LICENSE`.
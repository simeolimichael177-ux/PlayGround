# Repository notes

- This is a dependency-free static browser game: `index.html` loads `style.css` and `game.js`; gameplay and canvas rendering live in the latter. There is no package manifest or configured test/lint suite.
- To serve through the OMGithub runtime, use `./start.sh`; it requires `RUNTIME_DIR` to point to the runtime scripts. For a simple local preview, serve the repository root over HTTP (for example, `python3 -m http.server 3000`) rather than opening the page as a file.
- Keep the game usable on mobile: preserve responsive layouts, safe-area spacing, and touch controls alongside keyboard controls.
- Browser preview guidance in `Agents.md` about Pascal, WebGPU, and port 3002 is stale and does not apply to this canvas game; use the actual static-game UI and verify rendered gameplay instead.

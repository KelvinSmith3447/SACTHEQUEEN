# Queen's Gambit — Chess game review

A no-build, static Chess.com game review app hosted on GitHub Pages. Search public Chess.com archives, replay legal positions from PGN, navigate by move, and run in-browser Stockfish analysis.

## Use it

1. Open the published GitHub Pages URL.
2. Enter a Chess.com username and choose **Find my games**.
3. Select a game in the archive list. Use the move list, on-screen controls, or Left/Right/Home/End keys to navigate.
4. Stockfish runs in a Web Worker when the browser can load the engine script. The green board arrow is based on the engine's returned best move.

## Publish with GitHub Pages

In repository **Settings → Pages**, choose **Deploy from a branch**, select `feature/chess-game-review`, and choose `/(root)`. Save and allow GitHub Pages to publish. The site entry point is `index.html`.

## Notes and limitations

- Chess.com public profile and archive endpoints are accessed from the browser. The app displays API/network errors rather than substituting sample games.
- `chess.js` validates PGN and reconstructs every position from the initial position and legal move history, preserving castling, en passant, and promotions.
- Stockfish 16 is loaded from jsDelivr in a dedicated worker. Availability depends on browser network policy and the CDN. If it does not load, navigation remains usable, while evaluation, arrows, and engine-derived classifications are intentionally not fabricated.
- Full-game analysis evaluates positions sequentially at a capped depth to avoid saturating the browser. Book labels are not fabricated; an ECO code displays the available opening label, but no move is marked Book without a verified opening database.
- Accuracy is a transparent, approximate score based on this app's engine-loss thresholds, not Chess.com's proprietary accuracy/classification system.
- Fonts and engine/chess library use third-party CDNs. An internet connection is required.

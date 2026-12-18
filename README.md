# BuildIt

An original 3D brick-building game by Lime Lizard Games. Eight guided sets, a free-build studio and a local collection. All assets are included. There are no analytics, accounts, build tools or remote runtime dependencies.

## Play

Choose a set from the library. Match the blue guide to a piece in the tray. Drag the piece onto the guide or select it and tap the guide or **Place piece**. Use **Hint** to see the right choice. Drag the scene to rotate, scroll to zoom or use the view buttons. The number keys select tray slots. The arrow keys turn the model.

Free Build has a 16 × 16 base, 13 colors and eight brick sizes. Tap a stud to place a brick, press R to turn the selected brick and use the trash tool to remove bricks. Bricks require support. A board can hold 500 bricks up to 24 layers high. Save a transparent PNG of a custom build or a finished set from the current viewing angle.

Progress, one free-build board, sound, hints and favorites use local storage on the current site and browser. Clearing site data deletes them. Undo history ends when you leave the build. Guided pieces can represent a small assembly such as a wheel or a flower. The designs are virtual models, not physical construction instructions.

## Run locally

Run `python3 -m http.server 8080` in the repository root and visit [localhost](http://localhost:8080/). The browser needs HTTP to load the JavaScript modules.

## Files

- `sets.js` defines each model in assembly order. Keep piece order stable across releases to preserve saved progress.
- `view.js` projects the 3D meshes, shades them and resolves pointer hits in a depth buffer.
- `game.js` handles guided placement, board state, input, history and image export.
- `app.js` handles navigation, the set library, persistence, settings and sounds.
- `art/` holds model renders and original vector art. The Outfit typeface is distributed under the SIL Open Font License in `OFL.txt`.

The repository root is a static GitHub Pages site. The custom hostname is `buildit.limelizardgames.com`.

# Christmas Experience

A self-contained interactive Christmas scene for the smallprogram collection.

## Run it

Open a terminal from the repository root and start a local web server:

    python -m http.server 8000

Then visit http://localhost:8000/Christmas-Experience/.

The page loads Three.js and its post-processing modules from jsDelivr, and the typefaces from Google Fonts. An internet connection is required for those CDN resources.

## Interactions

- Drag anywhere on the scene to rotate the tree.
- Use the mouse wheel or trackpad to zoom.
- Click a bauble for a small particle burst and a festive wish.
- Click the star to trigger the aurora and fireworks.
- Click a present to open a little surprise.
- Use the dock to toggle lights, snowfall, aurora, generated ambient chimes, and fullscreen.
- Press Space for a celebration, L for the lights, A for the aurora, and Esc to reset the camera.

Music is synthesized in the browser with the Web Audio API. It starts only after the user presses the Music control.

## Implementation

- One HTML file: inline CSS, UI, scene construction, and interaction logic.
- Three.js 0.170.0 via CDN, with Unreal Bloom post-processing.
- No downloaded images, audio tracks, or copied project assets. The tree, ornaments, presents, snow, and fireworks are generated in the scene.
- The visual design and interaction logic are original for this project.

A modern browser with WebGL and ES module support is recommended.

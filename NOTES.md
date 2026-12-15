# Inkform: project note

## Milestones
- Stage 1 (done): white page, free draw, eraser, text, pan/zoom, undo/redo, autosave, PNG export, light/dark theme, offline PWA.
- Stage 1.5 (done): pencil, pen, soft brush, calligraphy, watercolour, highlighter; rectangle/circle/triangle; line/arrow; fill bucket; lasso + select/move/resize/rotate; layers; ruler; grid; colour picker. All live in the ⋮ side drawer. Grid and ruler are off by default; the page stays white.
- Stage 2 (next): named projects (save/load/rename), export options.
- Stage 3 (planned): 2D to 3D conversion: extrude, inflate, revolve; rotate and light; bundled Three.js, no CDN.

## Architectural decisions
- Multi-file PWA (index.html, sw.js, manifest, icons) because offline install needs a service worker. All app code lives in index.html.
- Drawing is stored as vector objects (strokes = point lists, text = position + string), not pixels, so Stage 3 can convert them to 3D.
- Eraser removes whole strokes/text it touches (keeps vector data clean).
- Every object has an id (i) and layer (l). Shapes are stored as point lists (closed: z:1, arrow: ar:1, fill: f, brush: b), so they stay convertible to 3D. Layer state is part of undo history.
- Autosave to localStorage key "inkform.v1".

## Known issues / limits
- Text is single-line only.
- Touch pinch-zoom and two-finger pan are untested on a real device.
- Eraser removes whole objects, not parts of a stroke.
- Fill bucket fills one closed shape (or a stroke that loops back on itself), not areas enclosed by several separate strokes.
- Ruler holds a stroke straight only if it starts on the ruler's edge.
- Selection box for rotated text is approximate.

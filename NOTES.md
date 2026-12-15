# Inkform: project note

## Milestones
- Stage 1 (done): white page, free draw, eraser, text, pan/zoom, undo/redo, autosave, PNG export, light/dark theme, offline PWA.
- Stage 1.5 (done): pencil, pen, soft brush, calligraphy, watercolour, highlighter; rectangle/circle/triangle; line/arrow; fill bucket; lasso + select/move/resize/rotate; layers; ruler; grid; colour picker. All live in the ⋮ side drawer. Grid and ruler are off by default; the page stays white.
- Stage 1.6 (done): fixed 100% page (zoom removed on purpose), page colour (saved, undoable, used by export), more shapes (diamond, pentagon, hexagon, star, heart, cross, block arrow).
- Perf: debounced autosave, cached canvas while drawing, rAF-throttled redraws, dpr capped at 2. After drawing a shape the tool switches to Select.
- Project file: ⋮ → Save project downloads a .json (objs, layers, bg); Open project loads one (undoable).
- Frames: each frame is its own page (objs, layers, bg) with its own undo history; project file v2 stores all frames. Merge builds a new frame, one layer per source frame (overlay / side by side / stacked down).
- Stage 2 (next): named projects inside the app (list/rename), more export options.
- Stage 3 (planned): 2D to 3D conversion: extrude, inflate, revolve; rotate and light; bundled Three.js, no CDN.

## Architectural decisions
- Multi-file PWA (index.html, sw.js, manifest, icons) because offline install needs a service worker. All app code lives in index.html.
- Drawing is stored as vector objects (strokes = point lists, text = position + string), not pixels, so Stage 3 can convert them to 3D.
- Eraser removes whole strokes/text it touches (keeps vector data clean).
- Every object has an id (i) and layer (l). Shapes are stored as point lists (closed: z:1, arrow: ar:1, fill: f, brush: b), so they stay convertible to 3D. Layer state is part of undo history.
- Autosave to localStorage key "inkform.v1".

## Known issues / limits
- Text is single-line only.
- Two-finger pan is untested on a real device. Use "Recentre page" in the drawer if the page is panned away.
- Eraser removes whole objects, not parts of a stroke.
- Fill bucket fills one closed shape (or a stroke that loops back on itself), not areas enclosed by several separate strokes.
- Ruler holds a stroke straight only if it starts on the ruler's edge.
- Selection box for rotated text is approximate.

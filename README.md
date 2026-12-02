# lot-lines

Annotate an aerial photo with property boundaries, parking markers, and
trail/footpath overlays. Self-contained single-file web app — one `.html` with
React, the aerial image, and all logic inlined.

## Use

Open the GitHub Pages URL for this repo, or double-click `index.html`.

- **Annotations** — opens the annotations editing panel.
- **Load image…** — swap in any aerial photo from your computer (stored in
  browser localStorage, ~5 MB cap per browser).
- **Load JSON… / Save .json** — portable annotation sets to share across
  browsers and devices, or to use the same geometry on a different photo.
- **Download PNG / Print** — export or print the annotated map.

### Marker types

Each marker can be switched between:

- **Box** — resizable, rotatable rectangle with a glyph (e.g. "P").
- **Area** — multi-vertex closed polygon (like the property line).
- **Trail** — open smooth path for footpaths, driveways, or waterways.

Drag vertices to adjust; double-click an edge midpoint to add a vertex;
right-click a vertex to delete.

### Persistence

Edits save automatically to the browser's localStorage. To share annotations
across devices or back them up durably, use **Save .json** and commit the
exported JSON to this repo.

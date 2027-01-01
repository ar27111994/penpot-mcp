# Field Notes: Verified Pitfalls (self-hosted Penpot 2.17–2.19)

These pitfalls were observed live through the official MCP server on a self-hosted Docker instance.
Each one names the version it was seen on. Re-probe it once on your instance before you build a
workaround on it: Penpot fixes plugin-API bugs in patch releases. The notes were checked against the
official `CHANGES.md` and `plugins/CHANGELOG.md` up to Penpot 2.20.2; entries that later releases
changed say so.

Read this before any long `execute_code` session that imports SVG, builds components, or reorganises
pages.

## Table of Contents

1. Bridge & session behaviour
2. Tokens
3. Libraries, colors, typographies
4. SVG import
5. Pages & files
6. Drawing values
7. Verifying results

---

## 1. Bridge & session behaviour

- **A failed `execute_code` call leaves partial state** (2.17.2). Say a call creates a board and then
  dies at its third shape on an invalid value. The board already exists. A blind retry creates a second
  board with the same name, and later `find(name === …)` picks the wrong one. After any failure, read
  the page, delete the leftovers, then retry.
- **A bridge timeout (120 s) is not a failure** (2.17.2). A call with `remove()` answered 6 s after the
  timeout, and the container log showed that the follow-up call succeeded too, though its answer never
  arrived. After a timeout, read the state before you repeat anything. The limit is
  `PENPOT_MCP_TOOL_TIMEOUT_S` (default 120); since 2.20 each call also waits up to 30 s for layout and
  60 s for the save inside that budget.
- **Since 2.20 a successful `execute_code` means the change was saved** (#12577): the call waits for the
  save and fails when the save fails or the backend rejects and rolls back the changes. On 2.19 and
  earlier a call could report success for writes that never reached the server.
- **`file.saveVersion(label)` timed out over the bridge** (2.17.2), and nothing appeared in
  `findVersions()` afterwards. A 2.18.4 backend fix made saving a version fast (#12404), so it may work
  now. The reliable restore point is the backend RPC `create-file-snapshot` (see SKILL.md, "What the
  plugin API cannot reach").
- **`high_level_overview` is not a health check.** It answers from static server text while the plugin
  is disconnected or the `userToken` is missing. Probe the connection with a one-line `execute_code`.

## 2. Tokens

Working on 2.17.2: `TokenTheme.addSet(set)` propagates, and `shape.applyToken(token, ['fill'])` binds
(`shape.tokens = { fill: "<name>" }`); the inactive-set fixes landed in 2.17.0 (#10070, #10071). Older
notes that tell you to hard-code `resolvedValue` are obsolete.

- **The creation APIs take one object argument:** `set.addToken({ type, name, value })`,
  `catalog.addSet({ name })`, `catalog.addTheme({ group, name })`. Called with positional arguments,
  `addToken` used to return `{}` and create nothing, with no exception (≤ 2.16).
- **New sets start inactive.** While the *source* set of a reference like `{color.brand.primary}` is
  inactive, its `resolvedValue` is `null`. The reference is not broken, only unresolved. Turn the set on
  with `set.toggleActive()`, or create it active with `catalog.addSet({ name, active: true })`.
  Toggling a set directly deactivates all themes, and the UI then shows "Custom".
- **Hex values come back lower-case.** If you write `#001F3F`, you read back `#001f3f`. Compare with
  `toLowerCase()`.

## 3. Libraries, colors, typographies

- **`LibraryColor.name` holds only the last path segment.** Created as `'Brand / Navy'`, it reads back as
  `name = 'Navy'`, `path = 'Brand'`. Compare `path` and `name` separately.
- **Create typographies with `typo.setFont(font, variant)`**, not by assigning `fontFamily`. Only
  `setFont` keeps `fontId` correct (`gfont-…`). A file can carry `fontFamily = 'Inter'` next to a
  stale `fontId = 'sourcesanspro'`.
- **Component naming:** see the warning under "Create library component" in `penpot-api-patterns.md`.
  `name` appends to the path, `createComponent` prefixes the main shape's name, and a rename renames
  the main instance.
- **Renaming variant components inside a VariantContainer can drop them from
  `library.local.components`** (≤ 2.16). The variants stay on the canvas but vanish from the asset
  panel. Rename the container, not its children, or re-check the listing afterwards.

## 4. SVG import

- **`penpot.createShapeFromSvg(svgString)`** returns a Group with an invisible child
  **`base-background`** that holds the viewBox size. **Do not remove it.** Without it the box shrinks to
  the path bounds, so every icon ends up a different size (48×48 → 31×21).
- **`stroke-width` is not scaled by `transform="scale(n)"`** (self-hosted 2.17–2.19; the exact
  version was not recorded). The geometry scales and the stroke stays raw (0.08 instead of 3.84), so
  the icons look hairline. Scale the numbers when you generate the SVG, and do not use a transform.
- **Gradients and `clipPath` do not survive the import** (2.17.2). `fill="url(#grad)"` arrives as an
  empty `fills: []`, so the shape is invisible. `<defs>` stays behind as an unlinked `svg-raw` block.
  Resolve them before importing: replace a gradient with a solid stop and apply the real gradient
  afterwards via `shape.fills`. Removing a `clip-path` changes the artwork, because the clip hides the
  geometry outside it: flatten the clipped result into plain paths first (for example in the tool that
  made the SVG), or rebuild the clip as a mask in Penpot.
- **Convert `rgba(...)` to hex plus `fill-opacity` / `stroke-opacity`** before importing.
- **Graphics drawn by JavaScript are missing from saved HTML.** A mock-up that fills an empty `<svg>`
  via `innerHTML` at runtime has nothing to import. If the generator only builds strings, run it in
  Node with a stubbed `document.getElementById` and import the result.
- **`penpot.generateMarkup([shape], { type: 'svg' })` is no export path back out.** A 24×24 icon came
  out as 25 KB, wrapped in `frame-container-*` groups with matrices.
- `createShapeFromSvgWithImages(svg)` (async; in the plugin types since at least 2.15) also embeds
  referenced images. Up to 2.19, this call, `createShapeFromSvg()` and `component.instance()` put the
  new shape inside the board that covers (0, 0); since 2.20 they create it at the page root (#12086).

## 5. Pages & files

- **Cross-page moves:** see "Move shapes between pages" in `penpot-api-patterns.md` (cross-page
  `appendChild` throws on 2.17.0 and later; the temporary-component transfer is described there).
- **Pages cannot be reordered through the API** (types through 2.20). New pages land at the end. Use a
  number prefix in the name, and let the user drag pages into their final order.
- **`File.name` is read-only** (`Cannot set property name … which has only a getter`, still `readonly`
  in the 2.20 types). `Page.name` is writable. To rename a file, assign `name` on a `penpotMgmt` file
  (2.20+) or use the backend RPC `rename-file`.
- **`export_shape` with `'selection'` throws** when nothing is selected (`Cannot read properties of
  undefined`). Always pass a shape ID.
- **`export_shape` can start failing mid-session** (2.17.2). After the component registration, the same
  shape ID returned `locator.waitFor: Timeout` / HTTP 500. Verify structurally, and treat exports as a
  bonus.

## 6. Drawing values

- **8-digit hex is rejected:** `strokeColor: '#00000022'` → `Value not valid … Code: :strokes`. Put
  alpha into `strokeOpacity` / `fillOpacity`.
- **Since 2.19 the plugin API applies the same validation rules as the UI** (#11586). Values the UI
  refuses now throw instead of being stored. Read the error and do not retry with the same value.
- **Exports after an upgrade change format.** 2.19 added per-side stroke widths, and its file
  migrations rewrite stroke data (for example, migration `0031` moves applied stroke-width tokens onto
  the four per-side attributes). In a diffed backup that is a format migration, not a design change.
  Per-side widths exist only on boards and rectangles; other shapes reject them.

## 7. Verifying results

- Do not compare by exact name or hex. Normalise case, and split `path` from `name`.
- Reach a component's main instance with `comp.mainInstance()`, and a component from a shape with
  `shape.component()`.
- After a structural rebuild, count what you expect (pages, components per path, tokens per set) and
  return the counts from the same call. Up to 2.19, Penpot reported success on writes that did not land;
  since 2.20 a failed or rolled-back save fails the call, but counts still catch logic mistakes.

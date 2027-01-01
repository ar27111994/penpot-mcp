# Penpot API Patterns

Concrete JavaScript for `execute_code`, critical gotchas, font/typography constraints, interactions, animations, discovery, positioning, visual effects, and component checklists.

## Table of Contents

1. [Always Check Connection First](#1-always-check-connection-first)
2. [Core API Reference](#2-core-api-reference)
3. [CRITICAL API Gotchas](#3-critical-api-gotchas)
4. [Page Management API](#4-page-management-api)
5. [Library Creation API](#5-library-creation-api)
6. [Token API](#6-token-api)
7. [Font & Typography Constraints](#7-font--typography-constraints)
8. [Visual Effects: Fills, Gradients, Blur & Glassmorphism](#8-visual-effects-fills-gradients-blur--glassmorphism)
9. [storage Global: Cross-Call State](#9-storage-global-cross-call-state)
10. [Idempotency Helpers](#10-idempotency-helpers)
11. [Design System Discovery](#11-design-system-discovery)
12. [Board Positioning](#12-board-positioning)
13. [CSS Export](#13-css-export)
14. [Interactions, Flows & Animations](#14-interactions-flows--animations)
15. [Validation Patterns](#15-validation-patterns)
16. [Platform Layout Templates](#16-platform-layout-templates)
17. [Default Design Tokens (Fallback)](#17-default-design-tokens-fallback)
18. [Component Checklists](#18-component-checklists)

---

## 1. Always Check Connection First

```javascript
// execute_code
return {
  file: penpot.currentFile?.name ?? null,
  page: penpot.currentPage?.name ?? null,
};
```

- Succeeds → server and plugin connected. Skip setup. Proceed to task.
- `file: null` → the plugin is connected from the dashboard (2.20+, where the MCP plugin stays
  active outside files). Ask the user to open the file, or open it through `penpotMgmt`.
- `penpot_api_info` / `high_level_overview` are **not** a connection test: they answer from static
  server text while the plugin is disconnected or the `userToken` is missing.
- Fails → ask: "The Penpot MCP server doesn't appear connected. Is it running? I can help troubleshoot or guide setup."
- Only walk through setup if user confirms it's not installed.

---

## 2. Core API Reference

All code runs via `mcp__penpot__execute_code`.

### Read operations

```javascript
// Page structure (current page)
penpotUtils.shapeStructure(penpot.root);
penpotUtils.findShapes((s) => s.type === "text", penpot.root); // predicate-based
penpotUtils.findShapes((s) => s.name.startsWith("icon"), penpot.root);
penpotUtils.findShapes(() => true, penpot.root); // all shapes on current page
penpotUtils.findShape((s) => s.name === "target"); // ← singular, returns first match

// Find by ID
penpotUtils.findShapeById("uuid-string");

// Library reads
penpot.library.local.components;
penpot.library.local.colors;
penpot.library.local.typographies;
penpot.library.local.tokens; // TokenCatalog
penpot.library.local.tokens.sets; // TokenSet[]
penpot.library.local.tokens.themes; // TokenTheme[]

// File context
penpot.currentPage; // Page | null
penpot.currentFile; // File | null
penpot.root; // root Shape of current page

// Interactions on a shape
const board = penpotUtils.findShape((s) => s.name === "Home");
board.interactions; // Interaction[]
```

### Create shape operations

```javascript
const board = penpot.createBoard();
const rect = penpot.createRectangle();
const text = penpot.createText("Hello"); // returns Text | null
if (!text) return { error: "createText returned null" };
const ellipse = penpot.createEllipse();

// Layout on a container
board.addFlexLayout();
board.addGridLayout();

// Z-ordering (NOT appendChild for ordering)
parent.insertChild(0, shape); // index 0 = bottom of stack
parent.appendChild(shape); // appends without z-order control
```

### Modify shape operations

```javascript
// SIZE — always resize(), never direct assignment
shape.resize(400, 300); // ✅
shape.width = 400; // ❌ READ-ONLY

// POSITION
// Top-level shapes (boards on page root): direct assignment WORKS
board.x = 100;
board.y = 200; // ✅ for root-level shapes
// Parented shapes: use utility
penpotUtils.setParentXY(shape, 100, 200); // ✅ for children

// Text grow behavior (MUST reset after every resize)
text.resize(200, 0);
text.growType = "auto-height"; // 'auto-width' | 'auto-height' | 'fixed'

// Fills (solid color)
shape.fills = [{ fillColor: "#3451B2", fillOpacity: 1 }];

// Typography on a text layer
text.fontFamily = "Inter";
text.fontSize = String(16); // always string for safety
text.fontWeight = "400"; // always string
text.lineHeight = String(1.5); // always string
text.letterSpacing = "0";

// Flex layout
const layout = board.addFlexLayout();
layout.dir = "row"; // 'row' | 'column' | 'row-reverse' | 'column-reverse'
layout.gap = 16;
layout.padding = { top: 16, right: 16, bottom: 16, left: 16 };
layout.justifyContent = "center"; // 'start' | 'center' | 'end' | 'space-between'
layout.alignItems = "center"; // 'start' | 'center' | 'end' | 'stretch'

// Visual effects
shape.opacity = 0.9;
shape.blendMode = "multiply"; // 'normal' | 'multiply' | 'screen' | 'overlay' | ...
shape.borderRadius = 20;
shape.hidden = false;
```

### Clone and remove

```javascript
const clone = shape.clone(); // clones to same parent
shape.remove(); // removes shape from current page
// ⚠️ remove() is unreliable across MCP calls (see SKILL.md §3): removed shapes
// can reappear in later structural reads. Treat cleanup as best-effort and
// verify structurally in a subsequent call before relying on it.
interaction.remove(); // removes specific interaction
```

### Plugin data (persistent metadata per shape/page/library)

```javascript
// Shape-level
shape.setPluginData("my-key", "my-value");
shape.getPluginData("my-key");
shape.getPluginDataKeys();

// Library-level (file-wide metadata)
penpot.library.local.setPluginData("spec", JSON.stringify(payload));
penpot.library.local.getPluginData("spec");

// Page-level
page.setPluginData("role", "foundations");

// Shared across plugins (namespace required)
shape.setSharedPluginData("design-system", "token", "color.primary.500");
```

### Community plugin boundaries

The Penpot MCP Server runs through the Penpot MCP plugin and exposes the Penpot Plugin API. Do not assume it can list installed community plugins, install plugins, launch another plugin, or call another plugin's private UI/API. The documented plugin API supports file content, libraries, comments, user data, and plugin/shared plugin data according to the active plugin's manifest permissions; it is not a general installed-plugin automation bus.

Safe coordination pattern:

1. Use MCP to inspect the file first.
2. If a task appears to need a community plugin, check only for file-visible evidence such as generated layers, library assets, comments, or namespaced shared plugin data.
3. If the user provides an installed-plugin inventory, treat it as user-provided context and choose a plugin only when the task clearly maps to that plugin's stated capability.
4. If the plugin must run, ask the user to confirm the exact installed plugin and whether they want it used.
5. Ask the user to run that plugin manually when it requires its own UI or permissions, then re-inspect the file with MCP.
6. Never browse, search, or install plugins from an agent loop unless the user explicitly requested plugin discovery or installation.

---

## 3. CRITICAL API Gotchas

| Property / Behaviour                        | Status                    | Correct Approach                                   |
| ------------------------------------------- | ------------------------- | -------------------------------------------------- |
| `shape.width` / `shape.height`              | ❌ READ-ONLY              | `shape.resize(w, h)`                               |
| `shape.parentX` / `shape.parentY`           | ❌ READ-ONLY              | `penpotUtils.setParentXY(shape, x, y)`             |
| `shape.x` / `shape.y` for parented shapes   | ❌ READ-ONLY              | `penpotUtils.setParentXY(shape, x, y)`             |
| `shape.x` / `shape.y` for root-level shapes | ✅ Works                  | Direct assignment OK for top-level boards          |
| Z-ordering via `appendChild`                | ❌ Ignores order          | `insertChild(index, shape)`                        |
| `penpot.createText(...)`                    | ⚠️ Nullable               | Check result before resize/style calls             |
| Text clips after `resize()`                 | ⚠️ Reset required         | Set `growType` after every `text.resize()`         |
| Flex children order                         | ⚠️ Reversed               | For column: last inserted = visually top           |
| Page switch + write in same call        | ❌ Writes to wrong page (≤ 2.16.x only) | Two calls: switch page, then write — fixed in Penpot 2.17.0 ([#10078](https://github.com/penpot/penpot/issues/10078)); two-call pattern still a safe defensive habit |
| Cross-page `appendChild`                | ❌ Throws since 2.17.0 (no-op on ≤ 2.16) | Transfer through a temporary component (see "Move shapes between pages") |
| Large batch writes                          | ⚠️ Silent timeout/partial | Max ~10 ops per call; verify after                 |
| `export_shape` HTTP error                   | ⚠️ Unreliable             | Verify structurally; don't rely on export          |
| Library `fontSize`                          | ⚠️ Must be string         | `"16"` not `16` for library typographies           |
| Shadow `color` field                        | ⚠️ Color object           | `{ color: '#hex', opacity: 0.15 }` not `{r,g,b,a}` |
| `LibraryColor.color`                        | ⚠️ Different from fill    | `color.color = '#hex'` not `color.fillColor`       |

### Flex children reversal

```javascript
// Column: LAST inserted = visually TOP
container.insertChild(0, footer); // bottom
container.insertChild(1, content); // middle
container.insertChild(2, header); // top ← counter-intuitive
```

### Waiting for layout instead of sleeping (Penpot ≥ 2.17)

`execute_code` supports top-level `await`. After flex/grid or component changes, prefer
`await board.waitForLayoutUpdate()` over a fixed `setTimeout` sleep before reading geometry.
It exists since 2.17.0 (#10136); since 2.18.0 it also waits for component sync (#10927).
`Stroke.strokeImage` (image strokes) exists since 2.18.0.

### Text resize + growType (always pair)

```javascript
const label = penpot.createText("Button Label");
if (!label) return { error: "Text creation failed" };

label.resize(120, 0);
label.growType = "auto-height"; // MUST follow every resize
label.fontSize = "14"; // string
label.fontWeight = "500"; // string
```

### Batch size discipline

```javascript
for (let i = 0; i < shapes.length; i += 5) {
  const batch = shapes.slice(i, i + 5);
  // process batch
  // return partial results so caller can verify before continuing
}
```

---

## 4. Page Management API

### Read pages

```javascript
// List all pages (returns {id, name}[] — lightweight)
const pages = penpotUtils.getPages(); // [{id, name}]

// Get Page object by name/id (full Page API)
const pageByName = penpotUtils.getPageByName("Mobile"); // Page | null
const pageById = penpotUtils.getPageById("uuid"); // Page | null

// Current page
const currentPage = penpot.currentPage; // Page | null
```

### Page-scoped shape search (preferred over root search)

```javascript
// Criteria-based search on a specific page — cleaner than predicate on root
const page = penpotUtils.getPageByName("Mobile");
if (!page) return { error: "Page not found", pageName: "Mobile" };

const boards = page.findShapes({ type: "board" });
const named = page.findShapes({ name: "Header" });
const like = page.findShapes({ nameLike: "btn-" });
// Type options: 'board'|'rectangle'|'ellipse'|'text'|'group'|'path'|'image'|'boolean'|'svg-raw'
```

### Create and navigate pages

```javascript
// Create a new page
const newPage = penpot.createPage();
newPage.name = "Foundations";

// Navigate to a page — SEPARATE CALL from writes that follow
penpot.openPage(page); // pass Page object
penpot.openPage(page.id); // or page id string
// After openPage, penpot.root reflects the new page. penpot.currentPage ALSO
// updates immediately on Penpot ≥ 2.17.0, but stays stale until the NEXT call
// on Penpot ≤ 2.16.x (plugin-bridge bug, fixed upstream in 2.17.0 — #10078).
// Prefer using the page handle directly instead of re-reading currentPage in
// the same call. See SKILL.md §3 "Page switching" for the full guidance.
```

### Move shapes between pages

There is no direct API. Since Penpot 2.17.0 the plugin API refuses changes to a
page that is not the active one (plugin API 1.5.0), and `appendChild` checks the
page of the parent and the page of the child. So `targetPage.root.appendChild(shape)`
always throws `Cannot modify a page that is not currently active. Code: :appendChild`,
whichever page is active (observed live on 2.19.5; the same check is in the
plugin runtime from 2.17.0 through 2.20.2). On Penpot ≤ 2.16.x the same call
silently did nothing ([#10078](https://github.com/penpot/penpot/issues/10078)).
Move shapes through a temporary local component instead. It keeps every
property, and nested component copies stay linked to their library components.
Keep the page switches in their own calls and pass ids through `storage`.

Before the first batch, put the ids of all top-level shapes to move in
`storage.selectionIds` and run call 0 once: it queues them in stacking order,
bottom first. Each batch then takes the next shape from the front of the queue,
and its copy lands on top of the copies that earlier batches placed, so the
stacking order holds across batches. Move one shape per batch (at most two plain
boards): call 3 makes six to eight writes per shape, and the skill keeps a call
at about 10 writes.

```javascript
// Call 0 (source page active, once per move): queue the selection bottom first.
const page = penpot.currentPage;
const open = (storage.transfer ?? []).filter((t) =>
  penpot.library.local.components.some((c) => c.id === t.componentId),
);
if (open.length > 0) {
  // Its temporary components still exist: finish that batch (calls 2-6) first.
  return {
    error: "Finish the previous batch first",
    names: open.map((t) => t.name),
  };
}
const wanted = new Set(storage.selectionIds ?? []);
// Inside execute_code, root children are in stacking order, bottom first.
const rootIds = page.root.children.map((c) => c.id);
storage.moveQueue = rootIds.filter((id) => wanted.has(id));
storage.movedIds = []; // copies placed by finished batches, bottom first
storage.transfer = [];
const notTopLevel = [...wanted].filter((id) => !rootIds.includes(id));
return { queued: storage.moveQueue.length, notTopLevel };
```

```javascript
// Call 1 (source page active): wrap the next shape in a temporary component.
const BATCH = 1; // at most 2, and only for plain boards
const page = penpot.currentPage;
const open = (storage.transfer ?? []).filter((t) =>
  penpot.library.local.components.some((c) => c.id === t.componentId),
);
if (open.length > 0) {
  // Its temporary components still exist: finish that batch (calls 2-6) first.
  return {
    error: "Finish the previous batch first",
    names: open.map((t) => t.name),
  };
}
if (!storage.moveQueue) {
  return { error: "storage.moveQueue is missing: run call 0 first" };
}
const ids = storage.moveQueue.slice(0, BATCH);
if (ids.length === 0) return { done: true };
const shapes = ids.map((id) => page.getShapeById(id));
const missing = ids.filter((id, i) => !shapes[i]);
if (missing.length > 0) {
  return { error: "Ids not found on this page", missing };
}
const nested = shapes.filter((s) => s.parent?.id !== page.root.id);
if (nested.length > 0) {
  return { error: "Move top-level shapes only", ids: nested.map((s) => s.id) };
}
// findShape() tests the shape itself first, then its descendants.
const containsMain = (s) =>
  Boolean(penpotUtils.findShape((d) => d.isComponentMainInstance(), s));
if (shapes.some(containsMain)) {
  // Removing the temporary component in call 6 would delete that main component.
  return { error: "A shape is or contains a main component" };
}
const order = page.root.children.map((c) => c.id);
storage.transfer = [];
for (const s of shapes) {
  const entry = {
    sourceId: s.id,
    name: s.name,
    x: s.x,
    y: s.y,
    z: order.indexOf(s.id),
    // createComponent keeps a lone board as the main. It wraps any other shape,
    // and a board that is a component copy, in a new board.
    wrapped: s.type !== "board" || s.isComponentHead(),
  };
  entry.componentId = penpot.library.local.createComponent([s]).id;
  storage.transfer.push(entry); // one by one: a failure keeps the earlier entries
}
return storage.transfer;
```

If call 1 stops partway, `storage.transfer` lists the components it made: carry
on with calls 2-6 for those entries. The shapes it did not reach stay in the
queue. If call 1 reports ids that are not found (a shape deleted since call 0),
remove them from `storage.moveQueue`.

```javascript
// Call 2: switch to the target page (no writes in this call).
const target = penpotUtils.getPageByName("Target");
if (!target) return { error: "Target page not found" };
await penpot.openPage(target);
return penpot.currentPage?.name;
```

```javascript
// Call 3 (target page active): place a detached copy of each temporary component.
// Safe to re-run after a partial failure: entries already placed are skipped,
// and a copy that a failed run left half-placed is removed and placed again.
if (!storage.transfer) {
  return { error: "storage.transfer is missing: see the recovery note below" };
}
const page = penpot.currentPage;
const results = [];
// Bottom first: inside execute_code, appendChild puts each child on top.
const queue = [...storage.transfer].sort((a, b) => a.z - b.z);
for (const t of queue) {
  if (t.newId && page.getShapeById(t.newId)) {
    results.push({ name: t.name, newId: t.newId, skipped: true });
    continue;
  }
  for (const id of t.pendingIds ?? []) {
    const leftover = page.getShapeById(id);
    if (leftover) {
      leftover.remove();
      t.discardedIds = [...(t.discardedIds ?? []), id]; // call 4 checks them
    }
  }
  t.pendingIds = [];
  const component = penpot.library.local.components.find(
    (c) => c.id === t.componentId,
  );
  if (!component) {
    results.push({ name: t.name, error: "temporary component missing" });
    continue;
  }
  const copy = component.instance();
  t.pendingIds.push(copy.id); // tracked before a later write can fail
  // instance() places the copy at (0, 0). Up to 2.19.x it also nests the copy in
  // a board that covers (0, 0) (#12086), so reparent it to the page root first.
  penpot.root.appendChild(copy);
  copy.detach();
  let moved = copy;
  if (t.wrapped) {
    moved = copy.children[0];
    t.pendingIds.push(moved.id);
    penpot.root.appendChild(moved);
    copy.remove();
  }
  moved.name = t.name;
  moved.x = t.x; // restore the position the shape had on the source page
  moved.y = t.y;
  t.newId = moved.id;
  t.pendingIds = [];
  results.push({ name: t.name, newId: moved.id });
}
return results;
```

```javascript
// Call 4 (target page active; reads the design only): verify before removing anything.
const page = penpot.currentPage;
if (!storage.transfer) {
  return { error: "storage.transfer is missing: see the recovery note below" };
}
const componentIdOf = (s) => {
  try {
    return s.component()?.id ?? null;
  } catch {
    return null; // a copy from an unavailable library throws on Penpot ≤ 2.19
  }
};
const report = storage.transfer.map((t) => {
  const s = t.newId ? page.getShapeById(t.newId) : null;
  // remove() is best-effort across calls: the copies call 3 discarded must be gone.
  const leftovers = (t.discardedIds ?? []).filter((id) => page.getShapeById(id));
  t.verified =
    Boolean(s) &&
    leftovers.length === 0 &&
    s.parent?.id === page.root.id &&
    componentIdOf(s) !== t.componentId && // detached from the temporary component
    Math.abs(s.x - t.x) < 0.5 &&
    Math.abs(s.y - t.y) < 0.5;
  return { name: t.name, newId: t.newId ?? null, verified: t.verified, leftovers };
});
// Compare every copy moved so far: earlier batches must stay below this one.
const rootOrder = page.root.children.map((c) => c.id);
const current = storage.transfer
  .filter((t) => t.verified)
  .sort((a, b) => a.z - b.z)
  .map((t) => t.newId);
const placed = [...(storage.movedIds ?? []), ...current]
  .map((id) => rootOrder.indexOf(id))
  .filter((i) => i >= 0);
const stackingKept = placed.every((v, i) => i === 0 || v > placed[i - 1]);
return { report, stackingKept };
```

If `stackingKept` is `false` (a re-run of call 3 puts the retried shapes on top),
fix the order with `shape.setParentIndex(index)` before you continue. If an
entry lists `leftovers`, remove those shapes and run call 4 again.

```javascript
// Call 5: switch back to the source page (no writes in this call).
const source = penpotUtils.getPageByName("Source");
if (!source) return { error: "Source page not found" };
await penpot.openPage(source);
return penpot.currentPage?.name;
```

```javascript
// Call 6 (source page active): remove the temporary components of the entries
// verified in call 4 whose copy is still on the target page. This also deletes
// their main instances, the original shapes, which completes the move.
// Unverified entries keep their original.
if (!storage.transfer) {
  return { error: "storage.transfer is missing: see the recovery note below" };
}
const target = penpotUtils.getPageByName("Target");
if (!target) return { error: "Target page not found" };
const removed = [];
const kept = [];
for (const t of [...storage.transfer].sort((a, b) => a.z - b.z)) {
  const component = penpot.library.local.components.find(
    (c) => c.id === t.componentId,
  );
  if (!component) continue; // already removed
  // Reads work on an inactive page: check that the copy still exists.
  const copy = t.newId ? target.getShapeById(t.newId) : null;
  if (t.verified !== true || !copy) {
    kept.push(t.name);
    continue;
  }
  component.remove();
  removed.push(t);
}
storage.movedIds = [...(storage.movedIds ?? []), ...removed.map((t) => t.newId)];
const done = new Set(removed.map((t) => t.sourceId));
storage.moveQueue = (storage.moveQueue ?? []).filter((id) => !done.has(id));
return {
  removed: removed.map((t) => t.name),
  kept,
  remaining: storage.moveQueue.length,
};
```

Recovery:

- `storage` lives in the MCP plugin of the tab, so a reload of the tab or the
  plugin empties it (on 2.17–2.19 that reload is also the fix after an MCP
  server restart). Until call 6 runs, nothing is lost: the originals are still
  on the source page as the main instances of the temporary components, which
  carry the original shape names. Find them in
  `penpot.library.local.components`, check the target page for placed copies
  with the same names, and remove only the components whose copies you verified.
  If `storage` is lost between batches, put the ids of the shapes still on the
  source page in `storage.selectionIds` and run call 0 again; call 4 then checks
  the stacking of the new batches only.
- After call 6, `penpot.library.local.deletedComponents` lists the removed
  components, and `component.restore()` brings an original back on the source
  page. Both need Penpot 2.19.0 or later (plugin API 1.6.0). `component.remove()`
  itself works on 2.17–2.18, where the types do not declare it yet. On those
  versions, use Undo in the Penpot tab or restore a version from History.
- While a transfer is in progress, the temporary components appear in the file's
  assets. Finish the move before you publish a shared library.

### idempotent ensurePage helper

```javascript
function ensurePage(name) {
  const existing = penpotUtils.getPageByName(name);
  if (existing) {
    penpot.openPage(existing);
    // Return the handle we already hold — re-reading penpot.currentPage in the
    // same call returns the PREVIOUS page on Penpot ≤ 2.16.x (fixed in 2.17.0,
    // #10078). Navigation and writes still belong in separate calls.
    return existing;
  }
  const page = penpot.createPage();
  page.name = name;
  penpot.openPage(page);
  return page;
}
```

### Page flows (prototype entry points) — via API

```javascript
// Flows CAN be created via API (Page.createFlow)
const page = penpot.currentPage;
const entryBoard = penpotUtils.findShape(
  (s) => s.name === "/flows/onboarding-start",
);
if (!entryBoard) return { error: "Entry board not found" };
const flow = page.createFlow("Onboarding", entryBoard);

// Remove a flow
page.removeFlow(flow);

// List existing flows
page.flows; // Flow[]
```

### Ruler guides

```javascript
page.addRulerGuide("vertical", 320); // 'horizontal' | 'vertical'
page.addRulerGuide("horizontal", 64, board); // optional: board-scoped guide
page.removeRulerGuide(guide);
page.rulerGuides; // RulerGuide[]
```

---

## 5. Library Creation API

### Create library color

```javascript
function ensureColor(name, hex) {
  const existing = penpot.library.local.colors.find((c) => c.name === name);
  if (existing) return existing;
  const color = penpot.library.local.createColor();
  color.name = name; // supports path: 'Brand/Primary'
  color.color = hex; // ← .color not .fillColor
  return color;
}

// Access
color.name; // 'Brand/Primary'
color.color; // '#RRGGBB' — the hex value passed in
color.path; // path segment (before last '/')
```

### Create library typography

```javascript
function ensureTypography(
  name,
  fontFamilies,
  fontWeight,
  fontSize,
  lineHeight,
  letterSpacing,
  textTransform,
) {
  const existing = penpot.library.local.typographies.find(
    (t) => t.name === name,
  );
  if (existing) return existing;
  const typo = penpot.library.local.createTypography();
  typo.name = name;
  typo.fontFamilies = fontFamilies; // ← 'fontFamilies' not 'fontFamily'
  typo.fontWeight = fontWeight; // string: '700'
  typo.fontSize = fontSize; // string: '16' (MUST be string)
  typo.lineHeight = lineHeight; // string: '1.5'
  typo.letterSpacing = letterSpacing; // string: '0.02'
  typo.fontStyle = "normal"; // 'normal' | 'italic' | null
  if (textTransform) typo.textTransform = textTransform; // 'uppercase' | 'capitalize' | 'lowercase'
  return typo;
}

// Apply to a text shape
typo.applyToText(textShape); // apply typography style to whole text
typo.applyToTextRange(range); // apply to a text range
typo.setFont(font, variant); // set font + variant from Fonts API
```

### Create library component

```javascript
function ensureComponent(name, shapes) {
  const existing = penpot.library.local.components.find((c) => c.name === name);
  if (existing) return existing; // idempotent retry: return the found component, not null
  const component = penpot.library.local.createComponent(shapes); // shapes: Shape[]
  component.name = name; // supports path: 'category/component/variant'
  return component;
}

// Typical pattern: clone shape, position it off-canvas, then create component
const clone = sourceShape.clone(); // clones into the SAME parent as sourceShape
// clone.x/.y is READ-ONLY when the clone is parented (see gotcha table above) —
// direct assignment silently no-ops there, so always go through setParentXY.
penpotUtils.setParentXY(clone, 3400, 0);
const component = penpot.library.local.createComponent([clone]);
component.name = "category/component/variant";
```

> ⚠️ **Set `path` and `name` separately when re-running or renaming.** Observed on 2.17.2: assigning `"a/b/c"` to `component.name` on an existing component **appends** to the current path, and running it twice gives `a / b / a / b / c`. Use `component.path = "category/component"; component.name = "variant";` (the read-back adds spaces around separators: `"category / component"`). `createComponent([shape])` also prefixes the component path onto the main shape's name, so check `shape.name` afterwards. Renaming a component renames its main instance too. Reach a component from a shape with `shape.component()`, not by matching names mid-cleanup. `LibraryComponent.duplicate()`, `restore()` and `Library.deletedComponents` arrived in 2.19 (plugin API 1.6.0). `LibraryComponent.remove()` already worked at runtime on 2.17 and 2.18, where the types did not declare it yet.

### Variants and component overrides (Penpot 2.16–2.18)

Source: plugin types at tag `2.18.0` (`plugins/libs/plugin-types/index.d.ts`) and the server's
`high_level_overview` text. Availability depends on the server version: check with `typeof` before relying on a method.

```javascript
// Preferred: one call builds the whole variant group (the order of low-level steps matters)
const container = penpotUtils.createVariantContainer([
  { shape: small, properties: { Size: "Small", State: "Default" } },
  { shape: large, properties: { Size: "Large", State: "Default" } },
]);

// Low-level path, strict order (2.17.0 fixed the undocumented multi-step workflow, #10149):
// 1) penpot.createVariantFromComponents(mainInstances: Board[]) -> VariantContainer ("Property 1")
// 2) container.variants.renameProperty(0, "Size"); addProperty(); renameProperty(pos, name)
// 3) for every component x property: comp.setVariantProperty(pos, value)
// Unverified third-party report (penpot-ai-kit, 2.16.0-RC10): mutating an existing variant
// component this way corrupted the file. Duplicate the file first when using the low-level path.

libraryComponent.isVariant(); // type guard -> LibraryVariantComponent (2.16.0, #9302)
instance.switchVariant(pos, value); // swap an instance to the nearest variant with that value
instance.resetOverrides(); // reset a copy's overrides to the main (2.17.0, #10561)
```

---

## 6. Token API

Full `W3C DTCG`-compatible token system accessible via `penpot.library.local.tokens`.

### TokenCatalog

```javascript
const catalog = penpot.library.local.tokens;
catalog.sets; // TokenSet[] in precedence order
catalog.themes; // TokenTheme[]
catalog.addSet({ name: "brand/base" }); // create TokenSet
catalog.addTheme({ group: "Theme", name: "Light" }); // create TokenTheme
catalog.getSetById(id); // TokenSet | undefined
catalog.getThemeById(id); // TokenTheme | undefined
```

### TokenSet

```javascript
const set = catalog.addSet({ name: "brand/base" });
set.name; // string (supports / for grouping)
set.active; // boolean
set.tokens; // Token[]
set.toggleActive(); // activate / deactivate

// Add token to set
const token = set.addToken({
  type: "color", // TokenType (see below)
  name: "color.brand.primary", // dot-path
  value: "#RRGGBB", // TokenValueString — can reference: '{color.base.500}'
});

// TokenType values:
// 'color' | 'dimension' | 'spacing' | 'typography' | 'shadow' | 'opacity'
// 'borderRadius' | 'borderWidth' | 'fontWeights' | 'fontSizes' | 'fontFamilies'
// 'letterSpacing' | 'textDecoration' | 'textCase' | 'number' | 'sizing'

set.duplicate(); // clone set
set.remove(); // delete set
```

### TokenTheme

```javascript
const theme = catalog.addTheme({ group: "Theme", name: "Dark" });
theme.group; // 'Theme'
theme.name; // 'Dark'
theme.active; // boolean
theme.activeSets; // TokenSet[]
theme.addSet(set); // add a TokenSet to this theme
theme.removeSet(set); // remove
theme.toggleActive(); // activate theme
theme.duplicate();
theme.remove();
```

### Finding and applying tokens (Penpot 2.18 helpers)

```javascript
penpotUtils.tokenOverview(); // { setName: { tokenType: [tokenName, ...] } }
penpotUtils.findTokenByName("color.text.primary"); // first applicable token (prefer over sets.find)
penpotUtils.findTokensByName("color.text.primary"); // every match across sets
penpotUtils.getTokenSet(token); // the TokenSet that holds the token

shape.applyToken(token, ["fill"]); // one shape
token.applyToShapes([a, b, c], ["fill"]); // one token, many shapes
// Application is ASYNCHRONOUS: read shape.tokens / resolved values in a LATER call.
// Removing a binding = assigning the property directly (e.g. shape.fills = [...]).
```

### Full token setup example (production pattern)

```javascript
function ensureSet(name) {
  return (
    penpot.library.local.tokens.sets.find((s) => s.name === name) ||
    penpot.library.local.tokens.addSet({ name })
  );
}
function addToken(set, type, name, value) {
  return (
    set.tokens.find((t) => t.name === name && t.type === type) ||
    set.addToken({ type, name, value: String(value) })
  );
}
function ensureTheme(group, name, sets) {
  const existing = penpot.library.local.tokens.themes.find(
    (t) => t.group === group && t.name === name,
  );
  const theme =
    existing || penpot.library.local.tokens.addTheme({ group, name });
  sets.forEach((set) => {
    if (!theme.activeSets.some((a) => a.name === set.name)) theme.addSet(set);
  });
  return theme;
}

const base = ensureSet("brand/base");
addToken(base, "color", "color.brand.primary", "#RRGGBB"); // replace with your brand color
addToken(base, "color", "color.neutral.900", "#171717"); // must exist before it's referenced below
addToken(base, "spacing", "spacing.md", "16");
addToken(base, "borderRadius", "radius.md", "8");
addToken(base, "borderRadius", "radius.lg", "16");
addToken(base, "opacity", "opacity.overlay", "0.8");

const light = ensureSet("theme/light");
addToken(light, "color", "color.bg.default", "#F5F5F5");
addToken(light, "color", "color.text.primary", "{color.neutral.900}"); // reference — resolves against base set above

const dark = ensureSet("theme/dark");
addToken(dark, "color", "color.bg.default", "#121212");

// Activate base + light by default
if (!base.active) base.toggleActive();
if (!light.active) light.toggleActive();

ensureTheme("Theme", "Light", [base, light]);
ensureTheme("Theme", "Dark", [base, dark]);
```

---

## 7. Font & Typography Constraints

### Font weight — must match installed variants

```javascript
// `penpot.library.local.typographies` lists typographies already USED in this
// file — it is not a system font list. There is no documented API to query
// installed system fonts from execute_code; check the Fonts picker in the UI
// for that. This only tells you what variants THIS file already relies on.
const typos = penpot.library.local.typographies;
const interWeights = typos
  .filter((t) => t.fontFamilies === "Inter 28pt") // match the real fontFamilies value below, not the bare family name
  .map((t) => t.fontWeight);
// Only use weights confirmed in interWeights array

// Library typographies use 'fontFamilies' (not 'fontFamily')
typo.fontFamilies = "Inter 28pt"; // ← fontFamilies, not fontFamily
```

### Library fontSize — must be string

```javascript
typo.fontSize = "16"; // ✅ string required for library typographies
text.fontSize = "16"; // ✅ string also safest for text layers
text.fontSize = 16; // ✅ also works on text layers but string safer
```

### fontId stale after typography update

Known API limitation: updating `fontFamily`/`fontWeight` on a library typography does not update the internal `fontId` field. Rendered text layers use correct IDs. Do not attempt to patch `fontId` manually. Workaround: delete and recreate the typography style.

---

## 8. Visual Effects: Fills, Gradients, Blur & Glassmorphism

### Solid fill

```javascript
shape.fills = [{ fillColor: "#RRGGBB", fillOpacity: 1 }];
```

### Linear gradient fill

```javascript
shape.fills = [
  {
    fillColorGradient: {
      type: "linear",
      startX: 0.5,
      startY: 0, // 0–1 normalized
      endX: 0.5,
      endY: 1,
      width: 1,
      stops: [
        { color: "#RRGGBB", opacity: 1, offset: 0 },
        { color: "#RRGGBB", opacity: 0, offset: 1 },
      ],
    },
  },
];
```

### Radial gradient fill

```javascript
shape.fills = [
  {
    fillColorGradient: {
      type: "radial",
      startX: 0.5,
      startY: 0.5,
      endX: 1,
      endY: 0.5,
      width: 0.5,
      stops: [
        { color: "#FFFFFF", opacity: 0.2, offset: 0 },
        { color: "#FFFFFF", opacity: 0, offset: 1 },
      ],
    },
  },
];
```

### Image fill (from URL)

`uploadMediaUrl(name, url)` fetches from the URL via the Penpot server. Only use URLs from trusted sources — never pass user-supplied or agent-generated URLs without validation.

```javascript
// uploadMediaUrl is async — must use await
const imageData = await penpot.uploadMediaUrl(
  "image-name",
  "https://example.com/image.jpg",
);
shape.fills = [{ fillOpacity: 1, fillImage: imageData }];
```

### Blur (layer-blur only)

```javascript
shape.blurs = [{ type: "layer-blur", value: 20, hidden: false }];
// ← shape.blurs is an array
// type 'layer-blur' is the only supported type
```

### Shadow

```javascript
shape.shadows = [
  {
    style: "drop-shadow", // 'drop-shadow' | 'inner-shadow'
    offsetX: 0,
    offsetY: 8,
    blur: 32,
    spread: 0,
    color: { color: "#000000", opacity: 0.08 }, // ← .color + .opacity, not r/g/b/a
    hidden: false,
  },
];
```

### Glassmorphism recipe (20px standard)

```javascript
// Semi-transparent surface + blur + subtle border + shadow
function glassPanel(
  parent,
  name,
  x,
  y,
  w,
  h,
  surfaceColor = "#FFFFFF",
  surfaceOpacity = 0.8,
  blurValue = 20,
  borderRadius = 16,
) {
  const panel = penpot.createRectangle();
  panel.name = name;
  panel.resize(w, h);
  panel.borderRadius = borderRadius;
  panel.fills = [{ fillColor: surfaceColor, fillOpacity: surfaceOpacity }];
  panel.blurs = [{ type: "layer-blur", value: blurValue, hidden: false }];
  panel.shadows = [
    {
      style: "drop-shadow",
      offsetX: 0,
      offsetY: 4,
      blur: 16,
      spread: 0,
      color: { color: "#000000", opacity: 0.08 },
      hidden: false, // adjust color/opacity to match your palette
    },
  ];
  parent.appendChild(panel);
  penpotUtils.setParentXY(panel, x, y);
  return panel;
}
```

### Strokes

```javascript
shape.strokes = [
  {
    strokeColor: "#2e3434",
    strokeOpacity: 1,
    strokeStyle: "solid", // 'solid' | 'dashed' | 'dotted' | 'mixed' | 'none'
    strokeWidth: 2,
    strokeAlignment: "center", // 'center' | 'inner' | 'outer'
  },
];
```

---

## 9. storage Global: Cross-Call State

The `storage` object lives in the MCP plugin of the connected tab and persists across `execute_code` calls until that tab or the plugin reloads. Use it to share large data structures (design tokens, color palettes, component lists) between calls without re-computing or re-passing them.

```javascript
// ── Call 1: store design system data ──
const DS = { colors: { primary: "#RRGGBB" }, typography: [] };
storage.designSystem = DS;
return { stored: true, colorCount: Object.keys(DS.colors).length };
```

```javascript
// ── Call 2+: retrieve from storage ──
const fallback = { colors: {}, typography: [] };
const DS = storage.designSystem || fallback; // fallback if the plugin reloaded
const C = DS.colors;
```

Pattern for processing queues — seed the queue once, then drain it one item
per call so a single `execute_code` call never times out on a large file:

```javascript
// ── Call A (once): seed the queue ──
const allShapes = penpotUtils.findShapes(() => true, penpot.root);
storage.shapesToProcess = allShapes.map((s) => s.id);
storage.processed = [];
return { queued: storage.shapesToProcess.length };
```

```javascript
// ── Call B+: drain one item per call — distinguish "queue missing" (storage
// emptied by a plugin or tab reload) from "queue drained" (every item processed);
// treating a missing queue as empty would silently report done: true ──
if (!storage.shapesToProcess) {
  return { error: "queue state lost (plugin or tab reloaded?) — rebuild the queue" };
}
const queue = storage.shapesToProcess;
const processed = storage.processed || [];
const id = queue[0];
if (id === undefined) {
  return { done: true, remaining: 0, processedCount: processed.length };
}
const shape = penpotUtils.findShapeById(id);
if (shape) {
  // ...do something with shape...
  processed.push(id);
}
// Shift only after processing completes — the handler restores Penpot flags
// on a thrown error but not `storage`, so shifting up front would drop the
// item that failed instead of leaving it queued for retry.
queue.shift();
storage.shapesToProcess = queue;
storage.processed = processed;
return {
  done: false,
  remaining: queue.length,
  processedCount: processed.length,
};
```

> **Note:** `storage` lives in the MCP plugin of the tab, not on the server: a reload of the tab or the plugin empties it. On 2.17–2.19 that reload is also the fix after an MCP server restart; the 2.20 plugin reconnects by itself and keeps `storage`. Check explicitly for a missing queue instead of defaulting it to empty, and use `|| fallback` for values where empty is a safe default (like `processed`).

---

## 10. Idempotency Helpers

Always use idempotent helpers for design system construction — calls will often be retried after partial failures.

```javascript
// Idempotent set creation
function ensureSet(name) {
  return (
    penpot.library.local.tokens.sets.find((s) => s.name === name) ||
    penpot.library.local.tokens.addSet({ name })
  );
}

// Idempotent token addition
function addToken(set, type, name, value) {
  return (
    set.tokens.find((t) => t.name === name && t.type === type) ||
    set.addToken({ type, name, value: String(value) })
  );
}

// Idempotent color creation
function ensureColor(name, hex) {
  return (
    penpot.library.local.colors.find((c) => c.name === name) ||
    (() => {
      const c = penpot.library.local.createColor();
      c.name = name;
      c.color = hex;
      return c;
    })()
  );
}

// Idempotent typography creation
function ensureTypography(
  name,
  fontFamilies,
  weight,
  size,
  lineHeight,
  letterSpacing,
) {
  return (
    penpot.library.local.typographies.find((t) => t.name === name) ||
    (() => {
      const t = penpot.library.local.createTypography();
      t.name = name;
      t.fontFamilies = fontFamilies;
      t.fontWeight = weight;
      t.fontSize = size;
      t.lineHeight = lineHeight;
      t.letterSpacing = letterSpacing;
      return t;
    })()
  );
}

// Idempotent page creation + navigation
function ensurePage(name) {
  const existing = penpotUtils.getPageByName(name);
  if (existing) {
    penpot.openPage(existing);
    // Return the handle we already hold — re-reading penpot.currentPage in the
    // same call returns the PREVIOUS page on Penpot ≤ 2.16.x (fixed in 2.17.0,
    // #10078). Navigation and writes still belong in separate calls.
    return existing;
  }
  const page = penpot.createPage();
  page.name = name;
  penpot.openPage(page);
  return page;
}

// Idempotent board creation
function ensureBoard(name, x, y, w, h, fill = "#F5F5F5") {
  const existing = penpotUtils.findShape(
    (s) => s.type === "board" && s.name === name,
  );
  if (existing) return existing;
  const board = penpot.createBoard();
  board.name = name;
  board.resize(w, h);
  board.x = x;
  board.y = y;
  board.fills = [{ fillColor: fill, fillOpacity: 1 }];
  return board;
}

// Clear boards by name prefix (useful for re-runs)
// ⚠️ Best-effort only: remove() is unreliable across MCP calls (see SKILL.md §3).
// Deleted boards can reappear in later structural reads, so always re-read the
// structure in a SEPARATE call and confirm the remaining count before proceeding.
function clearBoards(prefix) {
  const matches = penpotUtils.findShapes(
    (s) => s.type === "board" && s.name.startsWith(prefix),
    penpot.root,
  );
  matches.forEach((s) => s.remove());
  return matches.length; // removed in THIS call only — verify in a later call
}
```

---

## 11. Design System Discovery

Run this before any design work:

```javascript
const allShapes = penpotUtils.findShapes(() => true, penpot.root);

// Colors in use on current page
const colors = new Set();
allShapes.forEach((s) => {
  if (s.fills)
    s.fills.forEach((f) => {
      if (f.fillColor) colors.add(f.fillColor);
    });
  if (s.strokes)
    s.strokes.forEach((st) => {
      if (st.strokeColor) colors.add(st.strokeColor);
    });
});

// Library assets
const components = penpot.library.local.components;
const colorStyles = penpot.library.local.colors;
const typographies = penpot.library.local.typographies;
const catalog = penpot.library.local.tokens;

// Prototype coverage
const boardsWithInteractions = allShapes
  .filter((s) => s.type === "board" && s.interactions?.length > 0)
  .map((s) => ({ name: s.name, count: s.interactions.length }));

// All pages
const pages = penpotUtils.getPages().map((p) => {
  const page = penpotUtils.getPageByName(p.name);
  return {
    name: p.name,
    boardCount: page ? page.findShapes({ type: "board" }).length : 0,
  };
});

return {
  pages,
  uniqueColorCount: colors.size,
  colorStyleCount: colorStyles.length,
  componentCount: components.length,
  typographyCount: typographies.length,
  tokenSetCount: catalog.sets.length,
  tokenThemeCount: catalog.themes.length,
  boardsWithInteractions,
  textStyleSample: [
    ...new Set(
      allShapes
        .filter((s) => s.type === "text")
        .map((s) => `${s.fontFamily} ${s.fontSize}/${s.fontWeight}`),
    ),
  ].slice(0, 10),
};
```

---

## 12. Board Positioning

### On current page

```javascript
// Find rightmost edge for next board
const boards = penpotUtils.findShapes((s) => s.type === "board", penpot.root);
let nextX = 0;
const GAP = 100;
boards.forEach((b) => {
  const edge = b.x + b.width;
  if (edge + GAP > nextX) nextX = edge + GAP;
});

const newBoard = penpot.createBoard();
newBoard.resize(375, 812);
newBoard.x = nextX; // ← direct assignment OK for root-level boards
newBoard.y = 0;
return { placedAt: { x: nextX, y: 0 } };
```

### Across multiple pages

```javascript
// Example — replace page names and canvas sizes to match your project
const pageDefs = [
  { name: "Foundations", w: 1600, h: 900 },
  { name: "Mobile", w: 1440, h: 900 },
  { name: "Desktop", w: 1600, h: 900 },
];
// NOTE: create all pages first, then write boards in separate calls per page
```

**Conventions:**

- 100px gap → related screens (same flow)
- 200px+ gap → separate flows or sections
- Wireframes left → final design right

---

## 13. CSS Export

```javascript
const selection = penpot.selection;
if (!selection || selection.length === 0) return "No shape selected";
const css = penpot.generateStyle(selection[0], {
  type: "css",
  includeChildren: true,
});
return css;
```

> `export_shape` (raster/SVG file) may fail with HTTP errors in remote MCP. Always verify structurally via API. Export is best-effort.

---

## 14. Interactions, Flows & Animations

### Interaction model

```typescript
interface Interaction {
  trigger: Trigger; // 'click' | 'mouse-enter' | 'mouse-leave' | 'after-delay'
  delay?: number | null; // ms; only for 'after-delay'
  action: Action;
  remove(): void;
}
type Action =
  | NavigateTo
  | OpenOverlay
  | ToggleOverlay
  | CloseOverlay
  | PreviousScreen
  | OpenUrl;
```

### Animation types

```typescript
{ type: 'dissolve', duration: 300, easing?: 'linear'|'ease'|'ease-in'|'ease-out'|'ease-in-out' }
{ type: 'slide', way: 'in'|'out', direction: 'left'|'right'|'up'|'down', duration: 300, easing?: ... }
{ type: 'push', direction: 'left'|'right'|'up'|'down', duration: 300, easing?: ... }
```

### Add interactions

```javascript
const home = penpotUtils.findShape((s) => s.name === "Home");
const detail = penpotUtils.findShape((s) => s.name === "Detail");
if (!home || !detail) return { error: "Home or Detail board not found" };

// Navigate with animation
home.addInteraction("click", {
  type: "navigate-to",
  destination: detail,
  animation: { type: "dissolve", duration: 300, easing: "ease-in-out" },
});

// After-delay (splash screen)
home.addInteraction(
  "after-delay",
  { type: "navigate-to", destination: detail },
  2000,
);

// Open overlay
const modal = penpotUtils.findShape((s) => s.name === "overlay/confirm-delete");
if (!modal) return { error: "overlay/confirm-delete board not found" };
home.addInteraction("click", {
  type: "open-overlay",
  destination: modal,
  position: "center",
  closeWhenClickOutside: true,
  addBackgroundOverlay: true,
  animation: { type: "dissolve", duration: 200 },
});
```

### Create prototype flow via API

```javascript
// Flows (prototype entry points) can be created directly via Page API
const page = penpot.currentPage;
const entryBoard = penpotUtils.findShape(
  (s) => s.name === "/flows/onboarding-start",
);
if (!entryBoard) return { error: "Entry board not found" };
page.createFlow("Onboarding", entryBoard);
// page.flows returns all Flow objects on the page
```

### Animation duration guide

| 100ms | subtle state change (toggle, checkbox) |
| 200ms | component transition (modal open) |
| 300ms | screen navigation |
| 400ms+ | deliberate (onboarding, hero) |

---

## 15. Validation Patterns

```javascript
const allBoards = penpotUtils.findShapes(
  (s) => s.type === "board",
  penpot.root,
);
const allBoardNames = new Set(allBoards.map((b) => b.name));
// Interactions may target boards on other pages. Reads work on every page
// (only writes need the active page), so collect those board names too and
// don't flag them as broken.
const otherPageBoardNames = penpot.currentFile.pages
  .filter((p) => p.id !== penpot.currentPage.id)
  .flatMap((p) => p.findShapes({ type: "board" }).map((b) => b.name));
const knownBoardNames = new Set([...allBoardNames, ...otherPageBoardNames]);

// Accessibility checks
const tinyText = penpotUtils.findShapes(
  // fontSize is null for a text run with MIXED sizes, and Number(null) is 0 —
  // guard the null explicitly so mixed-size text isn't reported as tiny.
  (s) => s.type === "text" && s.fontSize != null && Number(s.fontSize) < 12,
  penpot.root,
);
const hardCodedFills = penpotUtils.findShapes(
  (s) => s.fills?.some((f) => f.fillColor && !f.fillColorRefId),
  penpot.root,
);

// Naming checks
const autoNamed = penpotUtils.findShapes(
  (s) => /^(Rectangle|Ellipse|Text|Group|Frame|Board)\s*\d+$/.test(s.name),
  penpot.root,
);

// Prototype coverage
const unwiredBoards = allBoards
  .filter((b) => !b.interactions?.length)
  .map((b) => b.name);

// Only these action types resolve to a destination board; "close-overlay" and
// similar have none by design and must never be flagged as broken.
const DESTINATION_ACTION_TYPES = new Set([
  "navigate-to",
  "open-overlay",
  "toggle-overlay",
]);
// Interactions can be attached to any shape, not only boards (e.g. a
// "btn-back" nested inside one) — scan the whole tree so those aren't missed.
const shapesWithInteractions = penpotUtils.findShapes(
  (s) => s.interactions?.length > 0,
  penpot.root,
);
const brokenInteractions = shapesWithInteractions
  .flatMap((s) =>
    (s.interactions || []).map((i) => {
      const needsDestination = DESTINATION_ACTION_TYPES.has(i.action?.type);
      const dest = i.action?.destination;
      return {
        source: s.name,
        dest: dest?.name ?? null,
        // Broken when a destination is required but missing (points at a
        // deleted board) or names a board this scan doesn't know about —
        // NOT when destination is simply absent by design (close-overlay).
        broken: needsDestination && (!dest || !knownBoardNames.has(dest.name)),
      };
    }),
  )
  .filter((i) => i.broken);

// Token coverage
const tokenSetNames = penpot.library.local.tokens.sets.map((s) => s.name);

// Nesting depth
function getDepth(shape, d = 0) {
  if (!shape.children?.length) return d;
  return Math.max(...shape.children.map((c) => getDepth(c, d + 1)));
}

return {
  tinyTextCount: tinyText.length,
  hardCodedFillCount: hardCodedFills.length,
  autoNamedCount: autoNamed.length,
  unwiredBoardCount: unwiredBoards.length,
  unwiredBoards,
  brokenInteractions,
  tokenSetNames,
  maxNestingDepth: getDepth(penpot.root),
};
```

---

## 16. Platform Layout Templates

### Mobile (375×812)

```text
┌─────────────────────────────┐
│ Status Bar          (44px)  │
├─────────────────────────────┤
│ Header / Nav        (56px)  │
├─────────────────────────────┤
│ Content (scrollable) 16px H │
├─────────────────────────────┤
│ Bottom Nav / CTA    (84px)  │
└─────────────────────────────┘
```

### Tablet (768×1024)

- Content max-width: 680px centered; side margins: 44px
- Common layout: 2-column grid or navigation rail + content
- Overlay max-width: ~50% of screen

### Desktop Dashboard (1440×900)

```text
┌──────┬──────────────────────────────────┐
│Sidebar│ Header                  (64px)  │
│ 240px ├──────────────────────────────────┤
│       │ Content Grid (4-col, gap 24px)   │
└──────┴──────────────────────────────────┘
```

### Create platform boards

```javascript
const platforms = [
  { name: "Mobile", w: 375, h: 812 },
  { name: "Tablet", w: 768, h: 1024 },
  { name: "Desktop", w: 1440, h: 900 },
];
let x = 0;
platforms.forEach(({ name, w, h }) => {
  const b = penpot.createBoard();
  b.name = name;
  b.resize(w, h);
  b.x = x;
  b.y = 0;
  x += w + 100;
});
```

---

## 17. Default Design Tokens (Fallback)

**Only when no existing design system. Always prefer discovered tokens.**

### Spacing (8px base)

| Token         | Value | Usage            |
| ------------- | ----- | ---------------- |
| `spacing-xs`  | 4px   | Tight inline     |
| `spacing-sm`  | 8px   | Related elements |
| `spacing-md`  | 16px  | Default padding  |
| `spacing-lg`  | 24px  | Section spacing  |
| `spacing-xl`  | 32px  | Major sections   |
| `spacing-2xl` | 48px  | Page-level       |

### Typography scale

| Level   | Size    | Weight |
| ------- | ------- | ------ |
| Display | 48–64px | 700    |
| H1      | 32–40px | 700    |
| H2      | 24–28px | 600    |
| H3      | 20–22px | 600    |
| Body    | 16px    | 400    |
| Small   | 14px    | 400    |
| Caption | 12px    | 400    |

### Semantic colors

| Role    | Example       |
| ------- | ------------- |
| Primary | Brand-defined |
| Success | #22C55E range |
| Warning | #F59E0B range |
| Error   | #EF4444 range |

### Border radius

| Token            | Value  | Usage                  |
| ---------------- | ------ | ---------------------- |
| `radius-sm`      | 4px    | Inputs, tags           |
| `radius-md`      | 8px    | Cards                  |
| `radius-lg`      | 16px   | Panels                 |
| `radius-full`    | 9999px | Pills, avatars         |
| `radius-overlay` | 20px   | Overlays, glass panels |

---

## 18. Component Checklists

### Buttons

- [ ] Min touch target 44×44px (iOS) / 48×48dp (Android)
- [ ] States: default, hover, active, disabled, loading
- [ ] WCAG AA contrast (3:1 large, 4.5:1 small text)
- [ ] Consistent border-radius

### Form inputs

- [ ] Label above input (never placeholder-only)
- [ ] States: default, focus, error, disabled
- [ ] Error adjacent to field; min height 44px

### Navigation

- [ ] Active state indicated; max 7±2 items
- [ ] Touch targets 48px minimum on mobile

### Cards

- [ ] Clear hierarchy; hover/focus if interactive; empty state defined

### Prototype checklist

- [ ] Flow entry boards named `/flows/*` and defined (API or Prototype panel)
- [ ] All click targets have interactions
- [ ] No broken interaction destinations
- [ ] Overlay boards prefixed `overlay/`
- [ ] Animation durations match content weight (100/200/300ms)

### Pre-handoff review

- [ ] Visual hierarchy unambiguous
- [ ] All spacing from token scale
- [ ] Body text ≥16px; all text WCAG AA contrast
- [ ] Loading / empty / error states designed
- [ ] All layers semantically named
- [ ] No hard-coded colors or spacing
- [ ] Interactions wired and verified

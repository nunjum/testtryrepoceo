# Specification v1.0

## 1. Scope

A single static page (`index.html`) with no build step and no server. The data is embedded in the page as JS arrays. The only external dependencies are Google Fonts and `qrcodejs@1.0.0` from cdnjs, which is only needed for the QR code.

## 2. Data model

### 2.1 Actor (node)

| Field | Type | Notes |
|---|---|---|
| `id` | string | Stable short key, e.g. `SPM` |
| `label` | string | Display name |
| `g` | enum | `nv`, `lead`, `ms`, `sup`, `cn`, `gov`, `fin` (the group tag) |
| `sy` | string? | Sayari entity ID; renders a "Sayari ↗" link |
| `d` | string | 1–3 sentence role description |
| `s` | int[] | Indexes into the sources array |
| `tags` | string[] | Status tags (see 2.3) |
| `ini` | string? | Initials override (otherwise derived from the label) |

### 2.2 Relationship (edge)

| Field | Type | Notes |
|---|---|---|
| `a` → `b` | id → id | Directed: source → target |
| `l` | string | Short label, e.g. `1,294 shipments`, `Entity List` |
| `t` | enum | `r` registry · `t` trade · `p` reported/alleged · `o` official action |
| `w` | number? | Weight (shipment count) for trade edges; sets line width |

### 2.3 Status tags (controlled vocabulary)

`Entity List` · `Under investigation` · `Charged` · `Detained` · `Alleged` · `Denies wrongdoing` · `Shell signals` · `BIS-flagged owner` · `Reinstated` · `Interim role` · `Offshore`

Each tag has a fixed colour. `Entity List` is always alarm red (#e8251a) and also draws a red ring on the node.

### 2.4 Groups

| Key | Name |
|---|---|
| `nv` | NVIDIA corporate |
| `lead` | NVIDIA people |
| `ms` | Megaspeed network |
| `sup` | Hardware suppliers |
| `cn` | China-side & end users |
| `gov` | Governments & Congress |
| `fin` | Deals & partners |

## 3. Layout

```
┌──────────────────────────────────────────────────────────────┐
│ Top bar: brand · breadcrumb (Home › S11 › Nvidia saga)       │
│ Title · stats line (56 characters · 75 relationships · 7 EL)     │
├───────────────────────────────────────┬──────────────────────┤
│ Map canvas (dot grid)                 │ Side panel tabs:     │
│  ┌ toolbar: + − Fit Labels Reset ┐    │  Details             │
│  │ group filter chips            │    │  Characters          │
│  └───────────────────────────────┘    │  Relationships       │
│  legend (evidence types)              │  Share               │
├───────────────────────────────────────┴──────────────────────┤
│ Story (article + key readouts) · Timeline · Method · Sources │
│ Footer: disclaimer · CC BY-NC 4.0                            │
└──────────────────────────────────────────────────────────────┘
```

- **At 900px and wider:** the map and panel sit side by side. The map is at least 620px tall and the panel scrolls on its own.
- **Below 900px:** the map stacks above the panel and is at least 460px tall.
- **Below 600px:** tables switch to stacked cards, and the stats line wraps.

## 4. Map canvas behaviour

| Interaction | Result |
|---|---|
| Load | A force layout with group anchors runs 420 ticks, then fits all nodes in view |
| Click node | Selects it: neighbours highlighted, others dimmed, edge labels shown, Details tab opened |
| Click empty canvas | Clears the selection |
| Drag node | Moves the node; edges follow |
| Drag canvas | Pans |
| Wheel / pinch | Zooms around the pointer (0.4× to 4×) |
| `+` / `−` / Fit | Zoom in, zoom out, fit to visible nodes |
| Labels toggle | Shows every edge label, or only those on the selected node |
| Reset | Re-runs the layout |
| Keyboard | Tab focuses nodes, Enter selects, Esc clears |
| Group chip | Shows or hides that group; a hidden selected node gets deselected |

**Node rendering:** a circle sized by degree (r = 14 + min(deg, 12) × 1.2). It shows white initials inside, the name below, and a red outer ring if Entity-Listed.

**Edge rendering:** directed, with an arrowhead that stops at the target's radius.
- `t`: purple, width scaled by √weight
- `o` with Entity List, charge or investigation: red
- `p`: dashed grey
- `r`: solid grey

## 5. Side panel

- **Details:** group tag, status tags, description, Sayari link, connections list (each one clickable) and sources.
- **Characters:** a card for each actor, grouped by group tag. Each card shows an initials badge, the name, the role (first sentence) and tag pills. A search box filters by name, description and tags. Clicking a card selects that node.
- **Relationships:** the `Source → Target : Label` list with an evidence badge, filterable by evidence type, and clickable.
- **Share:** copy link, QR code, embed `<iframe>` snippet, copy SVG markup, and Download PNG. The PNG button is hidden when the page runs inside a sandboxed frame. The canonical URL is set in one constant, `CANONICAL_URL`.

## 6. Content sections

- **Story:** about 350 words explaining the five layers, with five key readouts and cited sources.
- **Timeline:** 18 dated events; official or critical events get red markers.
- **Method & caveats:** how the data was pulled, what was left out, and the denials.
- **Sources:** a numbered list with Sayari records linked from each actor.

## 7. Non-functional requirements

- **Performance:** at most 150 nodes and 300 edges render smoothly. The layout is O(n²) per tick, which is fine at this size.
- **Accessibility:** focus is visible; nodes are buttons with `aria-label`; colour is never the only signal (tags are also written out, and line style encodes evidence); targets are at least 44px.
- **Themes:** light and dark via `light-dark()`; colours are re-read when the theme changes.
- **Security:** all strings are escaped before they go into markup.
- **Privacy:** no residential addresses or ID numbers.
- **License:** CC BY-NC 4.0 for the content and MIT for the code.

## 8. Out of scope for v1

Live Sayari or Tavily API calls from the browser, user editing or saving, multiple maps, and authentication.

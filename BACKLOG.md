# Backlog

Priority: **P0** must have · **P1** should · **P2** could. Size: S < ½ day · M ≈ 1 day · L > 2 days.

## Done (v1.0)

| ID | Item | P | Size |
|---|---|---|---|
| BL-01 | Force layout with group anchors and fit-to-view | P0 | M |
| BL-02 | Initials nodes sized by degree; red ring for Entity List | P0 | S |
| BL-03 | Directed edges with arrowheads, evidence styling, trade weight | P0 | M |
| BL-04 | Zoom (wheel, buttons), pan, node drag, fit, reset | P0 | M |
| BL-05 | Group filter chips | P0 | S |
| BL-06 | Details tab: tags, description, Sayari link, connections, sources | P0 | S |
| BL-07 | Characters tab: initials cards with tag pills and search | P0 | M |
| BL-08 | Relationships tab: `Source → Target : Label`, evidence filter | P0 | S |
| BL-09 | Share tab: copy link, QR, embed snippet, copy SVG, PNG download (feature-detected) | P1 | M |
| BL-10 | Stats line, story, timeline, method, sources, CC BY-NC footer | P0 | S |
| BL-11 | Light and dark themes, keyboard access, responsive layout to 360px | P0 | M |
| BL-12 | Concept, spec, plan, backlog, README | P0 | S |

## Next

| ID | Item | P | Size | Acceptance |
|---|---|---|---|---|
| BL-13 | Set `CANONICAL_URL` to GitHub Pages | P0 | S | QR and embed resolve publicly |
| BL-14 | Confirm whether Megaspeed directors Hu Min, Meng Shuqi and Liu Jing are the same people as 胡敏, 孟书奇 and 刘静 in the 7Road chain | P0 | M | Edge changes from "name match" to confirmed, or is removed |
| BL-15 | Merge duplicate Sayari records (Aivres Systems vs. Aivres System; three Tan Yong Pong records) | P1 | S | One node per legal entity; counts summed and footnoted |
| BL-16 | Per-edge `source` and `date` fields shown in the Relationships tab | P0 | M | Every edge cites at least one source |
| BL-17 | Move the data to `data/*.json` with an inline fallback | P1 | S | The page works both from `file://` and from Pages |
| BL-18 | Post-hearing update (Dec 1 House, Dec 3 Senate Banking) | P0 | M | New actors and edges, dated |
| BL-19 | Timeline scrubber that filters edges by date | P1 | L | Dragging to Nov 11 hides Nov 12+ edges |
| BL-20 | Path finder between two actors (BFS) | P1 | M | Highlights the shortest path, lists the hops |
| BL-21 | Trade Sankey: country → shipper → Speedmatrix | P2 | L | Totals match Sayari facets (2,063) |
| BL-22 | Add Megaspeed (Thailand) and Apex to Sayari once records appear | P2 | S | Sayari links present |
| BL-23 | Shareable deep links (`#SPM`) that select a node on load | P1 | S | Opening `…#SPM` selects Speedmatrix |
| BL-24 | Corrections log and contact | P1 | S | A visible page section with dated entries |
| BL-25 | CI: JSON schema check, link checker, Playwright screenshots | P2 | M | GitHub Action passes on PR |
| BL-26 | Accessibility audit (axe) and a screen-reader text alternative of the graph | P1 | M | No serious axe violations |
| BL-27 | Add an Nvidia → Aivres/Inspur supply path from Sayari, if one exists | P2 | M | A path appears, or a "none found" note |
| BL-28 | Localisation: Chinese-name aliases shown on cards | P2 | S | Cards show 中文 names where Sayari has them |

## Open questions
- Does the board's Wachtell investigation report become public, and when?
- Will BIS add more Megaspeed affiliates (Australia, Megaspeed International Sdn Bhd)?
- Is the alternate Aivres record (128 shipments) the same legal entity as the main one?

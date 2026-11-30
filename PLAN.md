# Delivery plan

Assumes one person working part-time. Each phase ends with something you can ship.

## Phase 0: Research (done, Nov 30, 2026)
- Tavily: resignation, reinstatement, Megaspeed, Li Ming, Entity List, Congress, guarantees.
- Sayari: Megaspeed beneficial owners and network; Speedmatrix suppliers and trade facets; Aivres → Inspur ownership; Nvidia subsidiaries; watchlist.
- **Output:** the 56 actors and 75 edges embedded in `index.html`.

## Phase 1: MVP map (done in v1.0, this commit)
- Relationmap-style canvas: initials nodes, directed labelled edges, zoom, pan and drag.
- Side panel with Details, Characters, Relationships and Share tabs.
- Stats line, story, timeline, method, sources, and a footer with the license.
- Concept, spec, plan, backlog and README.
- **Exit criteria:** no console errors; renders at 390px and 1280px; every Sayari-backed actor links out.

## Phase 2: Publish (day 1)
1. Create the GitHub repo `nvidia-saga-network` and push.
2. Turn on GitHub Pages (main / root).
3. Set `CANONICAL_URL` in `index.html` to the Pages URL and push again.
4. Make the Claude artifact public, if you want that.
- **Exit criteria:** the QR code and embed snippet point to the public URL.

## Phase 3: Evidence depth (week 1)
- Split the data out to `data/actors.json` and `data/relationships.json`. Keep an inline fallback for single-file hosting.
- Add a `source` and `date` to every edge, not just to actors.
- Re-pull Sayari after the Dec 1–3 congressional sessions and add the new actors.
- Resolve the open entity questions (BL-14, BL-15).

## Phase 4: Analysis features (weeks 2–3)
- Timeline scrubber that shows the network as of a date.
- Path finder ("how is X connected to Y?").
- Trade-flow view: a Sankey of departure country → shipper → Speedmatrix.

## Phase 5: Hardening (week 4)
- Automated checks: data schema validation, link checker, Playwright screenshots in CI.
- Accessibility audit and a keyboard-only walkthrough.
- A corrections log page.

## Risks

| Risk | Mitigation |
|---|---|
| Story moves fast (Congress Dec 1–3) | Dated "as of" stamp; Phase 3 re-pull |
| Wrong match between same-name entities | Edges built on name matches are labelled; caveat in Method |
| Defamation exposure | Allegations labelled, denials included, no private addresses, corrections contact |
| Sandboxed hosts block downloads and QR | Feature-detect and hide, with copy fallbacks |

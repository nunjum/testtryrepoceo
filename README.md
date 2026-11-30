# Trace Map: the Nvidia saga connection map

A relationship map of the November 2026 Nvidia affair, modelled on [relationmap.io](https://relationmap.io/map/epstein-files-connection-map-48598772). It traces **56 characters** and **75 relationships** across Nvidia, the Megaspeed shell network, its hardware suppliers and the governments investigating. Seven of those companies are now on the U.S. Entity List.

Built for **S11: Research the NVIDIA saga using Sayari & Tavily**. Data pulled Nov 30, 2026.

## What it does

| Feature | Detail |
|---|---|
| Views | Top tabs: Map · Assembly · Story · Timeline · Method · Sources (hash-routed) |
| Assembly | The news as a chip build: 8 stages from wafer to data hall, with an isometric exploded GPU, play/step, product vs news labels, a country route strip, and "show these actors on the map" |
| Map canvas | Dot-grid board; initials badges sized by connections; directed, labelled arrows; zoom, pan and drag; Fit and Re-layout |
| Evidence styling | Registry (solid grey) · Trade (purple, width = shipment records) · Reported (dashed) · Official action (red) · red ring = Entity List |
| Details tab | Tags, description, Sayari link, every relationship, cited sources |
| Characters tab | relationmap-style cards: initials, role, status pills (Entity List, Charged, Shell signals…), search |
| Relationships tab | `Source → Target : Label` list, filterable by evidence type |
| Share tab | Copy link, QR code, iframe embed, copy SVG, PNG download (hidden inside sandboxed frames) |
| Story / Timeline / Method / Sources | Five-layer narrative with footnotes, 18 dated events, caveats and denials, 24 sources |
| Profiles | Illustrated portrait by actor type with a country badge (illustration, not a photo) |
| Deep links | `#map-SPM` opens with Speedmatrix selected; `#assembly` opens the build |

## Key findings (from Sayari)

1. **1,294 of 2,063** inbound shipment records to Speedmatrix (Jan 2025–Feb 2026) name **Aivres Systems** as shipper. Sayari places Aivres under the Entity-Listed **Inspur**.
2. Megaspeed's Singapore directors share names with people in the ownership trail of China's **7Road** group. This is a name match only and still needs confirming (BL-14).
3. The Malaysian subsidiaries were all registered in early 2024 and are flagged for **mass business registration**.
4. A watchlist screen found nothing before the **Nov 23 Entity List** rule, which came out the same day Huang was reinstated.

## Repo layout

```
index.html          the whole site (self-contained)
src/template.html   page template; data is injected at /*DATA*/
docs/CONCEPT.md     idea, audience, story layers, principles
docs/SPEC.md        data model, layout, interactions, non-functional requirements
docs/PLAN.md        phases, exit criteria, risks
docs/BACKLOG.md     done / next items with acceptance criteria
```

## Run and deploy

No build step is needed. Open `index.html` in a browser, or publish it with GitHub Pages:

```bash
git init && git add . && git commit -m "Trace Map: Nvidia saga v1.0"
git branch -M main
git remote add origin https://github.com/<you>/nvidia-saga-network.git
git push -u origin main
# GitHub → Settings → Pages → Deploy from branch → main / (root)
```

Then set `CANONICAL_URL` near the top of the script in `index.html` to `https://<you>.github.io/nvidia-saga-network/`, so the QR code and embed snippet point to the public site.

## Editing the data

Characters (`N`), relationships (`E`) and sources (`S`) are plain arrays in the `<script>`. Status tags live in `TAGS`, and initials overrides in `INI`. See `docs/SPEC.md` §2 for the schema.

## Ethics and license

Allegations are labelled as allegations, and the denials (Megaspeed, Nvidia, Beijing, Malaysia, Supermicro) are included. Residential addresses and ID numbers are left out. The map is an interpretation of public records and reporting, not a finding of fact.

Content **CC BY-NC 4.0** · Code **MIT**.

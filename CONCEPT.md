# Concept: The Huang Affair, a connection map

## One line

A shareable, single-page relationship map of the November 2026 Nvidia saga. It traces who connects to whom across Nvidia, the Megaspeed network, the companies that supplied its servers, and the governments investigating. Every link is backed by a corporate record (Sayari) or a cited report (Tavily).

## Inspiration

[relationmap.io: Epstein Files Connection Map](https://relationmap.io/map/epstein-files-connection-map-48598772). That map packages a complex story into a few simple parts:

| relationmap.io pattern | What we borrow |
|---|---|
| "Characters" with initials badges, a one-line role and tag pills | Actor cards with initials, role, a **group tag** and **status tags** (Entity List, Charged, Under investigation, Denies wrongdoing, Shell signals…) |
| Relationships listed as `Source → Target : Label` | The same directed, labelled edge list, plus an evidence type for each edge (registry / trade / reported / official) |
| Stats line: `21 characters · 37 relationships · views` | `56 characters · 75 relationships · 7 Entity-Listed` |
| Share panel: link, QR code, embed iframe, copy and download image | Copy link, QR code, embed snippet, copy SVG, and PNG download where the host allows it |
| Long article description with inline source links | A "Story" section that explains the map, with numbered sources |
| Footer disclaimer and CC BY-NC 4.0 | Same: it's an interpretation of public records and reporting, and allegations are not findings |

We add what an investigation needs and a drawing tool doesn't: **evidence typing**, **links to Sayari records**, **trade-volume weight** on edges, and a **timeline**.

## Who it's for

- **Primary:** journalists, analysts and students working on S11 ("Research the NVIDIA saga using Sayari & Tavily") who want to see the corporate structure behind the headlines.
- **Secondary:** compliance and trade-control readers checking exposure to Megaspeed-linked companies.
- **Tertiary:** general readers following the story who want a map, not 40 articles.

## The story it tells

1. **The personal layer.** Huang, his reported relationships, the board, his reinstatement.
2. **The corporate layer.** Megaspeed International goes from 7Road's Singapore spin-off to Swiftdata ownership to Malaysian, Indonesian, Thai and Australian subsidiaries.
3. **The hardware layer.** Who shipped into Speedmatrix. 63% of inbound shipment records come from Aivres Systems, which Sayari places under the Entity-Listed Inspur.
4. **The state layer.** BIS, DOJ, Singapore, Malaysia, Congress, the White House and Beijing.
5. **The money layer.** Nvidia's guarantees, neocloud commitments and supply agreements.

## Principles

- **Evidence first.** Every edge carries its evidence type. Every actor backed by a record links to Sayari.
- **Allegations stay labelled as allegations.** Denials appear alongside the claims.
- **No doxxing.** Addresses and ID numbers stay out of the map even when the source records include them.
- **One file.** `index.html` runs anywhere: a GitHub Pages site, a Claude artifact, or a laptop with no network for data.

## Success looks like

- A first-time visitor understands the five layers within 30 seconds of loading.
- Any edge can be traced to its source in two clicks.
- The map can be embedded in a class page or a blog with one copied snippet.

## v2 idea: the news as an assembly

An Nvidia GPU is assembled from parts made in Japan, Korea, Taiwan and the U.S. before it reaches a data hall. The **Assembly** view walks through that build, from wafer to rack, and pairs each physical layer with the part of the story found at the same point in the chain. For example, the interposer that joins compute to memory is paired with Megaspeed, the company that joined Nvidia's chips to Chinese demand. The eight HBM stacks are paired with the eight bodies now investigating. The aim is to show readers how a chip is built and where the scandal plugs into it.

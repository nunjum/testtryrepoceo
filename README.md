# The Huang Affair Network: Nvidia, Megaspeed and the chip-diversion trail

An interactive investigative map of the people and companies in the November 2026 Nvidia saga. In 11 days, Jensen Huang resigned and was reinstated as CEO, and the U.S. Commerce Department put six Megaspeed-linked companies and an Alibaba subsidiary on the Entity List.

**Data:** Sayari (corporate registries, beneficial ownership, trade/shipment records, risk flags) and Tavily (news and official statements). Compiled Nov 30, 2026.

## What's on the site

- **Network graph.** About 55 actors in 7 groups: Nvidia corporate, Nvidia people, the Megaspeed network, hardware suppliers, China-side actors and end users, governments and Congress, and deals and partners. Click a node to open its file. You can drag nodes and filter by group. Line style shows the kind of evidence: registry, trade, reported, or official action.
- **Findings** from Sayari:
  1. 1,294 of 2,063 inbound shipment records to Speedmatrix Sdn Bhd (Jan 2025–Feb 2026) name **Aivres Systems** as shipper. Sayari places Aivres under Inspur, which is Entity-Listed, and flags it under the BIS 50% rule.
  2. Megaspeed's Singapore directors (Hu Min, Meng Shuqi, Liu Jing) share names with people in Sayari's ownership trail for the Chinese 7Road (第七大道) group. A Ningbo partnership flagged as SOE-owned sits further up that chain. This is a name match on partial paths, not a confirmed identity.
  3. Shell-company signals: the Malaysian subsidiaries were all registered in early 2024 and are flagged for mass business registration. Megaspeed's Singapore address is flagged for mass use.
  4. A watchlist screen found nothing before the Nov 23 listing. The Sayari records now carry BIS flags.
  5. Nvidia's own offshore subsidiaries (BVI, Cayman, Mauritius, Hong Kong).
  6. The guarantee and financing side of the story ($118B maximum exposure).
- **Timeline** from 2015 to the congressional sessions on Dec 1–3, 2026.
- **Searchable actor directory** with a Sayari link for every record-backed actor.
- **Sources and caveats.** Allegations are labelled as allegations, and denials from Megaspeed, Nvidia, Beijing and Malaysia are included.

## Run it

It's a single self-contained `index.html` with no build step. Open it in a browser, or serve it with GitHub Pages:

```bash
git init && git add . && git commit -m "Nvidia saga network map"
git branch -M main
git remote add origin https://github.com/<you>/nvidia-saga-network.git
git push -u origin main
# Settings → Pages → Deploy from branch → main / root
```

## Ethics

Residential addresses and personal ID numbers that appear in the source records are left out on purpose. Shipment counts are record counts, not dollar values or chip volumes. No one on the map has been convicted of anything in connection with this affair.

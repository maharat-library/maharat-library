---
name: map-storytelling
description: Make honest, readable maps for travel and history content: right projection, clean labels, route storytelling, and correct attribution.
---

# Map Storytelling

Adapted from geospatial-mapmaking in the awesome-muse-skills catalog (see ATTRIBUTION.md), rebuilt for creators: route maps, historical overlays, and the attribution rules that keep you legal.

## 1. The map makes a claim

Decide the one claim first (route taken, territory changed, distance traveled). Choose projection for the message: equal-area for area comparisons, conformal/local for routes and shapes. Web Mercator inflates high latitudes — never use it to compare country sizes.

## 2. Labels are the craft

Prioritize features; few, large, haloed labels beat many small ones. Arabic labels: check shaping and direction in the final render, keep place-name spelling consistent, and never let labels cover the route or data they describe. Add scale, north arrow and a locator inset when the audience may be lost.

## 3. Storytelling without distortion

Animate the route along the real path, reveal stops in narrative order, use historical boundaries dated and sourced — a crisp border implies crisp knowledge, so mark uncertain boundaries as uncertain. Choropleths show rates, never raw counts on unequal areas. Blocking privacy gate before delivery: no route endpoint or stop may identify a home, lodging, or workplace at street precision. Trim or generalize endpoints (begin and end at a public landmark or area, not an address), drop or blur street-level stops, and confirm posting is delayed — never a live or current location. Re-render and re-inspect the final map at full size; any endpoint or stop still identifiable at street precision blocks delivery.

## 4. Attribution and rights

OpenStreetMap data requires visible attribution (© OpenStreetMap contributors, ODbL). Google Maps screenshots are not licensed for publishing. Check every basemap/tile source's terms, keep the source link as proof, and credit archival maps with archive + date.

## Honest limits

A beautiful map with wrong data is worse than no map. Historical boundaries and place names are contested — date and source every claim.

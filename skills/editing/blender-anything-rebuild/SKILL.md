---
name: blender-anything-rebuild
description: Rebuild a real place to scale in Blender from a walkthrough video with blender-anything — solved cameras, centimetre error reporting, measured/estimated/guessed evidence table, and a render-vs-clip frame check. Adapted workflow; tool linked, not bundled.
---

# Blender Anything Rebuild — A Place to Scale From Video

Adapted workflow built around blender-anything by TiElixir (MIT, https://github.com/TiElixir/blender-anything), trialled at commit `04adc9f`. The job it owns: turn a walkthrough clip of a room or courtyard into a Blender scene whose cameras and dimensions are solved from marked points, not eyeballed — with the error stated in centimetres. No upstream text or code is copied; see `ATTRIBUTION.md`.

## 1. Mark, solve, read the error — in that order

Extract frames, mark the same physical points across frames (corners, tile joints, door edges), and let the solver recover camera positions and focal length. Then read its own uncertainty report before trusting anything: per-point standard error, median and p90 position error, focal length against any known value. A point with a large reported error is flagged, not hidden — in our trial one corner solved 10.6 m from truth and the tool itself reported ~0.95 m uncertainty on it. Drop or re-mark such points; never average them away silently.

## 2. Evidence table on every object

Every rebuilt object carries a label: **measured** (solved from marks), **estimated** (inferred from measured neighbours), or **guessed** (placed by eye). The delivery states the counts — for example "10 measured / 1 estimated / 0 guessed" — so a reader knows exactly how much of the scene is evidence and how much is dressing. Untagged objects are a defect.

## 3. Prove it with a frame, not a claim

Render one frame from a solved camera at the same moment as a clip frame and lay them side by side. Geometry lines — tile joints, door frames, roof lines, shadows — should line up. If they drift, the marks or the solve are wrong, whatever the numbers said. Exposure and colour are a separate fit; geometry first.

## Trial record (2026-12-31)

Two bundled synthetic examples, solved in isolation and compared against known truth. Night room: 24/24 cameras, median position error **0.82 cm**, p90 1.98 cm, focal 636.2 px against a true 640, room height within 0.89 cm. Courtyard: 24/24 cameras, median **1.63 cm**, p90 4.16 cm, focal 642.3 px. The published claims (0.8 cm / 1.6 cm) reproduced almost exactly. Blender 5.0.1 headless rebuilt both scenes (36 and 69 objects) and one rendered frame per scene lined up with the clip frame near pixel-for-pixel in geometry. Solve time on a small CPU VM: 81 s and 229 s.

## Honest limits

- The trial scenes are synthetic with script-placed marks. That proves the solver, the rebuild chain, and the published numbers — **not** real phone footage accuracy, which the upstream README itself says is worse. The agent marking loop on real frames was not exercised. First production use should be a neutral room clip, marks placed by the agent, errors reported before reliance.
- Blender is a heavy dependency (~1.2 GB installed) and CPU solve/render is slow on small machines.
- It is not one-click: a detailed room can take an hour or more of marking rounds.
- Run third-party code pinned and isolated, with no network, until its behaviour on your material is known.

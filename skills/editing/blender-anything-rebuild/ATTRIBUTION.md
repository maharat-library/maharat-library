# Attribution

Adapted workflow text built around blender-anything by TiElixir, MIT License, verified at source 2026-12-31: https://github.com/TiElixir/blender-anything — trialled at commit `04adc9f1490c1af231711d3dea0bd6f707900f00`. Blender itself is GPL-licensed by the Blender Foundation and is a separate dependency. No upstream code or text copied; tool linked, not bundled.

Trial record (2026-12-31, isolated execution, synthetic bundled examples only): night room 24/24 cameras solved, median position error 0.82 cm, p90 1.98 cm, focal 636.2 vs true 640, room height Δ0.89 cm; courtyard 24/24, median 1.63 cm, p90 4.16 cm, focal 642.3. Blender 5.0.1 headless rebuilt both scenes (36/69 objects); rendered frames matched clip frames near pixel-for-pixel in geometry. Caveat recorded in the skill: synthetic scenes with script-placed marks prove the solver and published numbers, not real-footage accuracy; agent marking on real frames untested.

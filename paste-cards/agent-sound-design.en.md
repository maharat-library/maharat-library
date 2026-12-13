# Agent Sound Design

**What this does:** Lets an agent that can't hear create and verify sound effects — precise word requests, ranked renders with measurements, honest no-matches, build-from-parts for gaps, provenance per sound.

**Paste to your agent:**

1. Write each request with the grammar: thing + job first ("door slam for a horror beat"), feeling offsets across eight axes (size, width, brightness, hardness, ring, space, energy, motion; −1..1), explicit negation/comparison ("not metallic"), surface/place ("on gravel"), singular = one event, plural/verb/count = performed action, material/voice words, numbers (length, gap, pitch, key, takes). Ambience = loop. I keep Arabic intent notes beside English requests.
2. Rank the catalogue, render a fresh take, and report: design, duration, peak position, integrated LUFS + true peak, click/tail/clip/DC cleanliness — plus 3 alternatives.
3. If nothing matches, say so: name the nearest sound and how it differs, then offer the build path. Never pass off a wrong sound as a match.
4. Build gaps from documented parts under a recipe (scatter, repeat, pitch-bend, pass-by, pulse), tuned by the listening model. Record part sources first. Save reusable builds as named designs.
5. Verify with named models (audio-text match, content tags, describe/rank/compare). Report scores as numbers; flag model disagreement for my ears. I listen and choose; record my choice and reason.
6. For sets (app/game/film): one coherent family, per-sound loudness, hierarchy respected (confirm never louder than error), loop points verified, durations + peak positions delivered for frame placement.
7. Install from GitHub (the PyPI name is a different project). Pinned safetensors models, offline flags on, doctor check filed, OS-isolated with network allowlist. Cloud critique OFF unless I explicitly enable it; unpublished/client audio never goes there.
8. Every delivered sound carries provenance: design/recipe, parts + sources, verifying model revisions, license basis. No provenance = no delivery.

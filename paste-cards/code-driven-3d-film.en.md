# Paste card: Code-Driven 3D Film

Copy the text below and paste it to your AI agent.

---

1. Produce a [duration]-second 3D film about [subject] entirely from code (Blender headless from Python). First write the production brief — story beats, visual rules, palette, lighting, what is never shown, delivery format — and a shotlist: one row per shot with id, builder script, cut length and handles. Show me both before any geometry.

2. Build one shared toolkit module (scene setup, materials, lighting rigs, camera helpers, highlight rolloff), then one builder script per act importing it. Generated geometry and procedural materials only; any external asset needs its license logged first.

3. Critique each act against the brief like a director, then apply fixes in a second pass. Keep per-act iteration notes so every decision traces to the critique that caused it.

4. Render test stills at reduced resolution for every shot and show me the contact sheet. Then render the queue one Blender process at a time behind a GPU lock — never parallel renders. Record any sample or scale reductions honestly.

5. Score every shot for clipped highlights, lifted blacks and dull color with a QC script; shots outside the agreed bands go back with numbers attached. Generate the edit, grade and mix as code from the shotlist and cue sheet, cuts on the music's beat grid.

6. Keep an audio manifest: every music/SFX file with source and license; download audio from its source, never redistribute files whose license forbids it. Run first renders in OS-level isolation with pinned Blender/ffmpeg versions, and pass a full-resolution sensitive-data check before publishing.

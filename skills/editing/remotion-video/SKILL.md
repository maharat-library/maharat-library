---
name: remotion-video
description: Plan programmatic videos with Remotion: animated Arabic text, transitions, data-driven scenes, and a render checklist. Original workflow text.
---

# Remotion Video Workflow

Original workflow skill. Remotion (remotion.dev) renders video from React components; this skill is about planning scenes so renders are deterministic and re-runnable, with Arabic/RTL specifics.

## 1. Storyboard in frames, not seconds

Define fps, resolution and scene list first; every animation is a function of frame number, so timing survives re-renders. One idea per scene; text enters on the word it supports.

## 2. Arabic text animation

Load the Arabic font explicitly and wait for it before rendering frames. Animate whole words/lines, not letter-by-letter (letter animation breaks Arabic joining). Set direction rtl per text block and test numbers/English inside lines at still-frame stage.

## 3. Data-driven scenes

Feed scenes from a data file (titles, numbers, images) so variants render without code edits. Treat every data value as text only — never render raw HTML from data — and confine asset paths to the project folder, rejecting absolute paths, `../` escapes, symlinks that resolve outside the project folder, and remote URLs unless the user explicitly approves them. Keep assets local with known licenses; music and fonts carry their own terms — Remotion itself has a company license for larger teams, check before commercial scale.

## 4. Render checklist

Still-frame contact sheet of every scene before full render; check clipped text, reversed direction, safe areas. Render, measure loudness around −14 LUFS, keep the project so a typo fix is a re-render, not a re-edit.

## Honest limits

Remotion needs a developer or an agent who codes; the paste card plans the video, it does not render by itself. Check Remotion's license for your team size. For production depth in code — metadata-derived duration, premounting, spring timing, the captions pipeline, transition arithmetic — see Remotion Production Rules, which carries this plan into a deterministic render.

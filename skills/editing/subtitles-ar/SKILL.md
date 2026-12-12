---
name: subtitles-ar
description: Create readable Arabic subtitles: cue timing, reading speed, RTL line breaks, SRT/VTT delivery, and a mute-watch QC pass.
---

# Arabic Subtitles

Adapted from subtitle-pro in the awesome-muse-skills catalog (see ATTRIBUTION.md), rebuilt for Arabic: reading speed, dialect choices, and RTL pitfalls the generic version never mentions.

## 1. Transcribe, then decide the register

Auto-captions (Whisper etc.) get you a draft, never a deliverable: errors cluster in names, numbers and dialect words. Decide before editing: فصحى مبسطة for reach, or the speaker's dialect kept as spoken for authenticity? Mixed registers inside one video read as mistakes. Keep a term list for names and jargon.

## 2. Timing and reading speed

One idea per cue, max 2 lines, about 35–42 characters per line for Arabic. Minimum ~1 second, maximum ~7 seconds per cue; reading speed around 15–18 characters/second for Arabic viewers (slower than English norms — diacritic-free Arabic needs context). Cues appear as speech starts, clear at natural pauses, and never straddle a shot cut awkwardly.

## 3. RTL line discipline

Break lines at phrase boundaries, never inside a phrase. Test the dangerous cases before delivery: numbers, embedded English words, percentages and dates flip direction inside Arabic lines. Punctuation belongs at the visual end of the sentence — check it in the actual player, not the editor.

## 4. Deliver and QC

Sidecar SRT/VTT by default (toggleable, searchable); burned-in only when the platform needs it, with high-contrast text outside the platform UI safe area. Before delivery or burn-in, escape subtitle text as plain text: strip or escape markup tags and control sequences (such as `<...>` or `{\...}` overrides) coming from transcripts or sources, so players render words, not formatting commands. QC: watch muted with subtitles only — if you cannot follow it, viewers cannot either. Validate the file syntax; one malformed timestamp breaks everything.

## Honest limits

Auto-transcription of dialects is still imperfect; a human pass over names and numbers is not optional. Subtitle files do not fix bad audio.

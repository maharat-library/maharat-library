---
name: silence-cut-trimming
description: The boring first pass, done honestly — lossless trims before the edit, silence cuts tuned to Arabic speech rhythm, breaths and pauses preserved, every cut reviewed before it ships. Original workflow; tools referenced with licenses.
---

# Silence Cut & Trimming — The Boring First Pass

An original workflow built for this library. Most talking-head footage is 40% dead air, false starts, and hunting for the good take. Machines are good at finding silence; humans are good at knowing which pause was the point. Tools referenced (see docs/candidates.md #109–#110): LosslessCut (GPL-2.0, link/recommend only) for trims without re-encoding, and auto-editor (Unlicense) for automatic silence removal. No code or text copied from them.

## 1. Trim lossless first, edit second
Before any creative edit, pull the good segments out of long takes without re-encoding: full quality, seconds not minutes, originals untouched in the archive. Honesty check: lossless cuts land on keyframes, so the exact frame you picked may shift by a second or two — fine for segment extraction, not for frame-accurate jokes. Name segments by content (`hook-take2`, `story-middle`), not by timestamp soup.

## 2. Silence thresholds for Arabic rhythm
Default silence settings are tuned for fast English delivery. Arabic speech — especially dialect storytelling and formal narration — breathes differently: longer connective pauses, emphasis held before the key word. Start conservative: cut only silences longer than ~0.7s, keep ~0.15s of padding on each side so words do not clip, and test on one minute before batching the whole file. If it sounds like a newsreader on fast-forward, the threshold is wrong, not the speaker.

## 3. Breaths and pauses are content
A breath before a hard sentence, a pause after a punchline, the beat while a guest decides to be honest — auto-cutters delete all three. Mark protected zones before cutting: emotional beats, comedic timing, anything where the face is doing the work. Rule: silence with expression stays; silence with a blank stare goes.

## 4. Review the cuts, not just the result
Export a cut list (timestamps removed, total time saved) and spot-check at least the first, middle, and last cut at full speed with headphones. Listen for clipped word-endings — Arabic final letters and tanween vanish first. If more than one cut in ten needs repair, loosen the threshold and redo; repairing fifty cuts by hand is slower than the manual edit you were avoiding.

## 5. Keep the receipts
Save the project/cut-list file beside the export, keep originals read-only, and note the settings used (threshold, padding, tool + version) in the project notes. Next episode starts from proven settings instead of folklore, and any cut can be undone months later when a clip needs its pause back.

## Publish gate
Segments extracted lossless with keyframe shift understood; threshold tested on one minute of Arabic speech; protected beats marked; cut list reviewed first/middle/last with headphones; originals untouched and settings recorded. You judge the pauses — the skill removes the dead air.

## Honest limits
Silence cutting makes footage shorter, not better: a rambling take becomes a fast rambling take. It cannot fix echo, mumbling, or a weak script, and aggressive settings make every speaker sound identical. When the pause is the performance, cut by hand.

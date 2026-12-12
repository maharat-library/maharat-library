---
name: photo-restoration-upscale
description: Restore and upscale old, damaged, or low-resolution photos honestly — scan first, repair damage before upscaling, protect faces and identity with veto checks, and disclose AI reconstruction. Use for archival/family photos, thumbnails, posters, and print. Original workflow; tools referenced with their licenses.
---

# Photo Restoration & Upscale — ترميم الصور وتكبيرها

Original workflow built for this library. Reference tools (verified 2026-12-09, see docs/candidates.md #73–76): Real-ESRGAN (BSD-3-Clause) for general restoration/upscaling, GFPGAN (Apache-2.0 except listed third-party components) for faces, Upscayl (AGPL-3.0 — recommend/link only, no code copied) as a non-coder app. CodeFormer is non-commercial only — never use it for paid/client work.

## 1. Start from the best source
Scan prints at 600 dpi minimum (1200 for small prints), TIFF/PNG, no scanner "enhance" filters. For phone photos, use the original file, never a WhatsApp/Facebook-compressed copy. Keep an untouched master; every step works on a copy.

## 2. Diagnose before touching
List the damage: scratches, folds, fading, color cast, blur, noise, JPEG blocks, missing areas. Decide the honest target: *clean and readable*, not *a different photo*. Anything the model would have to invent (a missing eye, unreadable text) is reconstruction, not restoration — flag it before starting.

## 3. Order of operations
1. Geometry: straighten, crop borders.
2. Damage repair: dust/scratches/folds (clone/heal at 100% zoom).
3. Tone and color: white/black points, fade correction, cast removal — measured, not eyeballed into a new look.
4. Face restoration only if faces are actually degraded (GFPGAN-style), at the lowest strength that helps.
5. Upscale last (Real-ESRGAN/Upscayl), 2× before 4×; check whether 2× already meets the output size.

## 4. Identity vetoes (stop and redo weaker, or stop entirely)
- A face no longer looks like the same person to someone who knows them.
- Invented details presented as real: jewelry, text, logos, background objects that were not in the source.
- Skin turned plastic, eyes with mismatched catchlights, teeth merged.
- Arabic signage/calligraphy "restored" into gibberish letters — upscale text areas separately or leave them soft; never let the model redraw script.
Compare before/after side by side at 100% and at final output size; both must pass.

## 5. Output and disclosure
Export for the destination (print: TIFF/300 dpi at size; social: sRGB JPEG/PNG), keep the master and the restored file side by side with clear names (`name_master.tif`, `name_restored_v1.png`). When publishing a heavily reconstructed image, say so in the caption ("AI-restored from a damaged print"). For archival/journalistic use, reconstruction beyond cleaning needs an explicit label — or don't publish it as a document.

## Publish gate
Identity vetoes checked by a human who knows the subject where possible; no invented text/details; master preserved; disclosure written. Blocking sensitive-data gate: inspect text and background regions at final output size for real sensitive content the restoration or upscale has made legible (documents, addresses, licence plates, screens, identity details); redact or re-crop every hit, re-export, and re-inspect at final output size — any unresolved hit blocks publishing. Strip location/device metadata (EXIF/GPS) from the exported file before delivery. You publish — the skill prepares and audits.

## Honest limits
Upscaling adds plausible detail, not true detail; a 4× result is an interpretation. Models are weakest on Arabic text, hands, and crowded faces. Restoration cannot recover information that was never captured.

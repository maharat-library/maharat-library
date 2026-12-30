---
name: local-arabic-dictation
description: Local Arabic dictation and fast first-pass transcription with a personal term dictionary, spoken-time normalization, and negation/number protection. Use when Egyptian dialect dictation must stay on-device, technical terms are mixed into Arabic speech, or a quick transcript with word timings is needed before script-first alignment. Adapted workflow around LocalScribe by islamh-mahfouz (MIT); upstream linked, not bundled.
---

# Local Arabic Dictation — On-Device, Dialect-First

Adapted workflow built around LocalScribe by islamh-mahfouz (MIT, license verified at source https://github.com/islamh-mahfouz/LocalScribe): a macOS menu-bar app that turns Arabic or English speech into text at the cursor, fully locally, with a personal replacement dictionary and spoken-time normalization. This edition rebuilds the method Arabic-first: dictation stays on-device, the dictionary carries the speaker's own terms, and numbers, times, and negation are protected as high-risk tokens. Only the portable method is adapted; no upstream code or text is copied and the tool stays linked and separately licensed; see `ATTRIBUTION.md`.

## 1. Dictate locally, insert safely
Speech is recognized on the device; no account, API key, or cloud round-trip. Insert text only into the field that had focus when dictation started; if focus changed, stop and offer copy instead of pasting into the wrong window. Never press Return or Send. Secure/password fields are refused. If clipboard paste is the fallback, restore the previous clipboard where possible and warn that clipboard managers may retain the text.

## 2. Personal dictionary first
Maintain an editable replacement dictionary for terms the recognizer hears phonetically: product names, tools, people, places. Entries match whole words with Arabic-aware boundaries, including the conjunction waw prefix. Protect filenames, URLs, identifiers, and hashtags from rewriting. Preview before/after when adding entries. A public dictionary ships generic terms only; a speaker's personal dictionary stays private and is never published.

## 3. Spoken time and number protection
Normalize spoken times only in time contexts: «ستة إلا ربع» becomes 5:45 and «خمسة ونص» becomes 5:30, while «خمسة ونص جنيه» stays a price, never a time. Numbers, currencies, percentages, dates, and negation words are high-risk: flag low-confidence ones for review instead of presenting the whole transcript as certain. One flipped negation reverses an instruction.

## 4. Mixed-language speech
Many Arabic speakers embed English technical terms mid-sentence. A recognizer that detects one language per recording will spell those terms phonetically in Arabic unless the dictionary covers them. Test mixed sentences explicitly — tool names, commands, file formats — and grow the dictionary from real failures, not guesses.

## 5. Fast first pass, script-first for final
A light local engine makes an excellent first-pass transcript and dictation tool: seconds, not minutes, with word timings. It does not replace script-first forced alignment when an approved script exists: final subtitles come from the approved text aligned to audio, with edit deletions detected, not from raw recognition. Use the fast engine to draft and compare; use alignment to certify.

## 6. Trial before trusting dialect claims
Published Arabic word-error rates on formal corpora do not prove spontaneous dialect performance. Trial on the speaker's own voice: negation, numbers and times, names, mixed English terms, low voice, fast speech, speech over music. Score error categories separately — negation, numbers, names, terms — not only overall WER.

## Publish gate
On-device processing verified; safe insertion with focus check and no auto-send; dictionary editable with protected identifiers; time normalization context-guarded with prices protected; mixed-language sentences tested; dialect trial on the speaker's voice with category scores; final subtitles still script-first where a script exists.

## Honest limits
A young tool may lack signed releases and broad testing; building from source and broad Accessibility permission are real costs. One-language-per-recording detection limits mixed speech. Fast recognition is a draft, not a certified transcript.

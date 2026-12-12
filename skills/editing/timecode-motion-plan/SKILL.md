---
name: timecode-motion-plan
description: First cut in, timed plan out — Arabic narration transcribed with timecodes (faster-whisper medium), SRT + readable timecode, then a shot/insert/motion table locked to the narration for the editor or an AI motion model. Original workflow; tools referenced with licenses.
---

# Timecode & Motion Plan — Timing Is the Real Challenge

An original workflow built for this library. Generating a beautiful motion shot is easy; landing it exactly on the word it illustrates is the hard part. The timecode transcript is the map of the whole job: the editor places inserts and motion from it, and any AI motion model needs it to know when each drawing starts and ends. Tools referenced: faster-whisper (MIT) for transcription, FFmpeg (LGPL-2.1+) for audio extraction and subtitle burn-in. No code or text copied from them.

## 1. Transcribe the first cut, not the script
Work from the actual first-cut audio — narration drifts from the written script, and inserts must match what is heard. Extract mono 16kHz audio, transcribe with faster-whisper `medium` for Arabic (small models mangle place names and dialect), word timestamps on, VAD on. Output two files: an `.srt` for players/editors, and a readable `[HH:MM:SS] line` timecode sheet for humans and models.

## 2. Fix names before planning
Machine Arabic hearing is good, not perfect: tribe names, towns, and numbers come out bent. Correct proper nouns against the script/sources before anyone builds on the transcript — a wrong name in the plan becomes a wrong caption, a wrong map label, a wrong search for archive material. Timing is usually right even when words are wrong; keep the timestamps, fix the text.

## 3. Build the shot/insert/motion table
One row per narration beat: start–end timecode, the spoken line, visual type (insert / archive / map / drawing / motion / stay on presenter), a one-line visual description, and transition in/out. Rules: every visual starts on or just before its word, never after; no visual outlives its sentence; maps zoom out to the next location instead of cutting cold; leave breathing rows where the face carries the emotion.

## 4. Hand the same table to humans and models
For the editor: the table plus SRT is the assembly instruction. For an AI motion model: each row becomes one generation prompt with explicit start/end seconds and duration — generate per beat, not one long clip, so timing errors stay local and cheap to redo. State the style lock (palette, line, era) once at the top so every generated beat matches. In the handoff, state explicitly whether processing is local or hosted: default to local for unpublished material, and get explicit confirmation before sending the transcript or table (which carry the unpublished narration) to any hosted AI motion model.

## 5. Burn a review copy
Burn the corrected SRT into a review MP4 so it plays with subtitles on phone and laptop without sidecar files. Review against the table: does each insert land on its word? Mark drift in seconds, fix the table first, then the edit — the table is the source of truth.

## Publish gate
Transcript from first-cut audio with medium model; proper nouns corrected; SRT + readable timecode saved; shot table covers every beat with start/end and visual type; review copy burned and checked against the table.

## Honest limits
Transcription will still miss dialect idioms and overlapping speech; a human ear must pass over names and numbers. The plan locks timing, not taste — it cannot decide which image is moving, only where it belongs.

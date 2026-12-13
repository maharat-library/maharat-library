# Paste card: Subtitle Resync

Copy the text below and paste it to your AI agent.

---

1. Repair the timing of [subtitle file] against [video] instead of re-timing it by hand. First diagnose the drift: measure the timing error at the first clear speech cue, a middle cue, and the last cue, and classify the fault — equal errors mean a constant offset, growing errors mean a frame-rate stretch, errors jumping at a scene boundary mean segment damage. Report the three measurements and the classification before changing anything.

2. Prepare clean inputs. Use the delivery cut's own audio as the alignment reference. Repair the subtitle text encoding to clean UTF-8 first so Arabic characters are intact. Sanity-match cue count and runtime against the video; if the subtitle file plainly belongs to a very different cut, stop and tell me instead of forcing a fit. Confirm I hold the right to use this subtitle text; timing repair does not change its rights.

3. Align the subtitle timeline to the soundtrack's speech activity with a speech-based synchronizer such as ffsubsync, choosing the mode that matches the diagnosis: shift for offset, rate correction for stretch, anchored stretches with hard breaks at damaged boundaries for segment damage. Keep the original file untouched, write a new aligned file, and record tool, version, mode, and parameters. Run any tool pinned to a verified version inside OS-level isolation (container, VM, or dedicated OS user; no home directory or credentials; network allowlist), and escape subtitle markup as plain text before any rendering.

4. Verify by watching, in the actual player: at the beginning, middle, and end, three consecutive cues must land on their speech with cue starts on word starts. Then check the hard places — scene boundaries, the final ten minutes, rapid dialogue, overlapping speakers, music under speech. Repair a localized failure locally for that stretch alone; do not re-run the whole alignment with new global parameters.

5. Re-check readability on the repaired file: any cue now too short to read comfortably is merged with its neighbor or re-split at a phrase boundary, never stretched into the next cue's speech. Re-test right-to-left discipline in the player — phrase-boundary breaks, embedded numbers, dates, percentages, and Latin words in correct visual order, punctuation at the visual end of the sentence. Do not change what the subtitles say; log any text errors you notice for separate handling.

6. Deliver a sidecar file [SRT / WebVTT] with a clear repaired suffix, keep the drifted original archived under its own name, and give me a short repair log: diagnosis, mode and parameters, three-point verification results, locally repaired stretches, reading-speed adjustments, and anything left unverified — named as unverified.

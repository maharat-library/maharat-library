---
name: ai-music-reels
description: Brief, generate, and finish AI music beds for reels and explainers without rights surprises — prompt structure, loop seams, Arabic-lyrics intelligibility checks, ducking under voice, disclosure, and a prompt/license archive. Original workflow; tools referenced with licenses.
---

# AI Music for Reels — A Bed You Can Defend

An original workflow built for this library. AI music solves the muted-copyright problem only if you can prove what you generated, with what tool, under what terms. Tools referenced (see docs/candidates.md #77–#79): ACE-Step-1.5 (MIT) for local generation, YuE (Apache-2.0) for symbolic-planning generation and covers, and audiocraft (MIT) as the research shelf. No code or text copied from them. A tool's code license is not automatically your output rights — model weights and hosted-service terms can differ, so check them per use.

## 1. Brief before prompt
Write the job in one line before touching a generator: "30-second travel bed, hopeful, no lyrics, must loop, voice sits on top." Then fix tempo to your cut rhythm (count your cuts per 10 seconds; a montage cutting every half-second wants a pulse it can land on), key/mode, instrumentation (two or three named instruments beat "epic cinematic orchestra"), and what must NOT appear — no vocals, no famous-artist imitation, no melody you half-remember from somewhere. Naming a living artist to clone their sound is a rights and honesty problem, not a prompt trick.

## 2. Structure the prompt like a cue sheet
Genre + era + tempo + instrumentation + structure ("8-bar intro, lift at bar 9, clean ending, no fade") + energy arc. Generate several short candidates rather than one long track you must rescue in editing; a 30-second reel needs one good 30 seconds, not a song. Keep every candidate until the edit locks — the second-best take is often the one that loops.

## 3. The loop seam is the craft
A bed that clicks or lurches at the loop point announces itself every cycle. Cut on a bar line, crossfade a few hundred milliseconds, and listen to three full loops on phone speakers — where your audience actually hears it. If the seam will not hide, compose around it: start the reel on the lift and end on the downbeat so the platform's own loop becomes the transition.

## 4. Arabic lyrics: intelligibility or instrumental
Generated Arabic singing frequently mangles dialect, stress, and even words. Test: play it once to someone who has not seen the lyrics and ask them to write what they heard. If they cannot, the track is instrumental-only for publishing — gibberish Arabic under your name reads as carelessness. The same veto applies to covers: a generated cover of a protected song is still that song; originals only.

## 5. Mix under voice, measured
Music is a bed, not a rival: duck it under narration (sidechain or manual keyframes), keep it several dB below the voice, and measure the final mix to your platform target (around −14 LUFS integrated for social video; see audio-cleanup-loudness). Check the first two seconds specifically — an opening blast before the hook costs the swipe decision. Mono-check on a phone: wide stereo tricks collapse there.

## 6. Rights ledger and disclosure
For every published track, archive: tool and version, date, full prompt, seed/settings if available, the license/terms snapshot you relied on, and where you published it. Disclose AI-generated music where the platform asks, and never register generated tracks as wholly human compositions with collecting societies. If a claim arrives, the ledger is your evidence; without it you are arguing from memory.

## Publish gate
One-line brief exists; no artist imitation, no cover, no unintelligible Arabic lyrics; loop seam inaudible on phone speakers over three cycles; voice clearly above the bed at measured loudness; prompt + terms archived; disclosure set where required. You review — the skill prepares the cue.

## Honest limits
Generated music can still resemble existing works by accident, and output-rights law is unsettled in many places — this workflow reduces risk, it does not grant legal clearance. It also cannot judge taste: a rights-clean bed that fights your footage is still the wrong bed.

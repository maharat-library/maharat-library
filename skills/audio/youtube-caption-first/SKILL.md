---
name: youtube-caption-first
description: Get a YouTube transcript caption-first — list tracks, prefer the manual track in the spoken language, validate timestamps and Arabic — and fall back to local Whisper alignment on any block, disabled captions, or missing track. Original workflow text; tool linked, not bundled.
---

# YouTube Caption-First, Whisper-Fallback

Original workflow built around youtube-transcript-api by Jonas Depoix (MIT, https://github.com/jdepoix/youtube-transcript-api), pinned as `youtube-transcript-api==1.2.6`. Captions that already exist are faster and cleaner than recognition; recognition is the fallback, not the first move. No upstream text or code is copied; see `ATTRIBUTION.md`.

## 1. List before fetching

Install pinned, binary wheels only, into a virtual environment. List the available tracks first and choose deliberately: prefer a manually created track in the spoken language, then a manual track in another language, and treat auto-generated tracks as unverified drafts that must be labelled as such. Auto-dubbed videos may expose generated tracks in dubbed languages — a generated track is never presented as a verified transcript.

```python
from youtube_transcript_api import YouTubeTranscriptApi
api = YouTubeTranscriptApi()
tracks = api.list(video_id)
fetched = api.fetch(video_id, languages=["ar", "en"])
```

## 2. Validate what came back

Check that snippet timestamps are strictly monotonic, that the last snippet ends near the video's duration, and — for Arabic — that snippets actually contain Arabic script in correct joined form. Emit SRT, WebVTT, or JSON as the job needs; when writing JSON yourself use `ensure_ascii=False` so Arabic stays readable. Remember the timing grain: caption segments span roughly 1–7 seconds. That is segment timing, not word timing; where word-level timing or subtitle burn-in matters, align locally instead of pretending captions are alignment.

## 3. Treat a block as a normal outcome

YouTube blocks many cloud and server IP addresses, sometimes after only a few requests. `IpBlocked` / `RequestBlocked`, `TranscriptsDisabled`, and `NoTranscriptFound` are expected outcomes with a planned next step, not errors to fight:

- Run caption fetching from an ordinary residential connection, at most one request every couple of seconds.
- On a block: stop. No retry loops, no proxy or IP rotation to evade it.
- Fall back to local transcription: download the audio you have rights to use and run Whisper (medium for reference quality, a light engine for a fast draft), with script-first alignment when an approved script exists.

The library talks to an undocumented part of YouTube's web client; it can break or start requiring proof-of-origin tokens without warning. Pin the version, expect occasional maintenance, and never build a pipeline whose only path is this fetch.

## 4. Rights

Caption text belongs to the video's creator and platform. Fetching for research, notes, and reference is the intended use here; republishing a transcript needs the same rights care as republishing any text.

## Trial record (2026-12-31)

An Arabic-captioned TED talk fetched cleanly: 19 manual tracks listed, the Arabic track returned 194 snippets (7,917 characters), timestamps strictly monotonic from 0.0s to 752.8s, every snippet containing correctly joined Arabic with punctuation and diacritics preserved, in under two seconds total. The next request from the same cloud address was refused with `IpBlocked` and the trial stopped there by rule — English, auto-caption, and no-caption cases therefore rest on upstream tests, not on this trial. Offline, the SRT/WebVTT/text/JSON formatters preserved Arabic verbatim on synthetic snippets. Verdict: conditional pass — caption-first from a residential connection, Whisper fallback always ready.

## Honest limits

Reliability from any given network is proven only by trying it there; a cloud address should be assumed blocked. Auto-caption quality, especially Arabic, is recognition quality and needs human correction of names and numbers like any transcript draft.

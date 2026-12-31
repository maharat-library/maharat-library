# Attribution

Original workflow text built around youtube-transcript-api by Jonas Depoix, MIT License, verified at source 2026-12-31: https://github.com/jdepoix/youtube-transcript-api — pinned `youtube-transcript-api==1.2.6`. Whisper (OpenAI, MIT) is named as the local fallback. No upstream code or text copied; tools linked, not bundled.

Trial record (2026-12-31, neutral public video only): Arabic manual captions fetched complete — 19 manual tracks listed, 194 snippets, 7,917 chars, strictly monotonic timestamps 0.0–752.8s, clean joined Arabic; the following request from the same cloud address returned `IpBlocked` and the trial stopped without retry or proxy. English/auto/no-caption live cases unverified; formatters verified offline. Verdict: conditional pass, caption-first with Whisper fallback.

---
name: chatterbox-arabic-tts
description: Local Arabic and Egyptian-dialect text-to-speech with Chatterbox Multilingual — neutral built-in voice by default, negation and number checks, Whisper intelligibility measurement, watermark and hardware costs stated, and voice cloning fenced behind explicit consent. Adapted workflow; tool linked, not bundled.
---

# Chatterbox Arabic TTS — Local Speech, Measured

Adapted workflow built around Chatterbox by Resemble AI (MIT code and weights, https://github.com/resemble-ai/chatterbox), trialled at commit `cc812d31` with the multilingual model, `language_id='ar'`. The job it owns: offline Arabic narration drafts on your own machine, measured for intelligibility instead of trusted by ear alone. No upstream text or code is copied; see `ATTRIBUTION.md`.

## 1. Neutral voice is the default; cloning is a consent gate

Generate with the built-in neutral voice unless voice cloning is explicitly requested **and** every condition below holds:

- The voice belongs to the person asking, or that person has given clear, specific, revocable consent to clone it for this use — recorded before generation, not assumed from a sample being available.
- The cloned output is labelled as synthetic wherever it is published or sent, and never presented as a real recording of the person.
- No cloning of third parties from found audio — interviews, reels, calls, or archives — however public the source is.
- Reference audio stays on the owner's device; it is never uploaded to a third-party service for cloning.
- If consent is ambiguous, withdrawn, or out of scope, stop and use the neutral voice.

A sample existing is not consent. A public figure is not consent. Silence is not consent.

## 2. Write for the ear, then measure

Dialect input can stay undiacritized; fully diacritized Fusha reads cleanest. Protect the words that flip meaning — negation and numbers — by checking them in the output, not the input. Measure intelligibility by transcribing the generated audio locally (for example Whisper) and diffing against the intended text: negation, numerals, and names must survive exactly. Word-error rate measures intelligibility to the recogniser, not dialect naturalness; a human ear still judges authenticity.

## 3. Costs and marks, stated up front

- Weights are about 3 GB and peak memory about 5 GB; CPU generation ran 32–34× slower than realtime in our trial. A GPU or a capable Mac is strongly preferred.
- Output carries Resemble's Perth watermark by design, and the detector confirmed it on every file. Treat every generation as permanently marked synthetic audio.
- Pin the version, run offline, and keep generation local; no text or reference voice leaves the machine.

## Trial record (2026-12-31)

Neutral built-in voice only, no cloning, offline CPU generation, three sentences measured with Whisper medium. Diacritized Fusha: exact match, 0/9 word errors. Egyptian negation and time — «ما تبعتهاش قبل الساعة اتناشر إلا ربع»: negation survived exactly, one word confused («اتناشر» heard as «اتنشر»), 1/7. Egyptian numbers — «عندي خمسة وعشرين كتاب وقريت منهم تلاتة بس السنة دي»: numbers exact, one word confused, 1/10. No hallucination, repetition, or extra words. Generation took about 111–121 seconds per ~3.5-second sentence.

## Honest limits

Small neutral test: Egyptian Arabic intelligibility is acceptable, dialect authenticity unproven — no human listening judgement is recorded here. Heavy and slow on CPU, watermark always on, and the cloning capability is exactly why the consent gate above is part of the skill, not an afterthought.

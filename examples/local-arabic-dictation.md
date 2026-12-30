# Example — Local Arabic Dictation / الإملاء العربي المحلي

A local trial on 2026-12-30: dictionary/time unit tests passed 5/5 — spoken «ستة إلا ربع» normalized to 5:45, «خمسة ونص جنيه» stayed a price, filenames preserved. The TinyASR engine transcribed a 48.12-second Egyptian-dialect reel over music in 3.4 seconds into 132 words with monotonic timings; most differences from the approved 146-word script were real edit deletions and dialect spelling, with few true recognition errors, and it correctly heard words a Whisper-medium pass had missed. Verdict: adopt for dictation and fast first-pass transcription; script-first alignment remains the certification path for final subtitles.

---

تجربة محلية في 2026-12-30: اختبارات القاموس والوقت نجحت 5/5 — «ستة إلا ربع» صارت 5:45 و«خمسة ونص جنيه» بقيت سعرًا وأسماء الملفات محفوظة. محرك TinyASR فرّغ ريلًا بالعامية المصرية مدته 48.12 ثانية فوق موسيقى في 3.4 ثانية إلى 132 كلمة بتوقيتات أحادية؛ أغلب الفروق عن السكريبت المعتمد 146 كلمة كانت حذف مونتاج حقيقيًا وإملاء لهجة، وأخطاء تعرف حقيقية قليلة، وسمع صوابًا كلمات أخطأها مرور Whisper-medium. الحكم: اعتماد للإملاء والتفريغ الأولي السريع؛ المحاذاة النص أولًا تبقى طريق اعتماد الترجمة النهائية.

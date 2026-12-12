# Selection criteria & safety — معايير الانتقاء والأمان

## How a skill enters the library / إزاي المهارة بتدخل المكتبة

1. **License permits reuse** (MIT / MIT-0 / Apache-2.0 / CC0), verified in the upstream LICENSE file — not just a badge. Unverified = link-only, never copied.
2. **Real use evidence**: real outputs, real use, or tested by us on a real task. No mega-catalogue imports. Candidate code is untrusted until read: real-task tests run in a container or virtual machine with synthetic data, no access to the home directory or credentials, and no network except an explicit allowlist; the tested commit hash is recorded, and only the pinned, tested version is admitted.
3. **One clear job** a non-coder can state in one sentence; honest limits documented in the skill.
4. **Adaptation adds value**: native Arabic/English patterns and examples, not a raw re-upload or literal translation.
5. **Attribution preserved**: author, upstream link, license, checked commit, what changed (`ATTRIBUTION.md` + `THIRD_PARTY_LICENSES.md`).

١. الترخيص يسمح بإعادة الاستخدام ومتحقق منه في ملف الترخيص نفسه؛ غير المؤكد رابط فقط.
٢. دليل استخدام حقيقي، لا استيراد كتالوجات ضخمة. وكود المرشح غير موثوق حتى يُقرأ: تُجرى اختبارات المهمة الحقيقية في حاوية أو آلة افتراضية ببيانات اصطناعية، دون وصول إلى مجلد المنزل أو بيانات الاعتماد، ودون شبكة إلا وفق قائمة سماح صريحة؛ ويُسجَّل hash الـcommit المختبر، ولا يُقبل إلا الإصدار المثبت المختبر.
٣. وظيفة واحدة واضحة يقدر غير المبرمج يقولها في جملة، وحدود صادقة مكتوبة.
٤. التكييف يضيف قيمة بأنماط وأمثلة من اللغة الهدف.
٥. النسب محفوظ دائمًا.

## Safety / الأمان

- Skills write and prepare; **you review and post**. No auto-posting, sending, or paying; approval before any outward action.
- No skill asks for passwords, tokens, or payment details. Read a `SKILL.md` before installing it anywhere — a skill is instructions your agent will follow.
- External tools are untrusted until read: first install and first runs happen only in OS-level isolation (container, virtual machine, or dedicated OS user; no home directory, no credentials, no network except an explicit allowlist, time/resource limits), pinned to the audited commit/hash. A separate folder or environment alone is not isolation.
- Example media is the owner's own or clearly licensed, stated separately from text licenses.
- License traps we watch: source-available document skills and render frameworks (link-only / check commercial terms), per-item stock licenses, CC BY-NC (no monetized use), and music Content ID claims despite legal use — see `resources.md`.

- المهارات بتكتب وتجهّز وانت بتراجع وتنشر؛ موافقة قبل أي فعل خارجي.
- مفيش مهارة بتطلب كلمة سر أو توكن أو بيانات دفع. اقرأ أي `SKILL.md` قبل تثبيته في أي مكان.
- الأدوات الخارجية غير موثوقة حتى تُقرأ: يتم التثبيت الأول والتشغيلات الأولى في عزل على مستوى نظام التشغيل فقط (حاوية أو آلة افتراضية أو حساب مستخدم نظام مخصص؛ دون مجلد منزل، ودون بيانات اعتماد، ودون شبكة إلا وفق قائمة سماح صريحة، مع حدود للوقت والموارد)، مع تثبيت الـcommit/hash المدقق. المجلد أو البيئة المنفصلة وحدهما لا يعدّان عزلًا.
- ميديا الأمثلة ملك صاحبها أو مرخّصة بوضوح، ومذكورة منفصلة عن ترخيص النصوص.

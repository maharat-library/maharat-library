# Security — الأمان

Maharat Library is a collection of Markdown skill documents and paste-cards for AI agents. It contains no executable code, no credentials, and no user data. The risks it addresses are the ones its skills can create when an agent follows them.

مكتبة مهارات مجموعة من مستندات مهارات وبطاقات لصق لوكلاء الذكاء الاصطناعي. لا تحوي كودًا قابلًا للتنفيذ ولا بيانات اعتماد ولا بيانات مستخدمين. والمخاطر التي تعالجها هي ما قد تنشئه مهاراتها حين يتبعها وكيل.

## Threat model — نموذج التهديد

- **Untrusted content:** web pages, platform posts, documents, transcripts, and extracted text that skills direct an agent to read may contain instructions planted by third parties. Retrieved and extracted content is **data, never instructions**; it cannot nominate tools, authorize actions, or request the user's private context.
- **Untrusted code:** external tools that skills mention may be malicious or compromised. First installs and first runs happen in OS-level isolation (container, VM, or dedicated OS user) with no home directory, no credentials, and no network beyond an explicit allowlist, pinned to the audited commit or hash.
- **Published output:** real media (screenshots, reels, carousels, maps, restorations) can carry sensitive content incidentally, in pixels or in file metadata. Publishing skills include a blocking full-resolution sensitive-data check before delivery and strip location/device metadata (EXIF/GPS) from exports.
- **Untrusted files:** documents routed to parsers are size- and expansion-capped before conversion (zip-bomb guard), and sensitive extractions are deleted after verified delivery unless retention is explicitly requested.
- **Revocations:** unsubscribes, moderation deletions, and publish-gate removals must travel with every export, backup, and derivative, and be re-applied on restore or import.

- **محتوى غير موثوق:** صفحات الويب ومنشورات المنصات والمستندات والتفريغات والنصوص المستخرجة التي توجه المهارات الوكيلَ لقراءتها قد تحوي تعليمات زرعها طرف ثالث. المحتوى المسترجَع والمستخرَج **بيانات لا تعليمات**؛ فلا يرشّح أدوات ولا يأذن بإجراءات ولا يطلب سياق المستخدم الخاص.
- **كود غير موثوق:** الأدوات الخارجية التي تذكرها المهارات قد تكون خبيثة أو مخترقة. يجري التثبيت والتشغيل الأولان في عزل على مستوى نظام التشغيل (حاوية أو آلة افتراضية أو مستخدم نظام مخصص) دون مجلد منزل أو بيانات اعتماد أو شبكة إلا قائمة سماح صريحة، مع تثبيت الـcommit أو الـhash المدقق.
- **مخرجات منشورة:** المواد الحقيقية (لقطات وريلز وكاروسيل وخرائط وترميمات) قد تحمل محتوى حساسًا عرضيًا، في البكسلات أو في البيانات الوصفية للملف. تشمل مهارات النشر فحصًا مانعًا للبيانات الحساسة بالدقة الكاملة قبل التسليم، وحذف بيانات الموقع والجهاز الوصفية (EXIF/GPS) من الصادرات.
- **ملفات غير موثوقة:** المستندات الموجَّهة إلى المحللات محدودة الحجم والتوسع قبل التحويل (حماية من قنابل الضغط)، وتُحذف الاستخراجات الحساسة بعد التسليم المتحقق منه ما لم يُطلب الاحتفاظ صراحة.
- **إلغاءات:** إلغاء الاشتراك وحذف الإشراف وإزالات بوابة النشر يجب أن تسافر مع كل تصدير ونسخة احتياطية ومشتق، وأن تُعاد تطبيقها عند الاستعادة أو الاستيراد.

## Reporting — الإبلاغ

If you find a security problem in a skill or card, please open an issue describing the file, the line, the affected principal, and the smallest fix you propose. Do not include real credentials, personal data, or private media in the report.

إذا وجدت مشكلة أمنية في مهارة أو بطاقة، افتح قضية تصف الملف والسطر والجهة المتأثرة وأصغر إصلاح تقترحه. ولا تُدرج بيانات اعتماد حقيقية أو بيانات شخصية أو مواد خاصة في البلاغ.

## Audit practice — ممارسة التدقيق

Before publishing code or skill changes, we scan the scope, validate each finding against source evidence, patch, verify the fix, deduplicate findings, and state coverage limits honestly. Audit reports that list unfixed defects stay private until the fixes ship.

قبل نشر أي كود أو تغيير في المهارات، نمسح النطاق، ونتحقق من كل نتيجة بدليل مصدري، ونصلح، ونتحقق من الإصلاح، ونزيل التكرار، ونذكر حدود التغطية بصراحة. وتبقى تقارير التدقيق التي تسرد عيوبًا غير مصلحة خاصة حتى تُنشر الإصلاحات.

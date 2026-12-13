# Example — CI Failure Repair / إصلاح إخفاق التكامل المستمر

A fictional Arabic documentation project opened a pull request adding 14 new pages, and 3 checks turned red. The inventory separated them honestly: 2 were GitHub Actions checks (a link checker and a build), and 1 was an external deployment preview, reported by URL and status only. The build log's failing snippet named a missing include file at a specific line; the link checker had failed only because the build never produced the pages it checks — one first failure wearing two costumes, so the inventory's 3 red checks reduced to 1 evidenced cause plus 1 external report: 1 + 1 = 2 work items, not 3.

The fix plan proposed restoring the include file and nothing else. The owner approved the plan as presented; the change was committed naming the build check and the missing file. On recheck, the build passed, the link checker then ran against real pages and passed, and the external preview remained red for a reason inside the provider — reported as external redness with its URL, not absorbed into a claim of full green. The repair closed with the Actions inventory green on the new head and the external status named plainly.

---

فتح مشروع توثيق عربي خيالي طلب سحب يضيف ١٤ صفحة جديدة، فاحمرّت ٣ فحوص. وفصلها الجرد بصدق: فحصان من GitHub Actions (مدقق روابط وبناء)، وواحد معاينة نشر خارجية بُلّغ عنها بالرابط والحالة فقط. وسمّى مقتطف سجل البناء الراسب ملف تضمين مفقودًا عند سطر محدد؛ ورسب مدقق الروابط فقط لأن البناء لم ينتج الصفحات التي يفحصها أبدًا — إخفاق أول واحد بزيين، فاختُزلت الفحوص الحمراء الثلاثة في الجرد إلى سبب مدلل واحد وتقرير خارجي واحد: ١ + ١ = بندا عمل، لا ٣.

واقترحت خطة الإصلاح استعادة ملف التضمين ولا شيء غيره. ووافق المالك على الخطة كما قُدمت؛ وكُومت التغيير مسميًا فحص البناء والملف المفقود. وعند إعادة الفحص نجح البناء، ثم عمل مدقق الروابط على صفحات حقيقية ونجح، وبقيت المعاينة الخارجية حمراء لسبب داخل المزود — بُلّغ عنها حمرة خارجية برابطها، لا ممتصة في ادعاء خضرة كاملة. وأُغلق الإصلاح بجرد Actions أخضر على الرأس الجديد والحالة الخارجية مسماة بصراحة.

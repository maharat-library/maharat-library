# Example — Document & Audio to Text / المستندات والصوت إلى نص

A 40-page Arabic report PDF became Markdown with headings and 6 tables intact; column order in two RTL tables arrived flipped and was flagged, and 3 doubtful numerals were marked for human check instead of guessed.

---

تقرير عربي PDF من ٤٠ صفحة بقى Markdown بعناوين و٦ جداول سليمة؛ ترتيب الأعمدة في جدولين RTL وصل مقلوب واتوسّم، و٣ أرقام مشكوك فيها اتعلّمت لفحص بشري بدل التخمين.
---

Trial update (2026-12-31): neutral Arabic+English office files converted with pinned MarkItDown 0.1.10 kept Arabic in correct logical order across DOCX/XLSX/PPTX/HTML/CSV, digits included; the same content as an Arabic PDF came back word-reversed, while `pdftotext -layout` read it correctly — hence the skill's mandatory Poppler route for Arabic PDFs, plus named checks for demoted DOCX header rows, XLSX `NaN` empty cells, and dropped formula cells.

تحديث تجربة (2026-12-31): ملفات أوفيس محايدة عربية+إنجليزية اتحولت بـ MarkItDown 0.1.10 المثبّتة فحفظت العربي بترتيب منطقي صحيح عبر DOCX/XLSX/PPTX/HTML/CSV، والأرقام معاه؛ والمحتوى نفسه كـ PDF عربي رجع معكوس الكلمات، بينما `pdftotext -layout` قرأه صوابًا — ومن هنا مسار Poppler الإلزامي في المهارة لـ PDF العربي، وفحوص مسماة لترويسات DOCX المنزّلة وخلايا XLSX الفارغة `NaN` وخلايا المعادلات الساقطة.

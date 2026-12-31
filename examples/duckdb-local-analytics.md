# Example — DuckDB Local Analytics / تحليلات DuckDB المحلية

A trial on 2026-12-31 over 100,000 synthetic Arabic sales rows: one SQL statement over the CSV produced 70 city×category groups, a join to a city dimension with rank and running totals in the same query, and a grand total of exactly 238,592,475.12 once amounts were cast to DECIMAL — the DOUBLE sum drifted in the last digits. Arabic sorting matched Python and SQLite codepoint order, أحمد and احمد stayed honestly separate groups, and Arabic-Indic digits cast to NULL until normalized with the translate recipe the skill records. First answer end-to-end: roughly 0.2–0.6 seconds, no import step.

---

تجربة في 2026-12-31 على 100,000 صف مبيعات عربي اصطناعي: جملة SQL واحدة على CSV أنتجت 70 مجموعة مدينة×فئة، وربطًا بجدول أبعاد مدن بترتيب ومجاميع جارية في الاستعلام نفسه، ومجموعًا كليًا دقيقًا 238,592,475.12 بعد تحويل المبالغ إلى DECIMAL — مجموع DOUBLE انحرف في آخر أرقامه. الفرز العربي طابق ترتيب نقاط ترميز Python وSQLite، وأحمد واحمد فضلوا مجموعتين منفصلتين بصدق، والأرقام العربية المشرقية اتحولت NULL لحد ما اتطبّعت بوصفة translate اللي المهارة مسجلاها. أول إجابة من الطرف للطرف: تقريبًا 0.2–0.6 ثانية، من غير خطوة استيراد.

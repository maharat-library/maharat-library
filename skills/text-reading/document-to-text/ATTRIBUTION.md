# Attribution

Original workflow text built around Microsoft MarkItDown (MIT License, Copyright Microsoft Corporation, verified at source 2026-12-31: https://github.com/microsoft/markitdown — pinned `markitdown[docx,pptx,xlsx,pdf]==0.1.10`) and OpenAI Whisper (MIT: https://github.com/openai/whisper). Poppler's `pdftotext` is named as the Arabic-PDF route. No upstream code or text copied; tools linked, not bundled.

Trial record (2026-12-31, neutral generated files only): DOCX/XLSX/PPTX/HTML/CSV Arabic exact in logical order with tables and Arabic-Indic digits preserved; DOCX header-row demotion, XLSX empty-cell `NaN` and uncached-formula loss, and PPTX bullet flattening recorded; born-digital Arabic PDF reversed by MarkItDown's PDF route while `pdftotext -layout` read the same file correctly. Verdict: conditional pass with mandatory Poppler routing for Arabic PDFs.

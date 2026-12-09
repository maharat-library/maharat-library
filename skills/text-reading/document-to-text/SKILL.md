---
name: document-to-text
description: Turn PDFs, office files, images and audio into clean, verifiable text with open tools (MarkItDown, Whisper) and Arabic quality checks. Original workflow text.
---

# Document & Audio to Text

Original workflow skill built around two MIT-licensed open tools: Microsoft MarkItDown (documents → Markdown) and OpenAI Whisper (audio → transcript). Links below; no upstream text copied.

## 1. Pick the route by file type

Born-digital PDF/DOCX/PPTX/XLSX → MarkItDown to Markdown, keeping headings and tables. Scanned pages/images → OCR route (see ocr-text-workflow). Audio/video speech → Whisper transcription with language set explicitly (Arabic), then human correction of names and numbers.

## 2. Arabic quality checks

Verify letter shaping and RTL order in the output, not just character presence: extracted Arabic can arrive reversed or with broken ligatures. Check tables column order (RTL tables flip), footnote placement, and numeral system consistency. Mark doubtful spans instead of silently guessing.

## 3. Clean without inventing

Remove headers/footers/page numbers, fix hyphenation breaks, normalize whitespace — but never 'improve' wording, fill gaps, or translate silently. Keep the source file and page/timestamp references so every paragraph is traceable.

## 4. Deliver usable text

Markdown for reuse, plain text for paste, SRT/VTT when timing matters. State the tool, settings and known error spots at delivery; for legal/medical/financial documents, extraction is a draft until a human verifies it.

## Honest limits

Extraction quality varies wildly with scan quality and dialect; tables and handwriting remain weak spots. Tools: https://github.com/microsoft/markitdown · https://github.com/openai/whisper (both MIT).

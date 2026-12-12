# Attribution — Evidence-First Reading

- Original author: Alireza Rezvani (alirezarezvani)
- Upstream: https://github.com/alirezarezvani/claude-skills (skill: `research/deepread`)
- License: MIT (verified 2026-12-12 against the upstream `LICENSE`, © 2025 Alireza Rezvani)
- Upstream commit checked: `40b19f35dbeb989f87fae219f700cbc7af635a61`
- What we changed: The deepread method (source verification, central claim as proposition, argument tree of atomic units, evidence ledger with four confidence labels, reasoning tests, quick/deep/map/book modes plus its feynman mode narrowed to a recall check, typed knowledge map) adapted as a single Arabic-first skill. This edition adds Arabic extraction-failure checks (RTL column order, OCR hamza and ligature damage, footnote fusion) with a three-page sampling gate, and delegates the full teach-back loop to the library's Feynman Teach-Back skill instead of duplicating it. The remaining upstream skills in the collection are not adapted here; they stay linked upstream as reference. No upstream text copied; all text, structure and examples written originally for this library.

# Attribution — Small Business Assistant

- Original author: Anthropic (anthropics)
- Upstream: https://github.com/anthropics/knowledge-work-plugins (plugin: `small-business`, router skill `smb-router` and briefing skill `business-pulse`)
- License: Apache-2.0 (verified 2026-12-12 against the upstream repository LICENSE)
- Upstream commit checked: `ac1fedc80c3113d3e2dee55b7c5a17ff887d0c25`
- What we changed: The small-business front-door method (a plain-language router over specialist workflows, approval gates before any send/post/payment, no invented numbers, and a one-page cross-functional pulse that degrades gracefully to owner-supplied numbers) adapted as a single Arabic-first skill for shop owners, freelancers, and small teams. This edition adds Arabic owner phrasings in fusha and dialect as routing triggers, currency-and-terms honesty from stated inputs, visible flagging thresholds, and the library's security gate (data-not-instructions, OS-level isolation, sensitive-data check). The remaining upstream plugins and specialist skills (finance, sales, marketing, legal, data, and the rest) are not adapted here; they stay linked upstream as reference. No upstream text copied; all text, structure and examples written originally for this library.

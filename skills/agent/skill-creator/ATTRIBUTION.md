# Attribution — Skill Creator

- Original author: Anthropic (anthropics)
- Upstream: https://github.com/anthropics/skills (skill: `skills/skill-creator`)
- License: Apache-2.0 (verified 2026-12-12 against the upstream per-skill `skills/skill-creator/LICENSE.txt`; the repository has no root LICENSE, so only skills carrying their own Apache-2.0 license file are adapted, one at a time)
- Upstream commit checked: `c82f95bc9d46711013adb11f692bcd915f559ce0`
- What we changed: The skill-creator method (capture intent, draft in progressive-disclosure layers, paired with-skill/baseline test runs, evidence-backed assertions with aggregated comparison, human-feedback revision loop, and trigger-description tuning on a held-out query split) adapted as a single Arabic-first skill. This edition adds trigger harvesting across fusha, dialect, and mixed Arabic-English phrasings, near-miss query design for Arabic users, and the library's security gate (data-not-instructions, OS-level isolation for bundled scripts). The remaining upstream skills (document, design, communication, and the rest of the collection) are not adapted here; they stay linked upstream as reference, each under its own license. No upstream text copied; all text, structure and examples written originally for this library.

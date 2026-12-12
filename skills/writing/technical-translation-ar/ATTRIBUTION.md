# Attribution — Technical Translation (Arabic ↔ English)

- Original author: Computer Psycho Union (CompPsyUnion)
- Upstream: https://github.com/CompPsyUnion/translate-skill
- License: MIT (verified 2026-12-12 against the upstream repository/LICENSE; Copyright (c) 2026 Computer Psycho Union)
- Upstream commit checked: `88128882f47e89125303de497165cda7d99e2423`
- What we changed: The two-layer method (protected structure versus translatable prose, binding bidirectional glossaries, weighted paragraph scoring with strict thresholds, repair-only-what-failed loops, non-destructive output beside the source) adapted from the Chinese ↔ English pair to Arabic ↔ English. Upstream's four Chinese domain glossaries and Chinese punctuation/spacing conventions are not included; direction rules were rebuilt for Arabic (right-to-left layout care, Arabic punctuation, numeral policy, first-occurrence annotation). No upstream text or glossary copied; all text, structure and examples written originally for this library.

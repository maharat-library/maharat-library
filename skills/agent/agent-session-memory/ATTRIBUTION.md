# Attribution — Agent Session Memory

- Original author: Alex Newman (thedotmack)
- Upstream: https://github.com/thedotmack/claude-mem
- License: Apache-2.0 (verified 2026-12-13 against the upstream license record)
- Repository stars at verification: 122,703
- Upstream commit checked: not captured — GitHub connector returned HTTP 429 during this conversion pass; license and stars below are the recorded live verification of 2026-12-13 from the candidate record, re-verification at source required before any code reuse
- What we changed: Adapted only the portable memory loop — dated observations instead of transcripts, scheduled compression preserving reasons, selective visible retrieval, session handoff summaries — rebuilt Arabic-first and platform-neutral. Upstream hooks, storage engine, and platform integrations are linked as reference, not reproduced. Original to this edition: the explicit privacy gate (credentials and third-party identifiers never recorded, true deletion), staleness re-verification before consequential use, and retrieval subordinate to current instructions. `f57698919f0c3428e702493feb8d8e3826b29aec` (verified live 2026-12-13, final sweep)

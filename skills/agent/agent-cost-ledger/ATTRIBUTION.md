# Attribution — Agent Cost Ledger

- Original author: ryoppippi
- Upstream: https://github.com/ccusage/ccusage
- License: MIT (verified 2026-12-13 against the upstream license record)
- Repository stars at verification: 19,856
- Upstream commit checked: not captured — GitHub connector returned HTTP 429 during this conversion pass; license and stars below are the recorded live verification of 2026-12-13 from the candidate record, re-verification at source required before any code reuse
- What we changed: Adapted only the portable ledger method — log-sourced entries with price-table versions, day/session/model views in the owner's currency, a cost line per delivery, pre-crossing thresholds, monthly invoice reconciliation — rebuilt Arabic-first and tool-neutral. The upstream log parser and platform specifics are linked as reference, not reproduced. Original to this edition: computed-versus-billed column separation, free-route zero-cost recording, and the shareable-ledger content ban. Unverified claims not repeated: upstream parsing coverage and price accuracy for any platform were not run or measured for this edition.

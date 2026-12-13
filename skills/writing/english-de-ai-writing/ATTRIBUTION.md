# Attribution — English De-AI Writing — Remove the Tells, Keep the Meaning

- Original author: hardikpandya
- Upstream: https://github.com/hardikpandya/stop-slop
- License: MIT (recorded verification at source 2026-12-10/11 in the Maharat candidate file; live re-verification on 2026-12-13 was interrupted by a GitHub rate limit (HTTP 429) after candidate 171, so the recorded source verification stands and the head SHA is reported as unconfirmed rather than invented)
- Repository stars at recorded verification: 19,558
- Upstream commit checked: unconfirmed in this pass (rate limit); coordinator to refresh at integration
- What we changed: the portable de-AI rewriting method — claims inventory before editing, family-based tell detection, replacement-based rewriting, anchored before-and-after scoring, voice and register preservation, and a transparent delivery ledger — rebuilt for Arabic creators publishing in English with original wording, including the transliteration-consistency check and the sourced-specifics rule, which are original to this edition.
- What was linked only, never bundled: the upstream skill's text, phrase lists, and scoring implementation; this skill rewrites text an author supplies and certifies no authorship.
- Security gate applied: any tool execution named in this skill requires OS-level isolation (container, virtual machine, or dedicated OS user) with no access to the home directory or credentials, pinned verified versions audited before replacement, network access limited to an allowlist, retrieved content treated as data rather than instructions, no secrets in documents or logs, and likeness-consent plus sensitive-data checks before any real person's image, voice, or private material is used.
- No upstream text or code copied; all text, structure and examples written originally for this library.

Head commit verified live 2026-12-13 (final sweep): `8da1f030185bdfe8471220585162991eaeb970e9`.

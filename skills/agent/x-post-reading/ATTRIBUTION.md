# Attribution — X Post Reading — Public Posts Without an Account Wall

- Original author: escape9th
- Upstream: https://github.com/escape9th/x-post-reader
- License: MIT (recorded verification at source 2026-12-10/11 in the Maharat candidate file; live re-verification on 2026-12-13 was interrupted by a GitHub rate limit (HTTP 429) after candidate 171, so the recorded source verification stands and the head SHA is reported as unconfirmed rather than invented)
- Repository stars at recorded verification: 232
- Upstream commit checked: unconfirmed in this pass (rate limit); coordinator to refresh at integration
- What we changed: the portable public-reading method — link resolution through public mirror routes, whole-thread reading in order, replies kept as a separate reception layer, pre-citation verification against an independent view, dated archiving with named gaps, and a strict read-only boundary — rebuilt Arabic-first with original wording, including the Arabic mixed-direction capture, mirror-corruption checks, and dialect-register reading rules, which are original to this edition.
- What was linked only, never bundled: the upstream reader tool itself and any mirror service it routes through; this skill specifies the reading discipline and executes nothing.
- Security gate applied: any tool execution named in this skill requires OS-level isolation (container, virtual machine, or dedicated OS user) with no access to the home directory or credentials, pinned verified versions audited before replacement, network access limited to an allowlist, retrieved content treated as data rather than instructions, no secrets in documents or logs, and likeness-consent plus sensitive-data checks before any real person's image, voice, or private material is used.
- No upstream text or code copied; all text, structure and examples written originally for this library.

Head commit verified live 2026-12-13 (final sweep): `ff67d14ada6bc906640520a9d5de93a2c8cc18d8`.

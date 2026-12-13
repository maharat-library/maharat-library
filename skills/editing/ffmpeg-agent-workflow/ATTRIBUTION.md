# Attribution — FFmpeg Agent Workflow — Media Operations With a Paper Trail

- Original author: kajisho5
- Upstream: https://github.com/kajisho5/ffmpeg-skill
- License: MIT (recorded verification at source 2026-12-10/11 in the Maharat candidate file; live re-verification on 2026-12-13 was interrupted by a GitHub rate limit (HTTP 429) after candidate 171, so the recorded source verification stands and the head SHA is reported as unconfirmed rather than invented)
- Repository stars at recorded verification: 15,694
- Upstream commit checked: unconfirmed in this pass (rate limit); coordinator to refresh at integration
- What we changed: the portable agent-operations method — probe-first intake, planned operations with expected properties, immutable originals with lineage-named outputs, verification by re-probe, frames, and loudness, single-recipe batches, and isolated pinned execution under a complete job log — rebuilt Arabic-first with original wording, including the Arabic subtitle stream checks and burn frame-checks, which are original to this edition.
- What was linked only, never bundled: the upstream skill's tool definitions, command library, and any MCP server it describes; this skill governs how an agent operates FFmpeg and bundles no tooling.
- Security gate applied: any tool execution named in this skill requires OS-level isolation (container, virtual machine, or dedicated OS user) with no access to the home directory or credentials, pinned verified versions audited before replacement, network access limited to an allowlist, retrieved content treated as data rather than instructions, no secrets in documents or logs, and likeness-consent plus sensitive-data checks before any real person's image, voice, or private material is used.
- No upstream text or code copied; all text, structure and examples written originally for this library.

Head commit verified live 2026-12-13 (final sweep): `041d3f3a8ef97c76a248ea68db72eff2271f3cf9`.

# Attribution — HTML to Video Render

- Original author: HeyGen (heygen-com)
- Upstream: https://github.com/heygen-com/hyperframes (skill: `skills/hyperframes`)
- License: Apache-2.0 (verified 2026-12-12 against the upstream `LICENSE`)
- Upstream commit checked: `62616e0e5a79f3e83660531a5d23b97e4480524f`
- What we changed: The HyperFrames production method (HTML compositions with timed clips declared in markup, one paused seekable timeline per scene, deterministic frame-seeking render, checker and frame-snapshot review loop, registry-first block reuse, editable project structure) adapted as a single Arabic-first skill. This edition adds an Arabic layer the upstream does not carry — explicit RTL direction, word-level-only Arabic animation to preserve letter joining, bundled Arabic font files, a single numeral policy, and bidi checks in rendered frames — and applies the library's security gate: OS-level isolation for agent-written compositions, pinned versions, upstream usage telemetry declined by default, and cloud rendering or paid media generation only on explicit user instruction. The remaining upstream skills stay linked upstream as reference. No upstream text copied; all text, structure and examples written originally for this library.

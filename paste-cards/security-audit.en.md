# Paste card: Security Audit

Copy the text below and paste it to your AI agent.

---

1. Security-audit my repository at [path]. Before starting, tell me the mode you chose (guidance, threat model, full audit, diff review, six-phase), how many agents, expected time and expected cost. Wait for my go-ahead.

2. Full audit: review the code unit by unit, read-only. Every finding needs the attack path, impact, a proposed fix, and file-and-line evidence. Then re-check every finding independently — confirm, downgrade or reject — and separate exploitable defects from hardening suggestions.

3. Treat findings as leads, not proof: validate each one against the source before fixing, deduplicate by root cause, and list questions only outside code can answer instead of guessing.

4. Write the baseline (reviewed files + findings) so later changes get diff review against it: report new defects a change introduces, do not re-report baseline defects, and never block a merge on an old finding alone.

5. Run everything in OS-level isolation (container/VM/dedicated user, no home, no credentials, network allowlist only), pinned to the audited version. Keep the report private until fixes ship, state coverage limits honestly, and confirm my code goes only to the model provider.

---
name: owned-audience-newsletter
description: Build an audience you own instead of renting reach — newsletter promise, consent-first list building, welcome sequence, sustainable cadence, deliverability basics, and honest metrics. Use when moving followers from platforms to email. Original workflow; tools referenced with licenses.
---

# Owned Audience & Newsletter — Reach You Can Keep

An original workflow built for this library. Platform followers are rented: an algorithm change or account loss can erase them. An email list built with consent is the asset you can export and keep. Tools referenced (see docs/candidates.md #90–#91, #101): Ghost (MIT) for publishing + memberships, listmonk (AGPL-3.0, link/recommend only) for self-hosted lists, Cerberus (MIT) for responsive email templates. No code or text copied from them.

## 1. One clear promise
Finish this sentence before choosing any tool: "Every [cadence], [who] gets [specific useful thing] they cannot get from my posts." Vague promises ("updates and news") do not earn inboxes. The newsletter must add something: the archive, the sources, the longer version, early access.

## 2. Consent is the list
- Double opt-in where your provider supports it; a clear signup form stating what arrives and how often.
- Never import scraped, bought, or "borrowed" addresses, and never add people from comments, orders, or business cards without explicit permission. One spam complaint wave can burn your domain's sending reputation for months.
- One-click unsubscribe in every issue, honored immediately. A physical/postal address and honest sender name where the law of your readers' countries requires it — check, do not assume.
- Every list export must carry the current suppression list (unsubscribes, bounces, complaints, and deletions), and any import must apply that suppression list before any send. Store exports encrypted with owner-only access, and delete superseded exports within 30 days; where the platform allows, store suppression identifiers hashed rather than in plain form — an old export must never revive a removed address.

## 3. Welcome sequence (3 messages)
1. Deliver the promise immediately (the guide/archive/link you offered) and set expectations.
2. Your best 3 pieces, so a new reader can binge the archive.
3. One question they can reply to — replies are the strongest deliverability and relationship signal you can earn.

## 4. Cadence you can survive
Pick the slowest cadence you can keep for a year (weekly beats daily-then-dead). Batch: one sitting drafts two issues. Every issue: one idea, front-loaded, readable in 3–5 minutes on a phone, links descriptive (never "click here"), images with alt text, plain-text version checked.

## 5. Deliverability basics (check, don't assume)
Send from your own domain with SPF, DKIM, and DMARC records verified in your provider's dashboard before the first real send. Warm up gradually on a new domain. Avoid link shorteners and image-only emails. Test in Gmail and Outlook; Arabic RTL layout must be tested, not assumed — many templates break right-to-left.

## 6. Move platform followers honestly
Announce the newsletter where your audience already is, with the specific promise and one link. Offer the archive/bonus as the reason to join. Never gate content you already promised free, and never fake scarcity ("closing soon") for a list that stays open.

## 7. Metrics that mean something
Track subscribers (net, after unsubscribes), replies, clicks, and unsubscribes per issue. Open rates are inflated by mail privacy features — treat them as a rough trend, not truth. A small list that replies beats a large list that ignores you; prune long-inactive addresses instead of paying to mail ghosts.

## Publish gate
Consent source recorded for every address; unsubscribe works; SPF/DKIM/DMARC verified; RTL + plain-text tested; promise on the form matches what the issue delivers; latest export carries the current suppression list, is stored encrypted and owner-only, and superseded exports are deleted on schedule. You send — the skill prepares.

## Honest limits
Email is owned, not magic: deliverability is earned slowly and lost fast, providers can still suspend accounts (export your list regularly, with its current suppression list, to encrypted owner-only storage), and no cadence trick substitutes for issues worth opening.

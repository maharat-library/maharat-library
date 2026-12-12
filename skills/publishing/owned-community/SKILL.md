---
name: owned-community
description: Run a community you actually own — forum vs platform group, moderation rules written before launch, Arabic RTL checks, and hosting-cost honesty. Original workflow; tools referenced with licenses.
---

# Owned Community — A Room With Your Name on the Door

An original workflow built for this library. A platform group is a rented room: the landlord sets reach, rules, and eviction. Your own forum is slower to fill and yours to keep (see owned-audience-newsletter for the list that feeds it). Tools referenced (see docs/candidates.md #95–#96): Flarum (MIT) as the lightweight forum, and Discourse (GPL-2.0, link/recommend only) as the heavyweight when discussion volume justifies it. No code or text copied from them.

## 1. Earn the room before you build it
Do not launch a forum to an empty audience. First prove recurring conversation exists: the same questions under your posts, readers answering each other, a topic that outlives one post. Seed with 10–20 named founding members invited personally, not a public link blasted everywhere. An empty forum teaches visitors to leave; a small busy one teaches them to stay.

## 2. Lightweight vs heavyweight, honestly
Flarum-style lightweight: cheap hosting, simple threads, fewer moving parts — right for a creator community of hundreds. Discourse-style heavyweight: trust levels, badges, powerful moderation and search — right when volume and conflict both scale, and it costs real hosting and admin time. Choose by your worst month, not your launch-day ambition; migrating later is possible, overpaying monthly is certain.

## 3. Rules written before the first fight
Publish five short rules before opening: what belongs here, no spam/self-promo terms, how disagreements stay on ideas, what gets removed without debate, and how to appeal. Moderation decisions cite the rule number, not your mood. Arabic check: rules in the dialect your members actually speak, with the formal version beside it if the community mixes regions — ambiguity is where flame wars breed.

## 4. Arabic RTL is a launch gate, not a theme
Before inviting anyone, test on a phone: thread titles, mixed Arabic/English sentences, numbers and dates inside Arabic text, search for an Arabic word with and without diacritics, and email notifications rendering. Check the Arabic language pack's completeness for your chosen tool and version — a half-translated admin panel is fine, half-translated member-facing buttons are not.

## 5. Rituals beat features
A community lives on rhythm: a weekly question thread, a monthly show-your-work, a pinned index of the best answers so knowledge compounds instead of scrolling away. You post less than members within a month, or it is a comment section with extra steps. Summarize the week's best threads in your newsletter — the list feeds the room, the room feeds the list.

## 6. Costs and exits, in writing
Write the real monthly cost: hosting, domain, backups, your moderation hours. Backups you have never restored are a hope, not a backup — restore once to a test before launch, then delete the restore-test copies. Confirm export: members, posts, and emails must be exportable in open formats, or you have rebuilt the rented room with your own money. Every backup and export must carry the current deletion/ban tombstone list, and any restore or import must reapply that list before reopening, so moderated deletions and bans are never revived. Purge pre-deletion copies within 30 days; where the platform allows, store tombstone identifiers hashed rather than in plain form, keep backup/export files encrypted with owner-only access, and set a retention limit for them.

## Publish gate
Recurring conversation proven; founding members named; tool chosen by worst-month load; five rules published in members' dialect; RTL phone test passed; weekly ritual scheduled; costs, tested backup, and export confirmed; admin MFA enabled, forum and plugins updated, and export/backup access verified owner-only before inviting members, and monthly thereafter: updates applied, admin and moderator MFA still on, owner-only access re-verified. You moderate — the skill prepares the room.

## Honest limits
A forum will not create demand that your content has not created; it only keeps demand from evaporating. Expect slow months and moderation fatigue — budget both, or stay on the platform group and spend the energy on the newsletter you own.

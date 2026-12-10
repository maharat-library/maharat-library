---
name: creator-analytics
description: Measure what your own site and newsletter actually do — privacy-first analytics, one decision per metric, UTM discipline, baselines, and a vanity-metric veto. Original workflow; tools referenced with licenses.
---

# Creator Analytics — Numbers That Change a Decision

An original workflow built for this library. Platform dashboards measure what platforms want you to chase; your own site and list are where a follower becomes an audience you keep (see owned-audience-newsletter). Tools referenced (see docs/candidates.md #106–#108): Umami (MIT) for cookie-free self-hosted or cloud analytics, Plausible (AGPL-3.0, link/recommend only), and Matomo (GPL-3.0, link/recommend only) when you truly need full Google-Analytics parity. No code or text copied from them.

## 1. One decision per metric, written first
Before installing anything, write the decisions you will actually make: keep or cut a content series, which platform sends subscribers, whether a landing page converts. Each decision gets exactly one primary metric — newsletter signups per 1,000 visits, not "engagement". A metric with no decision attached is decoration; delete it from the dashboard you look at.

## 2. Privacy is a feature, not a banner
Cookie-free, aggregate analytics (Umami/Plausible style) usually means no consent banner tax on a small site and no personal data to leak — but "usually" is not legal advice: check your jurisdiction and what your host logs. Never collect what you cannot explain to a reader in one sentence. If a tool needs fingerprinting to work, it is measuring your readers, not your content.

## 3. UTM discipline or the data lies
Every link you post gets the same naming scheme: source = platform, medium = post type, campaign = series or episode slug, all lowercase, no Arabic in parameters (encoding breaks in some apps — keep Arabic in the page, ASCII in the URL). One shared sheet of campaigns; inventing a new spelling per post splits one campaign into five ghosts.

## 4. Baseline before you change anything
Record four quiet weeks — or your first four posts — before judging a redesign, a new series, or a posting-time change. Compare like with like: same weekday, same series, median not best post. A single viral outlier is weather, not climate; report it separately instead of letting it raise every average.

## 5. The vanity veto
Followers, impressions, and raw pageviews may be reported, but they may not decide. The deciding column is conversion to something you own: email signup, saved post that returns, a reply with substance. If a format doubles views and halves signups per thousand, the format is entertainment for the platform, not growth for you — say so in the review, in writing.

## 6. Monthly review, one page
Once a month, one page: the three decisions from section 1, each with its metric, its baseline, and what you will do differently. Archive the raw export with the date; dashboards change definitions, your export does not. Arabic check: confirm referrer and page titles render correctly in RTL in your tool before trusting its reports — mojibake in titles usually means broken encoding upstream, not broken readers.

## Publish gate
Decisions and primary metrics written; privacy posture explainable in one sentence; UTM scheme fixed and shared; baseline recorded; vanity metrics demoted from deciding; monthly one-page review scheduled. You review — the skill prepares the numbers.

## Honest limits
Small audiences mean small samples: a change from 3 to 6 signups is noise wearing a percentage costume. Analytics also cannot tell you why — pair the numbers with replies and reader questions before killing a series you believe in.

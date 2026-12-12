---
name: arabic-study-fsrs
description: Turn lessons, videos, and books into Arabic spaced-repetition decks that survive contact with real life — atomic cards, RTL fields, FSRS retention targets, and honest review-load planning. Use when studying anything you must still remember in three months. Original workflow; tools referenced with licenses.
---

# Arabic Study & FSRS — Remember It in Three Months

An original workflow built for this library. Watching a lesson feels like learning; recalling it unaided three months later is learning. Spaced repetition schedules reviews just before you would forget, so a small daily load replaces re-watching everything. Tools referenced (see docs/candidates.md #88–#89): Anki (AGPL-3.0 or later, link/recommend only) as the flashcard program, and fsrs4anki (MIT) for the modern FSRS scheduling algorithm. No code or text copied from them.

## 1. One fact per card, in your own words
A card that asks three things teaches none of them: you will remember the easy part and grade yourself generously. Split until each card has one answer you can say in one breath. Write the question the way future-you will actually need it — "Why did the 1956 nationalization trigger an invasion?" beats "Suez Crisis causes?" Copying sentences from the source makes recognition cards, not recall cards; paraphrase or do not add it.

## 2. Arabic fields that render correctly
Set the deck's fields to right-to-left with an Arabic font you have actually tested on your phone, and keep numbers, dates, and Latin terms in a separate field when mixing directions scrambles them. Test one card with a date, a percentage, and an English term before importing two hundred. Diacritics (tashkeel) only where ambiguity matters — full vocalization on every card slows reading and hides whether you can read real text. When building Anki fields, escape quoted or copied text as plain text (HTML-escape characters such as `<`, `>`, and `&`) so source markup can never render or execute in a card.

## 3. Cloze for language, questions for ideas
For vocabulary and quotations, cloze deletions (one blanked word in a real sentence) beat word-pair cards: context is the memory hook. For history, economics, and arguments, use why/how questions whose answer is a mechanism, not a date. Dates get their own cards only when the sequence itself matters, and then ask "what happened just before/after X" instead of bare years.

## 4. FSRS settings without superstition
Enable FSRS and set desired retention honestly: around 90% is a sane default; pushing to 97% multiplies daily reviews for a small gain, dropping to 80% halves the load at the cost of more lapses. Optimize parameters only after a few hundred reviews — before that the defaults know more than your data. Never reset a deck because it "feels messy"; suspended and edited cards keep their history, deleted ones restart your forgetting curve.

## 5. Review load is a budget, not a mood
New cards are a loan: every 20 new cards a day becomes roughly 100–200 daily reviews within weeks. Cap new cards so total reviews fit the time you truly have on your worst day, not your best. Missed days are normal — do the overdue reviews first, add zero new cards until the backlog clears, and never cram a month of reviews into one night and call it studying.

## 6. Source every card
Each card carries its source (book and page, video and timestamp) in a source field. When a card turns out wrong, you fix the deck and the note it came from. Cards without sources are rumors you scheduled. For contested claims, the card asks what each side argues — spaced repetition must not launder one narrative into "fact" by repetition.

## Publish gate
One fact per card; RTL + mixed-direction test passed on your phone; quoted text escaped as plain text in every field; retention target chosen deliberately; daily new-card cap fits your worst day; every card sourced. You review — the skill prepares the deck.

## Honest limits
Spaced repetition preserves memory, it does not create understanding: cards made from material you never understood stay memorized noise. It also cannot judge truth — a wrong card reviewed faithfully is wrong forever, which is why sources and contested-claim cards matter.

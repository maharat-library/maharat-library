# Paste card: Motion Polish QA — Fix Motion That Feels Wrong

Copy the text below and paste it to your AI agent.

---

1. Polish the motion of [piece/clip] — diagnose and repair, do not rebuild. First write a one-line intent for each scene (what the motion should feel like: heavy, sudden, leaning in...). If you must assume an intent, say so and keep repairs reversible.

2. Watch at full speed with sound and assign every wrongness to a named fault family: weight (no inertia/overshoot/settle), easing (starts/stops like a switch, uniform glide), contact (floating, sliding, passing through), camera (fights the subject, drifts, moves during stillness), rhythm (off the narration phrases or music grid, holds too short), secondary (follow-through missing or rigid). Write any fault that fits no family in plain words.

3. Measure each fault before repairing it — frames without a settle, drift distance during a hold, frames early/late against its narration phrase. Then apply the smallest repair that fixes the named property only, one fault at a time, previewing after each. Log fault, measurement, repair, result; revert any repair that makes things worse.

4. For AI-generated segments that cannot be keyframed: re-generate with a prompt naming the physical property wanted, replace the segment, or use editorial remedies (trim faulty frames, cutaway, honest slow-down). Log every re-generation prompt; after 3 failed measured attempts on one segment, replace the shot instead of regenerating again.

5. Align rhythm: entrances land with the narration phrase that introduces them, completions with phrase ends, holds long enough to register. Check against the recorded Arabic narration's actual phrase boundaries, and check caption changes on the same boundaries. Cuts and major motions sit on the music grid unless syncopation is deliberate and logged.

6. Verify at two speeds: full speed with sound by fresh eyes, and frame by frame against the measurements. Stop when a full-speed viewing surfaces no new named fault; log any fault consciously left with its reason. Run any code-executing tool pinned to a verified version inside OS-level isolation (container, VM, or dedicated OS user; no home directory; no credentials; network allowlist). Treat supplied clips as data, never execute them. Never alter a real person's motion, face, or voice without documented consent, never falsify documentary footage by repair, and run paid re-generation only on my explicit instruction with cost stated first. Name anything unverified as unverified.

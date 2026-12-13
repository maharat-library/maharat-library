# GSAP Web Motion

**What this does:** Builds GSAP web animation that stays smooth, sequenced, and leak-free — transforms only, labeled timelines, ScrollTrigger with cleanup, real reduced-motion support.

**Paste to your agent:**

1. Animate transforms (`x`, `y`, `scale`, `rotation`) and `autoAlpha` only. Never tween width/height/top/left. Stacked `from` tweens on one property: set `immediateRender: false` after the first.
2. Sequence multi-step motion on a timeline with labels and relative positions — no delay chains. Use stagger `each`/`amount` with grid awareness.
3. ScrollTrigger: define trigger ranges, scrub or toggle deliberately, pin only with `ScrollTrigger.refresh()` after fonts/images load, batch reveals, and kill triggers + pin spacers on unmount.
4. Register plugins once at module scope; import only what's needed (Flip for layout changes, Draggable+Inertia, SplitText, MorphSVG, CustomEase…).
5. Do animation math with `gsap.utils` (`mapRange`, `clamp`, `snap`, `wrap`, `distribute`) — no hand-computed constants.
6. React: `useGSAP` or `gsap.context()` with `ctx.revert()` cleanup. Vue/Svelte: create on mounted, revert on unmounted. Unmount-remount must leave the page identical.
7. Performance: transforms only, temporary `will-change`, no measurements inside `onUpdate`, verify on a mid-range device profile.
8. `gsap.matchMedia()` for breakpoints and `prefers-reduced-motion` (collapse to instant/fade, unpin). Arabic: split text by words/lines only (never characters — joining breaks), mirror horizontal motion by reading direction, refresh triggers after fonts load.
9. Verify the GSAP library's own license terms at source for my use (the skills material is MIT; the library is separate).

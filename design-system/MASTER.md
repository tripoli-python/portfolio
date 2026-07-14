# Capsule Portfolio — Design System (MASTER)

Flagship WebGL portfolio inspired by igloo.inc. Each project sealed in an ice capsule that
deconstructs on hover/tap to reveal the case. Generated via ui-ux-pro-max, then tuned for the
cold-ice brand (the skill's pink palette was rejected as off-brand).

## Pattern — Immersive / Interactive Experience
- Full-screen 3D hero; content revealed through interaction, not scrolled past.
- CTA appears *after* the user has engaged a capsule.
- MANDATORY: mobile fallback (tap instead of hover) + keep the work discoverable (persistent
  titles) + a skip/quick-access path for impatient visitors.

## Style — Tactile / realistic depth (not flat)
Physical ice material (transmission + clearcoat), real shadows, depth of field, subtle grain.
Premium/luxury register. Watch performance (transmission + post is heavy).

## Color — cold ice (OVERRIDES the skill's pink)
| Token | Hex | Use |
|---|---|---|
| `--bg` | `#A0A5B1` | scene background / fog |
| `--bg-deep` | `#868C9C` | gradient top, depth |
| `--ink` | `#0F2230` | text on light, dark UI |
| `--ice` | `#ECF3F9` | capsule material base |
| `--accent` | `#7FE3FF` | core glow / highlight (cyan) |
| `--cta` | `#0891B2` | solid CTA text/fill on light (AA-safe) |
| core-01 | `#9BDCFF` | AI JOB FINDER (cyan) |
| core-02 | `#8EFFD0` | ADVERTIQ (mint) |
| core-03 | `#FFD59B` | VFS BOT (amber) |
Foreground/background pairs must stay ≥ 4.5:1.

## Typography
- Display / headings: **Manrope** 600–800, wide tracking (Space Grotesk has no Cyrillic; Manrope keeps the clean geometric feel with full Cyrillic).
- Labels / meta / schematic callouts: **IBM Plex Mono** 400–500 (technical, matches igloo.inc).
- Base 16px, line-height 1.5, type scale 12/14/16/18/24/32.

## Motion tokens
- Reveal / explode: 300–500ms, spring/elastic feel; exit ~60–70% of enter duration.
- Magnetic hover on capsules/CTA: `gsap.quickTo(el,'x',{duration:0.4,ease:'elastic.out(1,0.4)'})`.
- Scroll-driven camera (when added): `ScrollTrigger` with `scrub:1` — never onEnter/onLeave (they snap).
- Always respect `prefers-reduced-motion`: kill idle float, parallax, and continuous spin; keep only the meaningful reveal.

## UX must-haves (skill CRITICAL/HIGH)
- Touch targets ≥ 44px; tap fallback for every hover interaction.
- Visible focus states; keyboard/screen-reader path (WebGL needs an accessible project list mirror).
- `cursor: pointer` over interactive 3D objects.
- Responsive checks at 375 / 768 / 1024 / 1440; no horizontal scroll; `min-h-dvh`.
- Skeleton/loader for >1s loads (we have the ASCII-style loader).

## Three.js rules banked (from --stack threejs)
- GLTF: `gltf.scene.traverse(...)` to set `castShadow/receiveShadow` + material overrides — `scene.add(gltf.scene)` alone skips them.
- Scroll camera: `ScrollTrigger { scrub: 1 }`.
- Mobile: handle `touchstart/touchmove` (or unified pointer events) normalized to NDC.

## Applied to the prototype (index.html)
Space Grotesk headings; persistent (dim) project titles → work always discoverable; tap-to-pin
for mobile/touch; `prefers-reduced-motion` gating; `cursor:pointer` on hover; responsive camera fit.

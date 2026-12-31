---
name: glassmorphism
description: "Glassmorphism design system for szimnau.dk: frosted-glass cards, backdrop blur, layered depth, WCAG AA. Use when building UI components, pages or sections for the site."
---

Astro 7, Tailwind v4, no React/Vue, CSS-only animations. `src/styles/global.css` is the source for the palette and fonts (`@theme {}`) and the standard `.glass-card`. Use those, do not redefine them. Never use a white base background.

Colors not in `@theme`: success `#07CA6B`, warning `#E89558`, danger `#EA2143`. Primary `#00d4ff` is for links and key actions, `#0090b3` for hover and secondary actions.

## Glass levels

| Level | blur | white fill | Use for |
|-------|------|------------|---------|
| Subtle | 8px | 3–5% | Background cards, large surfaces |
| Medium | 15px | 5–8% | Standard cards (`.glass-card`) |
| Heavy | 24px | 10–15% | Modals, overlays, CTAs |

- Border: always `1px solid rgba(255,255,255,0.10)`. Dividers: `border-bottom: 1px solid rgba(255,255,255,0.06)`.
- Shadow: `0 8px 32px rgba(0,0,0,0.3)`, heavy `0 16px 48px rgba(0,0,0,0.5)`.
- Below 8px blur the background text bleeds through. Below 3% fill the glass is invisible, above 20% it is an opaque card.
- Glass shows layer order. Do not put it on a flat background with nothing to blur, or mix it with flat, material or neobrutalist components in one view.
- No `overflow: visible` on containers with `backdrop-filter`.
- Always set `-webkit-backdrop-filter` too, and `background: rgba(17,24,39,0.85)` as fallback without backdrop-filter support.

## Layout

- Card padding `1.5rem`, hero and featured cards `2rem`. At least `1rem` between stacked glass surfaces.
- Touch targets at least 44×44px. Headings must work at 390px before scaling up.
- Decide before coding: what sits below the surface, ambient or focal, which motion, and what makes it memorable.

## Patterns

```css
.glass-card { transition: border-color 0.2s ease, box-shadow 0.2s ease; }
.glass-card:hover {
  border-color: rgba(0,212,255,0.3);
  box-shadow: 0 8px 32px rgba(0,0,0,0.3), 0 0 0 1px rgba(0,212,255,0.15);
}

/* Entrance. Stagger siblings with animation-delay */
@keyframes glass-in {
  from { opacity: 0; transform: translateY(12px); }
  to   { opacity: 1; transform: translateY(0); }
}
.glass-card { animation: glass-in 0.4s ease both; }
```

## Accessibility

- Text on glass passes WCAG AA (4.5:1 body, 3:1 large). `#e2e8f0` on standard glass over `#0a0f1a` passes. Check at blur boundaries.
- Focus: solid `outline: 2px solid #00d4ff`, never translucent.
- Wrap animations in `@media (prefers-reduced-motion: no-preference)`.

## Home Assistant cards (`ha-card`, in posts and dashboards)

- Always add `ha-card::before { display: none !important; }`. `::before` is reserved for that, so progress bars and overlays use `::after`.
- Inner cards in a stack-in-card: `background: transparent; box-shadow: none; border: none`.

```css
ha-card { overflow: hidden !important; position: relative !important; }
ha-card::after {
  content: '' !important; position: absolute !important;
  left: 0; top: 0;
  width: Xpct; height: 100% !important;
  background: linear-gradient(90deg, rgba(76,175,80,0.18), rgba(129,199,132,0.05)) !important;
  pointer-events: none !important;
}
```

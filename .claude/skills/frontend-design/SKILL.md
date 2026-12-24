---
name: frontend-design
description: Build distinctive, production-grade frontend components, pages and layouts. Use when asked to build a web component, page, section or layout. For glass-surface UI use the glassmorphism skill.
---

Avoid these default looks: one headline word in italics or an accent color, 01/02/03 markers on content that is not a sequence, rows of identical rounded cards, gradient washes as decoration, and the same fade-up entrance on every section.

## Project constraints (szimnau.dk)

Astro 7 SSG, Tailwind v4, MDX, no React/Vue. CSS tokens live in `src/styles/global.css` under `@theme {}`. The palette, Inter body font and glass card values are fixed. They are defined in the `glassmorphism` skill. Do not change them. Headings use Plus Jakarta Sans. A different display font is allowed if it pairs with Inter and is self-hosted through Fontsource, because the CSP blocks external fonts.

## Design thinking

Make visuals look better.

Before coding, commit to one aesthetic direction:
- **Purpose**: what problem does this interface solve, and for whom?
- **Tone**: pick a clear direction (minimal, editorial, retro-futuristic, brutalist, soft, industrial, etc.) that fits the existing dark glass system.
- **Constraints**: framework, performance, accessibility.
- **Differentiation**: the one thing someone will remember.

Bold maximalism and refined minimalism both work. Intentionality matters, intensity does not. Match code complexity to the vision: maximalist needs elaborate effects, minimal needs precise spacing and typography.

## Aesthetics

- **Typography**: Plus Jakarta Sans for display text, Inter for body. Avoid Arial, Roboto and system fonts for display text.
- **Color**: CSS variables. Dominant colors with sharp accents beat timid, evenly spread palettes. No purple gradients on white.
- **Motion**: CSS-only. One orchestrated page load with staggered reveals (`animation-delay`) beats scattered micro-interactions. Add hover states.
- **Layout**: asymmetry, overlap, grid-breaking elements, generous negative space or controlled density.
- **Depth**: gradient meshes, noise, layered transparencies, dramatic shadows. No flat solid backgrounds by default.

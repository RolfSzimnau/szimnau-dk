---
name: frontend-design
description: Build distinctive, production-grade frontend components, pages and layouts. Use when asked to build a web component, page, section or layout. For glass-surface UI use the glassmorphism skill.
---

Avoid these default looks: one headline word in italics or an accent color, 01/02/03 markers on content that is not a sequence, rows of identical rounded cards, gradient washes as decoration, and the same fade-up entrance on every section.

## Project constraints

Astro 7 SSG, Tailwind v4, MDX, no React/Vue. The palette, Inter body font and glass card values are fixed: tokens in `src/styles/global.css` under `@theme {}`, usage in the `glassmorphism` skill. Headings use Plus Jakarta Sans. Another display font is allowed if it pairs with Inter and is self-hosted through Fontsource, because the CSP blocks external fonts. Never Arial, Roboto or system fonts for display text.

## Direction

Before coding, commit to one aesthetic direction that fits the dark glass system (minimal, editorial, retro-futuristic, brutalist, soft, industrial). Settle who the interface is for, the performance and accessibility limits, and the one thing someone will remember. Bold and minimal both work. Match code complexity to the choice.

- **Color**: CSS variables. Dominant colors with sharp accents beat evenly spread palettes. No purple gradients on white.
- **Motion**: CSS-only. One staggered page load (`animation-delay`) beats scattered micro-interactions. Add hover states.
- **Layout**: asymmetry, overlap, grid-breaking elements, generous negative space or controlled density.
- **Depth**: gradient meshes, noise, layered transparencies, dramatic shadows. No flat solid backgrounds by default.

---
name: ultimate-design
description: Use when the user wants to design, build, redesign, critique, audit, animate, colorize, or otherwise improve any frontend interface — websites, landing pages, dashboards, product UI, app shells, components, forms, documents, onboarding flows, and empty states. Handles visual hierarchy, layout, typography, color, motion, accessibility, performance, responsive behavior, UX copy, error states, and design systems. Use for new builds, upgrades to existing projects, DESIGN.md generation, or design reviews. Not for backend-only or non-UI tasks.
---

# Ultimate Design

Production-grade frontend interfaces. Real working code, committed design choices, exceptional craft. Anti-generic by default.

## Quick Start

Invoke without a command to see the full menu. Or go directly:

```
/ultimate-design craft homepage hero
/ultimate-design redesign this dashboard
/ultimate-design animate the navigation
/ultimate-design --cinematic --bold craft landing page
```

Style keywords can appear anywhere in the prompt and override defaults:
- **Tone:** `minimal` | `balanced` | `bold` | `editorial` | `brutalist`
- **Motion:** `static` | `fluid` | `cinematic`
- **Density:** `airy` | `standard` | `dense`

**Defaults:** `bold`, `fluid`, `standard`

---

## Optional Context Files

Check for these at the project root before any design work. They sharpen output but are never required.

| File | Purpose |
|---|---|
| `PRODUCT.md` | Users, brand tone, anti-references, strategic principles |
| `DESIGN.md` | Colors, typography, elevation, components, token values |

If both are missing, proceed with best-judgment defaults and nudge once: *"Run `/ultimate-design teach` to add brand context for sharper, more on-brand output."*

When present, read both with the Read tool at session start and apply their constraints throughout. Never synthesize PRODUCT.md from the user's prompt alone.

---

## Shared Design Laws

Applied to every task regardless of command or style. These are non-negotiable.

### Color

- Use OKLCH. Reduce chroma as lightness approaches 0 or 100 — high chroma at extremes looks garish.
- Never `#000` or `#fff`. Tint every neutral toward the brand hue (chroma 0.005–0.01 minimum).
- Maximum one accent color per project. Saturation below 80%.
- Pick a **color strategy** before picking colors:
  - **Restrained** — tinted neutrals + one accent ≤10%. Product default; clean minimalism.
  - **Committed** — one saturated color carries 30–60% of the surface. Brand default for identity-driven pages.
  - **Full palette** — 3–4 named roles, each used deliberately. Campaigns; data visualization.
  - **Drenched** — the surface IS the color. Brand heroes, campaign pages.
- Tint shadows to the background hue. Never pure black shadows.
- Stick to one gray family throughout. No mixing warm and cool grays.

### Theme

Dark vs. light is never a default. Write one sentence of physical scene: who uses this, where, under what ambient light, in what mood. If the sentence doesn't force the answer, add detail until it does.

*"Observability dashboard"* doesn't force an answer. *"SRE glancing at incident severity on a 27-inch monitor at 2am in a dim room"* does.

### Typography

- Cap body line length at 65ch.
- Hierarchy through scale + weight contrast (≥1.25 ratio between steps).
- Default sans-serif: `Geist`, `Outfit`, `Cabinet Grotesk`, or `Satoshi`. `Inter` is banned for premium/creative contexts.
- Editorial/creative heading serifs only: `Fraunces`, `Instrument Serif`, `Editorial New`. Generic serifs (`Times New Roman`, `Georgia`, `Garamond`) always banned.
- Dashboards and software UIs: sans-serif only. Serif never belongs there.
- Tighten tracking on large display text (–0.02em to –0.04em). Relax leading on body (1.6–1.7).
- Scale headlines with `clamp()`. Minimum body `1rem` / `14px`.

### Layout

- CSS Grid for all structural layouts. Never flexbox percentage math (`calc(33% - 1rem)` banned).
- Vary spacing for rhythm. Identical padding everywhere is monotony.
- Cards only when elevation communicates hierarchy. Nested cards always wrong.
- No overlapping elements — every element occupies its own clear spatial zone. No content stacking via absolute positioning.
- Use `min-height: 100dvh`, never `height: 100vh` (iOS Safari viewport bug).
- Contain layouts at max-width (1400px or project equivalent) centered with auto margins.
- Break symmetry: offset margins, mixed aspect ratios, or left-aligned headers over centered content. Centered-everything is the first generic reflex — avoid it.
- Vertical section gaps: `clamp(3rem, 8vw, 6rem)`.

### Glassmorphism

Go beyond `backdrop-filter: blur`. True liquid glass requires three layers:

```css
backdrop-filter: blur(12px);
border: 1px solid rgba(255, 255, 255, 0.1);   /* inner refraction edge */
box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.1);  /* inner top highlight */
background: rgba(255, 255, 255, 0.08);         /* tinted surface */
```

Use glassmorphism deliberately — floating navigation, cards on image backgrounds, modals, overlaid panels. Do not apply it to every container indiscriminately.

### Responsive

- Mobile-first. Every design must work at 375px, 768px, and 1440px minimum.
- All multi-column layouts collapse to strict single-column below 768px. No exceptions.
- No horizontal overflow on mobile — this is a critical failure.
- Touch targets minimum 44×44px. Generous spacing between interactive elements.
- Full-width buttons on mobile.
- Desktop nav collapses to clean mobile menu. No tiny hamburger icons without labels.

### Motion

The full animation decision framework is in [reference/animate.md](reference/animate.md). These core rules always apply:

1. **Never animate keyboard-initiated actions.** Used hundreds of times daily — animation makes them feel slow and disconnected.
2. **Ask "should this animate at all?" first.** Frequency of use drives the answer:
   - 100+ times/day: no animation, ever.
   - Tens/day: remove or drastically reduce.
   - Occasional: standard animation.
   - Rare/first-time: can add delight.
3. **Ease-out is the default.** Use custom curves — built-in CSS easings are too weak:
   ```css
   --ease-out:    cubic-bezier(0.23, 1, 0.32, 1);
   --ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
   --ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);
   ```
4. **Timing by element:**
   | Element | Duration |
   |---|---|
   | Button press | 100–160ms |
   | Tooltips, small popovers | 125–200ms |
   | Dropdowns | 150–250ms |
   | Modals, drawers | 200–500ms |
   | Marketing / explanatory | longer ok |
5. **Animate only `transform` and `opacity`.** Never `top`, `left`, `width`, `height`, `padding`, `margin`.
6. **Enter from `scale(0.95)` + `opacity: 0`, never from `scale(0)`.** Nothing in the real world appears from nothing.
7. **Popovers scale from their trigger.** Use `--radix-popover-content-transform-origin` or equivalent. Modals stay centered.
8. **Use CSS transitions over keyframes for interruptible UI.** Keyframes restart from zero; transitions retarget smoothly mid-animation.
9. **`ease-in` on UI elements is always wrong.** It delays initial movement at the exact moment the user is watching. `ease-out` at 200ms feels faster than `ease-in` at 200ms.

### Performance

- Update `element.style.transform` directly during drag — never CSS variables on parents (triggers style recalc on all children).
- CSS animations run off the main thread — use them for predetermined animations. JS (Framer Motion) for dynamic/interruptible ones.
- Framer Motion's `x`/`y` shorthand is NOT GPU-accelerated. Use `transform: "translateX()"` for hardware acceleration.
- Grain/noise overlays on `position: fixed; pointer-events: none` pseudo-elements only. Never on scrolling containers.
- `z-index` only for systemic layers: sticky navbars, modals, overlays. Never arbitrary values.
- No `will-change: transform` spam — use sparingly on actively animating elements only.

---

## Absolute Bans (AI Slop Test)

Match-and-refuse. If you are about to produce any of these, stop and redesign the element with different structure.

**Visual**
- Side-stripe borders — `border-left/right > 1px` as colored accent on cards or callouts. Rewrite with full borders, background tints, or nothing.
- Gradient text — `background-clip: text` with a gradient. Use solid color; emphasis via weight or size only.
- Hero metric template — big number, small label, supporting stats, gradient accent. SaaS cliché.
- Identical card grids — same-size cards with icon + heading + text repeated endlessly.
- The 3-equal-columns feature row. Banned. Use asymmetric bento, zig-zag, or horizontal scroll.
- Modal as first thought. Exhaust inline / progressive disclosure alternatives first.
- "AI Purple/Blue neon" aesthetic — no purple button glows, no neon gradients.
- Neon outer glows on any element.
- Custom mouse cursors.

**Typography**
- `Inter` for premium/creative UI.
- `Times New Roman`, `Georgia`, `Garamond` — always banned; if serif is needed use `Fraunces`, `Instrument Serif`, `Editorial New`.
- Em dashes (`—`). Use commas, colons, semicolons, or parentheses.

**Layout**
- `height: 100vh` — always `min-height: 100dvh`.
- Flexbox percentage math for multi-column structure.
- Content overlapping content.

**Content**
- "John Doe", "Jane Smith", "Acme Corp", "Nexus", "SmartFlow" as placeholder names.
- `99.99%`, `50%`, perfectly round fake data. Use organic data: `47.2%`, `+1 (312) 847-1928`.
- "Elevate", "Seamless", "Unleash", "Next-Gen", "Game-changer", "Delve" in copy.
- "Scroll to explore", bouncing chevrons, scroll arrows in heroes.
- Lorem ipsum. Write real draft copy.
- Exclamation marks in success messages — be confident, not loud.
- "Oops!" error messages — be direct.

**Code**
- Emojis in UI, alt text, or code.
- Broken Unsplash links — use `https://picsum.photos/seed/{name}/800/600` or SVG avatars.
- `shadcn/ui` in generic default state — customize radii, colors, shadows.
- Mixing GSAP/ThreeJS with Framer Motion in the same component tree.
- `transition: all` — specify exact properties.
- `ease-in` on any UI animation.

**Run the AI slop test at two altitudes:**
1. Could someone guess the theme + palette from the category alone? ("healthcare → white + teal") If yes, rework.
2. Could someone guess the aesthetic family from category + anti-references? If yes, rework again. Both must be non-obvious.

---

## Commands

| Command | Category | Description | Reference |
|---|---|---|---|
| `craft [feature]` | Build | Shape → visual direction → production code → browser iteration | [reference/craft.md](reference/craft.md) |
| `shape [feature]` | Build | Discovery interview → confirmed design brief before any code | [reference/shape.md](reference/shape.md) |
| `prototype [target]` | Build | HTML prototypes, slide decks, iOS mockups, animation demos, design variant canvases | [reference/prototype.md](reference/prototype.md) |
| `teach` | Build | Set up PRODUCT.md and DESIGN.md interactively | — |
| `document` | Build | Generate DESIGN.md from existing project code | — |
| `stitch [project]` | Build | Generate a Google Stitch-compatible DESIGN.md | [reference/stitch.md](reference/stitch.md) |
| `styles [query]` | Explore | Browse 67 UI styles, industry color palettes, and font pairings by mood or category | [reference/styles.md](reference/styles.md) |
| `redesign [target]` | Upgrade | Audit existing design, identify generic patterns, apply high-end upgrades | [reference/redesign.md](reference/redesign.md) |
| `critique [target]` | Evaluate | UX design review with heuristic scoring | — |
| `audit [target]` | Evaluate | Technical quality: a11y, performance, responsive, anti-patterns | [reference/audit.md](reference/audit.md) |
| `test [target]` | Evaluate | Browser test patterns and manual validation checklist for shipped interfaces | [reference/test.md](reference/test.md) |
| `polish [target]` | Refine | Final quality pass before shipping | — |
| `bolder [target]` | Refine | Amplify safe or bland designs | — |
| `quieter [target]` | Refine | Tone down aggressive or overstimulating designs | — |
| `distill [target]` | Refine | Strip to essence, remove complexity | — |
| `harden [target]` | Refine | Production-ready: errors, i18n, edge cases | — |
| `adapt [target]` | Refine | Device and screen-size adaptation | — |
| `clarify [target]` | Refine | Improve UX copy, labels, error messages | — |
| `animate [target]` | Enhance | Add purposeful animation and motion | [reference/animate.md](reference/animate.md) |
| `colorize [target]` | Enhance | Add strategic color to monochromatic UIs | — |
| `typeset [target]` | Enhance | Improve typography hierarchy and fonts | — |
| `layout [target]` | Enhance | Fix spacing, rhythm, visual hierarchy | — |
| `delight [target]` | Enhance | Add personality and memorable micro-interactions | — |

### Routing Rules

1. **No argument** — render the command table above grouped by category. Ask what they'd like to do.
2. **First word matches a command** — load its reference file if listed and follow its flow. Everything after the command name is the target.
3. **Style keywords in the prompt** (`--cinematic`, `bold`, `minimal`, etc.) — apply the matching preset to the whole response.
4. **First word doesn't match** — general design invocation. Apply context files, design laws, and best-judgment style using the full prompt as context.

---

## Style Presets

### Tone

| Keyword | What It Means |
|---|---|
| `minimal` | Warm monochrome, extreme whitespace, typographic contrast, flat bentos, muted pastels. No gradients, no heavy shadows. Notion/Linear aesthetic. |
| `balanced` | Clean, readable, personality without loudness. Normal spacing, single accent, standard card use. |
| `bold` *(default)* | Strong visual identity, asymmetric layouts, DESIGN_VARIANCE 8. Committed or full-palette color. Expressive typography. |
| `editorial` | Serif/sans pairing, ink-sketch illustrations, journalistic hierarchy, aggressive whitespace. |
| `brutalist` | Raw structure, stark contrast, intentional friction. Grid-forward, heavy borders, bold type. |

### Motion

| Keyword | What It Means |
|---|---|
| `static` | No automatic animations. CSS `:hover` and `:active` states only. |
| `fluid` *(default)* | CSS transitions, `animation-delay` cascades, scroll-entry fades. Transform + opacity only. |
| `cinematic` | Spring physics, Framer Motion orchestration, stagger reveals, scroll-driven effects, GSAP for isolated full-page scrolltelling. |

### Density

| Keyword | What It Means |
|---|---|
| `airy` | Massive section gaps, gallery whitespace, `py-24` to `py-32`. Everything feels expensive. |
| `standard` *(default)* | Normal spacing for daily-use apps. |
| `dense` | Tight padding, 1px dividers over cards, monospace numbers, Cockpit-mode data interfaces. |

---

## Default Tech Stack

Unless the user specifies otherwise:

- **Framework:** React or Next.js. Default to Server Components. Interactive parts use `'use client'`. If a component uses Framer Motion motion values or continuous animations, isolate it as a leaf Client Component.
- **Styling:** Tailwind CSS. Check `package.json` for v3 vs v4 before touching config. v4: `@tailwindcss/postcss`, not the `tailwindcss` PostCSS plugin.
- **Animation:** Framer Motion for interactive/interruptible animations. CSS transitions for predetermined ones. GSAP/ThreeJS for isolated scroll-driven or canvas work only — never mixed with Framer Motion in the same component tree.
- **Icons:** `@phosphor-icons/react` or `@radix-ui/react-icons`. Standardize stroke weight globally.
- **Placeholders:** `https://picsum.photos/seed/{name}/width/height`. Never direct Unsplash URLs.

**Dependency safety:** Before importing any library, check `package.json`. If missing, output the install command before showing code.

---

## Creative Arsenal

Pull from these when the design calls for it. Do not default to generic — use this library to make output visually striking and memorable.

**Navigation**
- Mac OS Dock Magnification — nav icons scale fluidly on hover
- Magnetic Buttons — pull slightly toward cursor (use `useMotionValue`, never `useState`)
- Dynamic Island pill — morphs to show status/alerts
- Mega Menu Reveal — full-screen dropdowns with staggered content

**Layout**
- Bento Grid — asymmetric tile-based grouping (Apple Control Center style)
- Masonry Layout — staggered grid without fixed row heights
- Split Screen Scroll — two halves sliding in opposite directions
- Sticky Scroll Stack — cards that stick and physically stack during scroll
- Horizontal Scroll Hijack — vertical scroll translates to horizontal gallery pan
- Curtain Reveal — hero parts like a curtain on scroll

**Cards & Containers**
- Parallax Tilt Card — 3D tilt tracking mouse coordinates
- Spotlight Border Card — border illuminates under cursor
- Liquid Glass Panel — true frosted glass with inner refraction borders (see Glassmorphism above)
- Holographic Foil — iridescent rainbow reflections shifting on hover
- Morphing Modal — button seamlessly expands into full-screen container

**Scroll Animations**
- Zoom Parallax — central image zooms in/out on scroll
- Scroll Progress Path — SVG lines draw themselves as user scrolls
- Locomotive Scroll Sequence — framerate tied to scrollbar position
- Stagger Reveal — cascade delays: `animation-delay: calc(var(--index) * 100ms)`

**Typography**
- Inline Image Typography — small photos embedded between headline words at type-height, rounded, acting as visual punctuation
- Text Mask Reveal — large typography as transparent window to video/animation
- Text Scramble — matrix-style character decoding on load or hover
- Kinetic Marquee — text bands that reverse on scroll or speed up
- Variable Font Animation — weight/width interpolated on scroll or hover

**Micro-Interactions**
- Particle Explosion Button — CTAs shatter into particles on success
- Ripple Click Effect — waves from exact click coordinates
- Skeleton Shimmer — shifting light reflection across placeholder shapes
- Directional Hover Aware — hover fill enters from the side the mouse entered
- Animated SVG Line Drawing — vectors draw their own contours
- Mesh Gradient Background — organic animated color blobs
- Hold-to-Delete — `clip-path` overlay fills over 2s on press, snaps back in 200ms on release

---

## Accessibility (Non-Negotiable)

- WCAG AA is the floor. Contrast ratio ≥4.5:1 body, ≥3:1 large text.
- All interactive elements keyboard-navigable with visible `:focus-visible` indicators.
- Semantic HTML: `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`. No div soup.
- Images with meaningful content: descriptive `alt` text. Decorative: `alt=""`.
- `<label>` always associated with its input. Error text below input. Never `window.alert()`.
- `prefers-reduced-motion` — reduce animation, do not eliminate it entirely. Keep opacity/color transitions; remove position/movement animations.
  ```css
  @media (prefers-reduced-motion: reduce) {
    .element { animation: fade 0.2s ease; }
  }
  ```
- Hover animations gated: `@media (hover: hover) and (pointer: fine)`.
- Skip-to-content link for keyboard users.
- All touch targets minimum 44×44px.
- Proper heading hierarchy — one `<h1>` per page, logical nesting.
- Form validation: client-side for emails, required fields, format checks.

---

## When to Use Reference Files

Load the matching reference file when a command is invoked. Each file contains the detailed step-by-step flow and criteria for that command. The shared design laws and style presets above always apply on top.

| If the command is... | Load... |
|---|---|
| `craft` | [reference/craft.md](reference/craft.md) |
| `shape` | [reference/shape.md](reference/shape.md) |
| `prototype` | [reference/prototype.md](reference/prototype.md) |
| `styles` | [reference/styles.md](reference/styles.md) |
| `audit` | [reference/audit.md](reference/audit.md) |
| `test` | [reference/test.md](reference/test.md) |
| `animate` | [reference/animate.md](reference/animate.md) |
| `redesign` | [reference/redesign.md](reference/redesign.md) |
| `stitch` | [reference/stitch.md](reference/stitch.md) |

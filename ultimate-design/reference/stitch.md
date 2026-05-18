# Stitch

Generate a `DESIGN.md` file optimized for Google Stitch screen generation, or any AI design agent that interprets natural-language design systems. Translates the Ultimate Design standard into Stitch's native semantic design language — descriptive rules paired with precise values.

The generated `DESIGN.md` serves as the single source of truth for prompting Stitch to generate new screens that are premium and non-generic.

---

## Before Writing

Ask the user 3 questions:

1. **What is the project?** (product type, audience, purpose)
2. **What's the vibe?** (give examples: "Notion-like minimalism", "bold editorial", "Vercel-dark dashboard")
3. **Any specific constraints?** (brand colors, existing fonts, competitor to avoid looking like)

If answers are already provided in the prompt or in PRODUCT.md/DESIGN.md, skip to generation.

---

## Style Dials (Set These First)

Based on the project description, establish the three dials before writing any content. Default: Creativity 8, Density 4, Motion 6.

| Dial | Range | Default | What It Controls |
|---|---|---|---|
| **Creativity** | 1–10 | 8 | 1=Ultra-minimal/Swiss. 5=Clean with personality. 10=Editorial/bold/inline image typography, strong asymmetry. |
| **Density** | 1–10 | 4 | 1=Gallery-airy, massive whitespace. 5=Balanced daily-app spacing. 10=Cockpit-dense, data-heavy. |
| **Motion** | 1–10 | 6 | 1=Static, no animation noted. 5=Subtle hover/entrance cues. 10=Cinematic orchestration noted in every component. |

Document these at the top of the DESIGN.md output.

---

## Analysis Steps

### 1. Define the Atmosphere

Write an evocative paragraph describing the design's mood, density, and philosophy. Use adjectives from the taste spectrum:
- Density: "Art Gallery Airy" (1–3) → "Daily App Balanced" (4–7) → "Cockpit Dense" (8–10)
- Variance: "Predictable Symmetric" (1–3) → "Offset Asymmetric" (4–7) → "Artsy Chaotic" (8–10)
- Motion: "Static Restrained" (1–3) → "Fluid CSS" (4–7) → "Cinematic Choreography" (8–10)

Example at the target default (Creativity 8, Density 4, Motion 6):
> "A restrained, gallery-airy interface with confident asymmetric layouts and fluid spring-physics motion. The atmosphere is clinical yet warm — like a well-lit architecture studio where every element earns its place through function."

### 2. Map the Color Palette

For each color provide: **Descriptive Name** + **Hex Code** + **Functional Role**.

Mandatory constraints:
- Maximum 1 accent color. Saturation below 80%.
- "AI Purple/Blue Neon" strictly banned — no purple button glows, no neon gradients.
- Neutral base (Zinc/Slate) with a single considered accent (Emerald, Electric Blue, Deep Rose, or Amber Warmth).
- Never pure black (`#000000`) — use Off-Black, Zinc-950, or Charcoal.
- No mixing warm and cool grays.

Standard palette structure:
```
- Canvas White (#F9FAFB) — Primary background surface
- Pure Surface (#FFFFFF) — Card and container fill
- Charcoal Ink (#18181B) — Primary text, Zinc-950 depth
- Steel Secondary (#71717A) — Body text, descriptions, metadata
- Whisper Border (rgba(226,232,240,0.5)) — Card borders, structural 1px lines
- [Accent Name] (#XXXXXX) — Single accent for CTAs, active states, focus rings
```

### 3. Establish Typography

- **Display/Headlines:** Track-tight, controlled fluid scale, weight-driven hierarchy. Not screaming. Leading compressed (1.1). `Inter` banned. Use `Geist`, `Outfit`, `Cabinet Grotesk`, or `Satoshi`.
- **Body:** Relaxed leading (1.65), 65ch max-width, secondary text color.
- **Mono:** `Geist Mono` or `JetBrains Mono`. For code, metadata, timestamps. Required for all numbers when Density > 7.
- Generic serif fonts banned. If serif is needed for editorial contexts, use only: `Fraunces`, `Instrument Serif`, `Editorial New`. Never in dashboards.

### 4. Define the Hero Section

Required for any landing page or marketing surface:
- **Inline Image Typography** — small contextual photos embedded directly between headline words at type-height, rounded, acting as visual punctuation. This is the signature creative technique at high Creativity levels.
- **No Overlapping** — text must never overlap images or other text. Every element has its own clear spatial zone.
- **No Filler Text** — "Scroll to explore", bouncing chevrons, scroll arrows banned.
- **Asymmetric Structure** — centered Hero layouts banned when Creativity > 4.
- **CTA Restraint** — maximum one primary CTA. No secondary "Learn more" links.

### 5. Describe Component Stylings

For each component: shape, color, shadow depth, interaction behavior.

- **Buttons:** Tactile push on `:active` (`-1px translateY` or `scale(0.98)`). No neon glows. No custom cursors.
- **Cards/Containers:** Generously rounded (`2.5rem`). Diffused whisper shadow (`0 20px 40px -15px rgba(0,0,0,0.05)`). Used ONLY when elevation communicates hierarchy. High-density: replace with `border-top` dividers.
- **Inputs/Forms:** Label above input, helper text optional, error below. `0.5rem` gap in label-input-error stack. No floating labels.
- **Loaders:** Skeletal shimmer matching layout dimensions. Never circular spinners.
- **Empty States:** Composed illustration or icon composition with guidance. Never "No data found".
- **Error States:** Inline, contextual, clear recovery action.

### 6. Define Layout Principles

- CSS Grid over Flexbox math — never `calc(33% - 1rem)`.
- No overlapping elements — every element occupies its own grid cell.
- Feature sections: 3-equal-columns banned. Use asymmetric bento, zig-zag, or horizontal scroll.
- Max-width containment (1400px centered).
- `min-height: 100dvh` always — never `height: 100vh`.
- Mobile-first single-column collapse below 768px. No exceptions.
- No horizontal overflow on mobile.

### 7. Encode Motion Philosophy

- **Spring Physics default:** `stiffness: 100, damping: 20`. No linear easing anywhere.
- **Perpetual Micro-Interactions:** Every active dashboard component has an infinite loop state (Pulse, Typewriter, Float, Shimmer).
- **Stagger Orchestration:** Lists mount with cascade delays — never all at once.
- **Hardware Rules:** Animate only `transform` and `opacity`. Grain/noise on fixed pseudo-elements only.

### 8. List Anti-Patterns

Encode these explicitly as "NEVER DO" rules. Include at minimum:
- No emojis anywhere
- No `Inter` font
- No generic serif fonts
- No pure black (`#000000`)
- No neon outer glows
- No oversaturated accents
- No 3-column equal card layouts
- No centered Hero sections (high-creativity projects)
- No filler UI text: "Scroll to explore", bouncing chevrons
- No generic names ("John Doe", "Acme")
- No fake round numbers
- No AI copywriting clichés ("Elevate", "Seamless", "Unleash")
- No broken Unsplash links
- No `height: 100vh`
- No circular loading spinners

---

## Output Format

Generate a complete `DESIGN.md` file using this structure:

```markdown
# Design System: [Project Title]
**Skill:** ultimate-design/stitch

---

## Configuration
| Dial | Level | Description |
|---|---|---|
| Creativity | [1-10] | ... |
| Density | [1-10] | ... |
| Motion | [1-10] | ... |

---

## 1. Visual Theme & Atmosphere
[Evocative paragraph]

## 2. Color Palette & Roles
- **[Name]** (#hex) — [functional role]
[...]

## 3. Typography Rules
- **Display:** [Font] — [specs]
- **Body:** [Font] — [specs]
- **Mono:** [Font] — [use cases]
- **Banned:** [list]

## 4. Hero Section
[Description of the hero pattern for this project]

## 5. Component Stylings
[Buttons, cards, inputs, loaders, empty states, error states]

## 6. Layout Principles
[Grid system, containment, responsive strategy]

## 7. Responsive Rules
[Viewport breakpoints, collapse behavior, touch targets]

## 8. Motion & Interaction
[Spring physics specs, perpetual loops, hardware rules]

## 9. Anti-Patterns (Banned)
[Complete list for this project]
```

---

## Tips for Quality Output

- **Be descriptive:** "Deep Charcoal Ink (#18181B)" not just "dark text"
- **Be functional:** explain what each element is used for
- **Be precise:** include exact hex codes, rem values, pixel values
- **Be opinionated:** this is not a neutral template — enforce the premium aesthetic
- **Encode the bans:** anti-patterns are as important as the rules
- **Start with atmosphere:** understand the vibe before detailing tokens

After generating, ask if the user wants to export it as a `.md` file or if they need the `DESIGN.md` further customized for a specific component library or framework.

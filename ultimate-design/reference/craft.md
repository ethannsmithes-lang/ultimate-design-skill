# Craft

Build a feature end-to-end: shape the design, establish visual direction, build production code, then iterate in-browser until the result meets a high-end studio bar.

---

## The Build Contract

Craft is not a first pass. It is a loop. Required artifacts before calling it done:

1. Confirmed design brief (from `shape` or supplied by the user)
2. Approved visual direction
3. Semantic, functional implementation using the project's real stack
4. Browser check across relevant viewports
5. At least one critique-and-fix pass after first browser inspection

---

## Step 1: Shape the Design

Run `shape`, passing the feature description. Follow the full shape flow (see [shape.md](shape.md)).

Wait for the design brief to be fully confirmed before proceeding. The brief is the blueprint — every implementation decision traces back to it.

If the user has already run shape and has a confirmed brief, skip this step and use the existing brief.

---

## Step 2: Build to Production Quality

Implement the feature following the confirmed brief. Build in deliberate passes so structure, visual system, states, motion, and responsive behavior each get focused attention.

### Production Bar (Definition of Done)

- **Real content.** Remove placeholder copy, dead links, fake controls, and unused scaffold before presenting.
- **Semantic HTML first.** Real headings, landmarks, labels, form associations, button/link semantics, accessible names, and state announcements.
- **Spacing is deliberate.** Calibrate spacing, alignment, grid placement, and vertical rhythm intentionally. No default gaps, no arbitrary margins, no unbalanced whitespace.
- **Typography is intentional.** Chosen font loading strategy, clear hierarchy, readable measure, stable line breaks, no overflow at any viewport.
- **States are designed.** Default, hover (where supported), focus-visible, active, disabled, loading, error, success, empty, overflow, long/short text, first-run — all feel intentional, not afterthoughts.
- **Interaction quality is finished.** Keyboard paths, touch targets, feedback timing, scroll behavior, transitions between states, no hover-only functionality.
- **Motion feels premium.** Use atmospheric reveal, blur, filter, mask effects when they improve the experience. Avoid casual layout-property animation. Verify smoothness in-browser. Respect `prefers-reduced-motion`. Animation never blocks task completion.
- **Responsive behavior is compositional.** Designs adapt — they don't just shrink.
- **Icons are coherent.** Use the project's established icon library. If none, choose one library and stick to it. Never mix styles.
- **Images are optimized.** Correct dimensions, useful alt text, lazy loading below the fold, `srcset`/`picture` for raster assets. No placeholder images in submitted work unless explicitly accepted.
- **Code is maintainable.** Reusable local patterns, clear component boundaries, project conventions. No rasterized UI text.
- **Build passes cleanly.** No obvious console errors, no avoidable layout shift, no broken asset paths.

---

## Step 3: Browser Iteration

**This step is critical. Do not stop after the first implementation pass.**

Open the result in a browser. Inspect rendered screenshots — not just DOM or terminal output.

### Required Viewport Pass

Check at minimum:
- Mobile narrow (375px)
- Tablet / small laptop (768px)
- Desktop wide (1440px)

For each viewport, look for: overlap, clipping, weak hierarchy, off-grid alignment, awkward whitespace, cramped controls, unreadable type, broken imagery, hover-only functionality, text overflow.

### Critique and Fix Loop

After the first browser pass, write a short critique and patch the implementation. Repeat. Continue until no material issues remain against this checklist:

1. **Does it match the brief?** Compare the live result against every section of the design brief.
2. **Does it pass the AI slop test?** If someone saw this and said "AI made this," would they believe it immediately? If yes, it needs more design intention.
3. **Does it violate any absolute bans from SKILL.md?** Side-stripe borders, gradient text, identical card grids, hero metrics, etc.
4. **Are all states handled?** Empty, error, loading, edge cases — each should feel intentional.
5. **Is responsive behavior compositional?** The design adapts, not just shrinks.
6. **Are craft details sharp?** Spacing consistency, optical alignment, type hierarchy, color contrast, icon coherence, interactive feedback, motion timing, focus treatment.

The exit bar: the rendered result looks intentional at all checked viewports, all expected states are handled, no placeholders remain unless accepted, and the quality would be defensible in a high-end studio review.

---

## Step 4: Present

- Show the feature in its primary state
- Summarize the viewports checked and the most important fixes made after inspection
- Walk through key states (empty, error, responsive)
- Explain design decisions that connect back to the brief
- Note any remaining limitations or follow-up risks honestly
- Ask: "What's working? What isn't?"

Iterate based on feedback. Good design is rarely right on the first pass.

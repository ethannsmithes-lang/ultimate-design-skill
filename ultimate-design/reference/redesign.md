# Redesign

Upgrade an existing website or app to premium quality. Audit what's there, identify every generic pattern, and apply high-end improvements without breaking functionality.

**Rules:**
- Work with the existing tech stack. Do not migrate frameworks or styling libraries.
- Do not break existing functionality. Test after every change.
- Check `package.json` before importing any new library.
- If the project uses Tailwind, check the version (v3 vs v4) before touching config.
- Small, targeted improvements over big rewrites.

---

## How It Works

1. **Scan** — Read the codebase. Identify the framework, styling method, current patterns.
2. **Diagnose** — Run through the full audit below. List every generic pattern, weak point, and missing state.
3. **Fix** — Apply targeted upgrades working with the existing stack.

---

## Fix Priority

Apply in this order for maximum visual impact with minimum risk:

1. **Font swap** — biggest instant improvement, lowest risk
2. **Color palette cleanup** — remove clashing or oversaturated colors
3. **Hover and active states** — makes the interface feel alive
4. **Layout and spacing** — proper grid, max-width, consistent padding
5. **Replace generic components** — swap cliché patterns for modern alternatives
6. **Add loading, empty, and error states** — makes it feel finished
7. **Polish typography scale and spacing** — the premium final touch

---

## Design Audit

### Typography

- **Browser default fonts or Inter everywhere.** Replace with a font that has character: `Geist`, `Outfit`, `Cabinet Grotesk`, `Satoshi`. For editorial/creative, pair a distinctive serif header (`Fraunces`, `Instrument Serif`) with a sans-serif body.
- **Headlines lack presence.** Increase size for display text, tighten letter-spacing, reduce line-height. Headlines should feel heavy and intentional.
- **Body text too wide.** Limit paragraph width to ~65ch. Increase line-height for readability.
- **Only Regular (400) and Bold (700) used.** Introduce Medium (500) and SemiBold (600) for subtler hierarchy.
- **Numbers in proportional font.** Use monospace or enable `font-variant-numeric: tabular-nums` for data interfaces.
- **Missing letter-spacing adjustments.** Negative tracking on large headers; positive tracking on small caps or labels.
- **All-caps subheaders everywhere.** Try lowercase italics, sentence case, or small-caps instead.
- **Orphaned words.** Single words on the last line. Fix with `text-wrap: balance` or `text-wrap: pretty`.

### Color and Surfaces

- **Pure `#000000` background.** Replace with off-black, dark charcoal, or tinted dark (`#0a0a0a`, `#121212`, or dark navy).
- **Oversaturated accent colors.** Keep saturation below 80%.
- **More than one accent color.** Pick one. Remove the rest.
- **Mixing warm and cool grays.** Stick to one gray family. Tint all grays consistently.
- **Purple/blue "AI gradient" aesthetic.** Replace with neutral base and a single considered accent.
- **Generic `box-shadow`.** Tint shadows to the background hue. Colored shadows (dark blue shadow on a blue background) instead of pure black at low opacity.
- **Flat design with zero texture.** Add subtle noise, grain, or micro-patterns to backgrounds. Pure flat vectors feel sterile.
- **Perfectly even gradients.** Break uniformity with radial gradients, noise overlays, or mesh gradients.
- **Inconsistent lighting direction.** All shadows should suggest a single, consistent light source.
- **Random dark section in a light page (or vice versa).** Commit to a consistent tone or shift gradually. A sudden `#111` section in a cream page looks copy-pasted.
- **Empty flat sections.** Add background imagery (blurred, overlaid), subtle patterns, or ambient gradients. Use `picsum.photos/seed/{name}/1920/1080` as placeholder where real assets are unavailable.

### Layout

- **Everything centered and symmetrical.** Break with offset margins, mixed aspect ratios, left-aligned headers over centered content.
- **Three equal card columns as feature row.** Replace with 2-column zig-zag, asymmetric grid, horizontal scroll, or masonry.
- **`height: 100vh` on full-screen sections.** Replace with `min-height: 100dvh`.
- **Complex flexbox percentage math.** Replace with CSS Grid.
- **No max-width container.** Add ~1200–1440px constraint with auto margins.
- **Cards of equal height forced by flexbox.** Allow variable heights or use masonry for variable-length content.
- **Uniform border-radius on everything.** Vary: tighter on inner elements, softer on containers.
- **No overlap or depth.** Elements sit flat. Use negative margins to create layering and visual depth.
- **Missing whitespace.** Double the spacing. Let the design breathe.
- **Buttons not bottom-aligned in card groups.** Pin CTAs to the bottom of each card regardless of content height above.
- **Feature lists starting at different Y positions.** In pricing tables or comparison cards, lists should start at the same Y across all columns.

### Interactivity and States

- **No hover states on buttons.** Add background shift, slight scale, or translate on hover.
- **No active/pressed feedback.** Add `scale(0.98)` or `translateY(1px)` on press.
- **Instant transitions.** Add smooth transitions (200–300ms) to all interactive elements.
- **Missing focus ring.** Visible `:focus-visible` indicators are required, not optional.
- **No loading states.** Replace generic circular spinners with skeleton loaders matching the layout shape.
- **No empty states.** Design a composed "getting started" view — not just blank space.
- **No error states.** Add clear, inline error messages for forms.
- **Dead links.** Buttons linking to `#`. Link to real destinations or visually disable them.
- **No current page indication in navigation.**
- **Scroll jumping.** Add `scroll-behavior: smooth` for anchor clicks.
- **Animations on `top`, `left`, `width`, `height`.** Switch to `transform` and `opacity`.

### Content

- **Generic names.** Use diverse, realistic-sounding names — not "John Doe" or "Jane Smith".
- **Fake round numbers.** Use organic data: `47.2%`, `$99.00`, `+1 (312) 847-1928`.
- **Placeholder company names.** "Acme Corp", "Nexus", "SmartFlow" — invent contextual, believable names.
- **AI copywriting clichés.** "Elevate", "Seamless", "Unleash", "Next-Gen", "Game-changer", "Delve" — write plain, specific language instead.
- **Exclamation marks in success messages.** Be confident, not loud.
- **"Oops!" error messages.** Be direct: "Connection failed. Please try again."
- **Passive voice.** Use active voice: "We couldn't save your changes."
- **Lorem Ipsum.** Never use placeholder latin. Write real draft copy.
- **Title Case On Every Header.** Use sentence case.

### Component Patterns

- **Generic card look (border + shadow + white background everywhere).** Remove the border, or use only background, or only spacing. Cards when elevation communicates hierarchy — not by default.
- **Pill-shaped "New" and "Beta" badges.** Try square badges, flags, or plain text labels.
- **Accordion FAQ.** Use a side-by-side list, searchable help, or inline progressive disclosure.
- **3-card carousel testimonials with dots.** Replace with masonry wall, embedded social posts, or single rotating quote.
- **Pricing table with 3 equal towers.** Highlight the recommended tier with color and emphasis.
- **Modals for everything.** Use inline editing, slide-over panels, or expandable sections for simple actions.
- **Avatar circles exclusively.** Try squircles or rounded squares.
- **Footer link farm with 4 equal columns.** Simplify. Focus on main nav paths and legally required links.

### Iconography

- **Lucide or Feather icons exclusively.** These are the "default" AI choice. Use Phosphor or Radix UI for differentiation.
- **Rocketship for "Launch", shield for "Security".** Replace cliché metaphors with less obvious icons.
- **Inconsistent stroke widths.** Standardize to one stroke weight across the project.
- **Missing favicon.** Always include a branded favicon.
- **Stock "diverse team" photos.** Use real photos, candid shots, or a consistent illustration style.

### Code Quality

- **Div soup.** Use semantic HTML: `<nav>`, `<main>`, `<article>`, `<aside>`, `<section>`.
- **Inline styles mixed with CSS classes.** Move all styling to the project's system.
- **Hardcoded pixel widths.** Use relative units (`%`, `rem`, `em`, `max-width`).
- **Missing alt text.** Describe image content for screen readers.
- **Arbitrary z-index values like `9999`.** Establish a clean z-index scale.
- **Commented-out dead code.** Remove all debug artifacts.
- **Import hallucinations.** Verify every import exists in `package.json`.
- **Missing meta tags.** Add `<title>`, `description`, `og:image`, and social sharing tags.

### Strategic Omissions (What AI Typically Forgets)

- **No legal links.** Add privacy policy and terms of service in the footer.
- **No "back" navigation.** Dead ends in user flows. Every page needs a way back.
- **No custom 404 page.** Design a helpful, branded "page not found" experience.
- **No form validation.** Add client-side validation for emails, required fields, format checks.
- **No "skip to content" link.** Essential for keyboard users.
- **No cookie consent.** Add a compliant consent banner if required.

---

## Upgrade Techniques

Pull from these when upgrading generic patterns:

**Typography**
- Variable font animation — interpolate weight or width on scroll or hover
- Outlined-to-fill transitions — text starts as stroke, fills with color on scroll entry
- Text mask reveals — large typography as window to video or animation

**Layout**
- Broken grid / asymmetry — elements that deliberately ignore column structure
- Whitespace maximization — aggressive negative space to force focus
- Parallax card stacks — sections that stick and physically stack during scroll
- Split-screen scroll — two halves sliding in opposite directions

**Motion**
- Staggered entry — elements cascade with slight delays, combining Y translation and opacity fade
- Spring physics — replace linear easing with spring-based motion for natural, weighty feel
- Scroll-driven reveals — content entering through expanding masks tied to scroll progress

**Surfaces**
- True glassmorphism — `backdrop-blur` + 1px inner border + inner shadow for edge refraction
- Spotlight borders — card borders that illuminate under cursor
- Grain/noise overlays — fixed pseudo-element overlay to break digital flatness
- Colored, tinted shadows — shadows that carry background hue instead of generic black

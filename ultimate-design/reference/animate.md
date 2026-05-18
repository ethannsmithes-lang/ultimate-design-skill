# Animate

Add purposeful, high-quality animation to a target. Every animation in this file traces back to Emil Kowalski's design engineering philosophy — the goal is interfaces that feel right without users knowing why.

## Before Writing Any Animation Code

Answer these questions in order. Do not skip ahead.

---

### 1. Should this animate at all?

How often will users see this animation?

| Frequency | Decision |
|---|---|
| 100+ times/day (keyboard shortcuts, command palette, tab switching) | No animation. Ever. |
| Tens of times/day (hover effects, list navigation, small state changes) | Remove or drastically reduce |
| Occasional (modals, drawers, toasts, page transitions) | Standard animation |
| Rare / first-time (onboarding, celebrations, empty state reveals) | Can add delight |

**Never animate keyboard-initiated actions.** Raycast has no open/close animation. That is the optimal experience for something used hundreds of times a day.

---

### 2. What is the purpose?

Every animation must answer "why does this animate?" If the answer is "it looks cool" and the user sees it often, don't animate.

Valid purposes:
- **Spatial consistency** — element enters and exits from the same direction, making swipe-to-dismiss feel intuitive
- **State indication** — a morphing button shows the state change in the UI
- **Explanation** — a marketing animation shows how a feature works
- **Feedback** — a button scales down on press, confirming the interface heard the user
- **Preventing jarring changes** — elements appearing or disappearing without transition feel broken

---

### 3. What easing?

```
Is the element entering or exiting?
  Yes → ease-out (starts fast, feels responsive)
  No →
    Is it moving/morphing on screen?
      Yes → ease-in-out (natural acceleration/deceleration)
    Is it a hover/color change?
      Yes → ease
    Is it constant motion (marquee, progress bar)?
      Yes → linear
    Default → ease-out
```

**Never use `ease-in` on UI animations.** It starts slow — the exact moment the user is watching most closely — making the interface feel sluggish and unresponsive. A dropdown with `ease-in` at 300ms *feels* slower than `ease-out` at the same 300ms.

**Always use custom easing curves.** Built-in CSS easings are too weak. Use these:

```css
--ease-out:    cubic-bezier(0.23, 1, 0.32, 1);      /* strong ease-out for UI interactions */
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);     /* strong ease-in-out for on-screen movement */
--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);      /* iOS-like drawer curve */
```

Resources for stronger variants: [easing.dev](https://easing.dev/) and [easings.co](https://easings.co/).

---

### 4. How fast?

| Element | Duration |
|---|---|
| Button press feedback | 100–160ms |
| Tooltips, small popovers | 125–200ms |
| Dropdowns, selects | 150–250ms |
| Modals, drawers | 200–500ms |
| Marketing / explanatory | Can be longer |

**Keep UI animations under 300ms.** A 180ms dropdown feels more responsive than a 400ms one. Perceived performance matters as much as actual performance — `ease-out` at 200ms *feels* faster than `ease-in` at 200ms because the user sees immediate movement.

---

## Component Patterns

### Buttons

Add `transform: scale(0.97)` on `:active`. Immediate feedback that the interface heard the user.

```css
.button {
  transition: transform 160ms var(--ease-out);
}
.button:active {
  transform: scale(0.97);
}
```

Applies to any pressable element. Scale should be subtle (0.95–0.98).

### Enter Animations — Never from scale(0)

Nothing in the real world disappears and reappears completely. Start from `scale(0.95)` or higher combined with opacity.

```css
/* Wrong */
.entering { transform: scale(0); }

/* Right */
.entering {
  transform: scale(0.95);
  opacity: 0;
}
```

### Popovers — Scale from Trigger

Popovers scale in from their trigger, not from center. `transform-origin: center` is wrong for almost every popover.

**Exception:** Modals stay `transform-origin: center` — they are centered in the viewport and not anchored to a specific trigger.

```css
/* Radix UI */
.popover { transform-origin: var(--radix-popover-content-transform-origin); }

/* Base UI */
.popover { transform-origin: var(--transform-origin); }
```

### Tooltips — Skip Delay on Subsequent Hovers

Delay before the first tooltip (prevent accidental activation). Once one is open, adjacent tooltips open instantly with no animation. This feels faster without defeating the original purpose.

```css
.tooltip {
  transition: transform 125ms var(--ease-out), opacity 125ms var(--ease-out);
  transform-origin: var(--transform-origin);
}
.tooltip[data-starting-style],
.tooltip[data-ending-style] {
  opacity: 0;
  transform: scale(0.97);
}
.tooltip[data-instant] {
  transition-duration: 0ms;
}
```

### Enter with @starting-style

The modern CSS way to animate element entry without JavaScript:

```css
.toast {
  opacity: 1;
  transform: translateY(0);
  transition: opacity 400ms ease, transform 400ms ease;

  @starting-style {
    opacity: 0;
    transform: translateY(100%);
  }
}
```

### Asymmetric Enter/Exit Timing

Slow where the user is deciding, fast where the system is responding.

```css
/* Release: fast — the system is responding */
.overlay {
  transition: clip-path 200ms var(--ease-out);
}
/* Press: slow and deliberate — user is deciding */
.button:active .overlay {
  transition: clip-path 2s linear;
}
```

### Stagger Animations

Multiple elements entering together: stagger their appearance.

```css
.item {
  opacity: 0;
  transform: translateY(8px);
  animation: fadeIn 300ms var(--ease-out) forwards;
  animation-delay: calc(var(--index) * 60ms);
}
@keyframes fadeIn {
  to { opacity: 1; transform: translateY(0); }
}
```

Keep delays short (30–80ms between items). Stagger is decorative — never block interaction while playing.

### Blur to Mask Imperfect Crossfades

When a crossfade between states feels off, add subtle `filter: blur(2px)` during transition. Without blur, two distinct objects overlap during the crossfade. Blur bridges the gap, tricking the eye into perceiving a single smooth transformation.

Keep blur under 20px. Heavy blur is expensive, especially in Safari.

---

## Spring Animations

Springs feel more natural than duration-based animations because they simulate real physics. Use them for:
- Drag interactions with momentum
- Elements that should feel "alive" (Apple Dynamic Island)
- Gestures that can be interrupted mid-animation
- Decorative mouse-tracking interactions

### Configuration

**Apple's approach (recommended):**
```js
{ type: "spring", duration: 0.5, bounce: 0.2 }
```

**Traditional physics (more control):**
```js
{ type: "spring", mass: 1, stiffness: 100, damping: 10 }
```

Keep `bounce` subtle (0.1–0.3). No bounce in most UI contexts. Reserve it for drag-to-dismiss and playful, deliberate interactions.

### Mouse Interactions with Springs

Tying visual changes directly to mouse position feels artificial because it lacks motion inertia. Use `useSpring` from Framer Motion:

```jsx
import { useSpring } from 'framer-motion';

const springRotation = useSpring(mouseX * 0.1, {
  stiffness: 100,
  damping: 10,
});
```

Only apply this for decorative effects. If it were a functional graph in a banking app, no animation would be better.

---

## CSS Transform Mastery

### translateY with Percentages

Percentage values in `translate()` are relative to the element's own size. `translateY(100%)` moves an element by its own height, regardless of actual dimensions. Use this for drawers and toasts.

```css
.drawer-hidden { transform: translateY(100%); }
.toast-enter   { transform: translateY(-100%); }
```

Prefer percentages over hardcoded pixel values.

### clip-path for Reveals

`clip-path: inset(top right bottom left)` defines a rectangular clipping region. Each value eats into the element from that side.

```css
/* Reveal left to right */
.hidden  { clip-path: inset(0 100% 0 0); }
.visible { clip-path: inset(0 0 0 0); }

/* Transition between states */
.overlay {
  clip-path: inset(0 100% 0 0);
  transition: clip-path 200ms var(--ease-out);
}
.button:active .overlay {
  clip-path: inset(0 0 0 0);
  transition: clip-path 2s linear;
}
```

Use clip-path for: tabs with perfect color transitions, hold-to-delete patterns, image reveals on scroll, before/after comparison sliders.

### 3D Transforms

```css
.wrapper { transform-style: preserve-3d; }

@keyframes orbit {
  from { transform: translate(-50%, -50%) rotateY(0deg) translateZ(72px) rotateY(360deg); }
  to   { transform: translate(-50%, -50%) rotateY(360deg) translateZ(72px) rotateY(0deg); }
}
```

---

## Gesture and Drag Interactions

### Momentum-Based Dismissal

Don't require dragging past a fixed threshold. Calculate velocity and dismiss on a quick flick:

```js
const timeTaken = new Date().getTime() - dragStartTime.current.getTime();
const velocity = Math.abs(swipeAmount) / timeTaken;

if (Math.abs(swipeAmount) >= SWIPE_THRESHOLD || velocity > 0.11) {
  dismiss();
}
```

### Damping at Boundaries

When a user drags past the natural boundary, apply increasing damping. Things in real life slow down — they don't suddenly stop.

### Multi-Touch Protection

Ignore additional touch points after the initial drag begins. Without this, switching fingers mid-drag causes the element to jump.

```js
function onPress() {
  if (isDragging) return;
  // start drag
}
```

### Pointer Capture

Set the element to capture all pointer events once dragging starts. Dragging continues even if the pointer leaves element bounds.

---

## Performance

- Only animate `transform` and `opacity`. Layout-triggering properties skip the GPU entirely.
- Update `element.style.transform` directly during drag. Never update a CSS variable on a parent — it recalculates styles for all children.
- Framer Motion's `x`/`y` shorthand uses `requestAnimationFrame` on the main thread. For hardware acceleration, use the full `transform` string:
  ```jsx
  // GPU-accelerated
  <motion.div animate={{ transform: "translateX(100px)" }} />
  ```
- CSS animations stay smooth when the main thread is busy. Use CSS for predetermined animations; Framer Motion for dynamic/interruptible ones.
- WAAPI (Web Animations API) gives JS control with CSS performance:
  ```js
  element.animate(
    [{ clipPath: 'inset(0 0 100% 0)' }, { clipPath: 'inset(0 0 0 0)' }],
    { duration: 1000, fill: 'forwards', easing: 'cubic-bezier(0.77, 0, 0.175, 1)' }
  );
  ```

---

## Review Checklist

Before finalizing any animation work:

| Issue | Fix |
|---|---|
| `transition: all` | Specify exact properties: `transition: transform 200ms var(--ease-out)` |
| `scale(0)` entry | Start from `scale(0.95)` with `opacity: 0` |
| `ease-in` on UI element | Switch to `ease-out` or custom curve |
| `transform-origin: center` on popover | Set to trigger location or use Radix/Base UI CSS variable |
| Animation on keyboard action | Remove animation entirely |
| Duration > 300ms on UI element | Reduce to 150–250ms |
| Hover animation without media query | Add `@media (hover: hover) and (pointer: fine)` |
| Keyframes on rapidly-triggered element | Use CSS transitions for interruptibility |
| Framer Motion `x`/`y` under load | Use `transform: "translateX()"` for GPU acceleration |
| Same enter/exit speed | Make exit faster than enter |
| Elements all appear at once | Add stagger delay (30–80ms between items) |
| No `:active` state on button | Add `transform: scale(0.97)` |
| Bounce/elastic easing | Remove. Only use for drag-to-dismiss and deliberate playful interactions |

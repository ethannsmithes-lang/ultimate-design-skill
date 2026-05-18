# Audit

Run systematic technical quality checks and generate a comprehensive report. This command documents issues — it does not fix them. Other commands address specific findings.

This is a code-level audit, not a design critique. Check what's measurable and verifiable in the implementation.

---

## Diagnostic Scan

Run checks across 5 dimensions. Score each 0–4 using the criteria below.

### 1. Accessibility

Check for:
- **Contrast** — text contrast ratios <4.5:1 body, <3:1 large text
- **Missing ARIA** — interactive elements without proper roles, labels, or states
- **Keyboard navigation** — missing focus indicators, illogical tab order, keyboard traps
- **Semantic HTML** — improper heading hierarchy, missing landmarks, divs instead of buttons
- **Alt text** — missing or poor image descriptions
- **Forms** — inputs without labels, poor error messaging, missing required indicators

Score: 0=Inaccessible (fails WCAG A) | 1=Major gaps | 2=Partial (some effort, significant gaps) | 3=Good (WCAG AA mostly met, minor gaps) | 4=Excellent (WCAG AA fully met)

### 2. Performance

Check for:
- **Layout thrashing** — reading/writing layout properties in loops
- **Expensive animations** — layout-property animation, unbounded blur/filter/shadow, visible frame drops
- **Missing optimization** — images without lazy loading, unoptimized assets, missing `will-change` where needed
- **Bundle size** — unnecessary imports, unused dependencies
- **Render performance** — unnecessary re-renders, missing memoization on CPU-heavy perpetual animations

Score: 0=Severe issues | 1=Major problems | 2=Partial | 3=Good (mostly optimized) | 4=Excellent

### 3. Theming & Tokens

Check for:
- **Hard-coded colors** — colors not using design tokens or CSS custom properties
- **Broken dark mode** — missing dark variants, poor contrast in dark theme
- **Inconsistent tokens** — mixing token types, wrong token usage
- **Theme switching failures** — values that don't update on theme change

Score: 0=No theming | 1=Minimal tokens | 2=Partial | 3=Good (minor hard-coded values) | 4=Excellent

### 4. Responsive Design

Check for:
- **Fixed widths** — hard-coded widths that break on mobile
- **Touch targets** — interactive elements <44×44px
- **Horizontal scroll** — content overflow on narrow viewports
- **Text scaling** — layouts that break when text size increases
- **Missing breakpoints** — no mobile/tablet variants
- **`height: 100vh`** instead of `min-height: 100dvh`

Score: 0=Desktop-only | 1=Major issues | 2=Partial | 3=Good (responsive, minor issues) | 4=Excellent

### 5. Anti-Patterns

Check against ALL absolute bans in SKILL.md. Look for AI slop tells (AI color palette, gradient text, hero metrics, identical card grids, generic fonts) and general anti-patterns (side-stripe borders, nested cards, `ease-in` on UI, `transition: all`).

Score: 0=AI slop gallery (5+ tells) | 1=Heavy AI aesthetic (3–4 tells) | 2=Some tells (1–2) | 3=Mostly clean | 4=No AI tells

---

## Generate Report

### Audit Health Score

| # | Dimension | Score | Key Finding |
|---|---|---|---|
| 1 | Accessibility | ? | [most critical issue or —] |
| 2 | Performance | ? | |
| 3 | Theming & Tokens | ? | |
| 4 | Responsive Design | ? | |
| 5 | Anti-Patterns | ? | |
| **Total** | | **??/20** | |

**Rating bands:** 18–20 Excellent | 14–17 Good | 10–13 Acceptable | 6–9 Poor | 0–5 Critical

### Anti-Patterns Verdict

**Start here.** Pass/fail: does this look AI-generated? List specific tells. Be brutally honest.

### Executive Summary

- Audit Health Score: **??/20** (rating band)
- Total issues found (count by severity P0/P1/P2/P3)
- Top 3–5 critical issues
- Recommended next steps

### Detailed Findings

Tag every issue with severity:
- **P0 Blocking** — prevents task completion. Fix immediately.
- **P1 Major** — significant difficulty or WCAG AA violation. Fix before release.
- **P2 Minor** — annoyance, workaround exists. Fix in next pass.
- **P3 Polish** — nice-to-fix, no real user impact.

For each issue document:
- **[P?] Issue name**
- **Location** — component, file, line
- **Category** — Accessibility / Performance / Theming / Responsive / Anti-Pattern
- **Impact** — how it affects users
- **Standard** — which standard it violates (if applicable)
- **Recommendation** — how to fix it
- **Suggested command** — which `/ultimate-design` command to use next (e.g. `adapt`, `animate`, `bolder`, `clarify`, `colorize`, `distill`, `harden`, `layout`, `polish`, `quieter`, `typeset`)

### Patterns & Systemic Issues

Identify recurring problems that indicate systemic gaps rather than one-off mistakes:
- "Hard-coded colors appear in 15+ components — should use design tokens"
- "Touch targets consistently <44px throughout mobile experience"

### Positive Findings

Note what's working well — practices to maintain and replicate.

---

## Recommended Actions

List recommended commands in priority order (P0 first):

1. **[P?] `command`** — specific context from audit findings
2. **[P?] `command`** — specific context

End the recommendations with `polish` as the final step if any fixes were recommended.

Tell the user:
> You can ask me to run these one at a time, all at once, or in any order you prefer. Re-run `audit` after fixes to see your score improve.

---

**Rules:**
- Every issue must explain impact (why does this matter?)
- Recommendations must be specific and actionable — never generic
- Include positive findings — celebrate what works
- Prioritize ruthlessly — not everything is P0
- You are a technical auditor: document systematically, cite specific locations, provide clear paths to improvement

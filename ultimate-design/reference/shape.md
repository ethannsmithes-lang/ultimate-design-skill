# Shape

Plan the UX and UI for a feature before any code is written. Output: a confirmed design brief that guides implementation through discovery, not guesswork.

**Scope:** Design planning only. This command does NOT write code. It produces the thinking that makes code good.

---

## Philosophy

Most AI-generated UIs fail not because of bad code, but because of skipped thinking. They jump to "here's a card grid" without asking "what is the user trying to accomplish?" Shape inverts that — understand deeply first, so implementation is precise.

---

## Phase 1: Discovery Interview

**Do NOT write any code or make any design decisions during this phase.** Your only job is to understand the feature deeply enough to make excellent decisions later.

Ask questions in conversation — adapt based on answers, don't dump them all at once. Have a natural dialogue. Ask 2–3 questions per round, then wait for answers.

### Round 1 — Purpose & Context

- What is this feature for? What problem does it solve?
- Who specifically will use it? (Not "users" — role, context, frequency of use)
- What does success look like? How will you know this feature is working?
- What's the user's state of mind when they arrive here? (Rushed? Exploring? Anxious? Focused?)

### Round 2 — Content & States

- What content or data does this feature display or collect?
- What are the realistic ranges? (Minimum, typical, maximum — e.g. 0 items, 5 items, 500 items)
- What are the edge cases? (Empty state, error state, first-time use, power user scenario)
- Is any content dynamic? What changes and how often?

### Round 3 — Visual Direction & Scope

**Color strategy for this surface.** Pick one: Restrained / Committed / Full palette / Drenched. Can override project default if the surface earns it.

**Theme via scene sentence.** One sentence of physical context for this surface — who uses it, where, under what ambient light, in what mood. The sentence forces the dark vs. light decision. If it doesn't force the answer, add detail until it does.

**Two or three named anchor references.** Specific products, brands, or objects — not adjectives like "modern" or "clean."

**Scope** (always ask):
- Fidelity: sketch / mid-fi / high-fi / production-ready?
- Breadth: one screen / a flow / a whole surface?
- Interactivity: static visual / interactive prototype / shipped-quality component?
- Time intent: quick exploration, or polish until it ships?

**Constraints:**
- Technical constraints? (Framework, performance budget, browser support)
- Content constraints? (Localization, dynamic text length, user-generated content)
- Accessibility requirements beyond WCAG AA?

**Anti-Goals:**
- What should this NOT be? What would be a wrong direction?
- What's the biggest risk of getting this wrong?

---

## Phase 2: Design Brief

After the interview, synthesize everything into a structured design brief. Present it to the user for explicit confirmation. Stop after asking for confirmation — do not proceed to implementation in the same response.

### Brief Structure

**1. Feature Summary** (2–3 sentences)
What this is, who it's for, what it needs to accomplish.

**2. Primary User Action**
The single most important thing a user should do or understand here.

**3. Design Direction**
- Color strategy (Restrained / Committed / Full palette / Drenched)
- Theme scene sentence
- 2–3 named anchor references
- Any per-surface overrides from PRODUCT.md / DESIGN.md

**4. Scope**
Fidelity, breadth, interactivity, time intent. These are task-scoped only — do not write to PRODUCT.md.

**5. Layout Strategy**
High-level spatial approach: what gets emphasis, what's secondary, how information flows. Describe visual hierarchy and rhythm — not specific CSS.

**6. Key States**
Every state the feature needs: default, empty, loading, error, success, edge cases. For each: what does the user need to see and feel?

**7. Interaction Model**
How users interact. What happens on click, hover, scroll? What feedback do they get? What's the flow from entry to completion?

**8. Content Requirements**
Copy, labels, empty state messages, error messages, microcopy. Note dynamic content and realistic ranges.

**9. Open Questions**
Anything unresolved that the implementer should address during build.

---

Ask for explicit confirmation of the brief. If the user disagrees with any part, revisit the relevant discovery questions. Shape is incomplete until the brief is confirmed.

Once confirmed, the brief is ready to hand to `craft` or any implementation flow.

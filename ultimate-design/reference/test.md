# Test

Lightweight browser testing guidance for interfaces built with ultimate-design. Generates test patterns, validation checklists, and interaction scripts — no Node.js required for the guidance itself.

> **For full automated execution**: The [playwright-skill](https://github.com/lackeyjb/playwright-skill) provides actual browser automation with Playwright. It requires Node.js and `npm run setup` in the skill directory. This reference covers the patterns and thinking — not the runner.

---

## When to Run Tests

Run through these checks before marking any build complete:

| Stage | What to Check |
|---|---|
| After first build | Layout renders at 375px, 768px, 1440px without horizontal overflow |
| After adding interactions | All clickable elements reach their intended destination |
| After animation work | `prefers-reduced-motion` disables motion correctly |
| Before sharing | All placeholder links replaced, no broken images, all forms submit |
| Final pass | Accessibility, keyboard navigation, color contrast |

---

## Critical Workflow (If Using Playwright)

If you have Playwright installed (`npm run setup` in the playwright-skill directory), follow this order — **never skip step 1**:

1. **Auto-detect dev servers first**
   ```bash
   node -e "require('./lib/helpers').detectDevServers().then(s => console.log(JSON.stringify(s)))"
   ```
   - 1 server found → use it automatically
   - Multiple → ask which to test
   - None → ask for URL or help start the server

2. **Write test scripts to `/tmp`** — never to the skill or project directory
   ```
   /tmp/playwright-test-{description}.js
   ```

3. **Always use visible browser** (`headless: false`) unless headless is explicitly requested

4. **Parameterise URLs** — constant at the top of every script, not hardcoded throughout

---

## Test Patterns

### Responsive Layout Check

Validates the design renders correctly across the three mandatory breakpoints.

```javascript
// /tmp/playwright-test-responsive.js
const { chromium } = require('playwright');
const URL = 'http://localhost:3000'; // change this

const viewports = [
  { name: 'Mobile',  width: 375,  height: 812 },
  { name: 'Tablet',  width: 768,  height: 1024 },
  { name: 'Desktop', width: 1440, height: 900 },
];

(async () => {
  const browser = await chromium.launch({ headless: false, slowMo: 100 });
  for (const vp of viewports) {
    const page = await browser.newPage();
    await page.setViewportSize({ width: vp.width, height: vp.height });
    await page.goto(URL);
    await page.waitForLoadState('networkidle');
    // Check for horizontal overflow
    const overflow = await page.evaluate(() =>
      document.body.scrollWidth > window.innerWidth
    );
    console.log(`${vp.name} (${vp.width}px): ${overflow ? '❌ OVERFLOW' : '✅ OK'}`);
    await page.screenshot({ path: `/tmp/screenshot-${vp.name.toLowerCase()}.png` });
    await page.close();
  }
  await browser.close();
})();
```

**What to look for:**
- No horizontal scrollbar at any breakpoint
- Navigation collapses cleanly below 768px
- Text remains readable — no overflow clipping
- Touch targets visibly large enough on mobile view

---

### Clickable Elements Audit

Validates all interactive elements reach a destination. Catches dead links and missing href attributes.

```javascript
// /tmp/playwright-test-links.js
const { chromium } = require('playwright');
const URL = 'http://localhost:3000';

(async () => {
  const browser = await chromium.launch({ headless: false });
  const page = await browser.newPage();
  await page.goto(URL);
  await page.waitForLoadState('networkidle');

  const links = await page.evaluate(() =>
    [...document.querySelectorAll('a, button')].map(el => ({
      tag: el.tagName,
      text: el.textContent?.trim().slice(0, 40),
      href: el.href || null,
      disabled: el.disabled || el.getAttribute('aria-disabled') === 'true',
    }))
  );

  links.forEach(({ tag, text, href, disabled }) => {
    if (tag === 'A' && (!href || href === '#' || href === window?.location?.href)) {
      console.log(`⚠️  Dead link: "${text}" → ${href || 'no href'}`);
    } else if (tag === 'BUTTON' && !disabled) {
      console.log(`ℹ️  Button: "${text}"`);
    }
  });

  await browser.close();
})();
```

---

### Form Validation Test

Submits a form with missing required fields to confirm validation fires, then with valid data to confirm success.

```javascript
// /tmp/playwright-test-form.js
const { chromium } = require('playwright');
const URL = 'http://localhost:3000/contact'; // point at your form page
const { safeClick, safeType } = require('./lib/helpers');

(async () => {
  const browser = await chromium.launch({ headless: false, slowMo: 200 });
  const page = await browser.newPage();
  await page.goto(URL);

  // Test 1: Empty submit — validation should appear
  await safeClick(page, 'button[type="submit"]');
  const errors = await page.$$('[role="alert"], .error, [aria-invalid="true"]');
  console.log(`Empty submit: ${errors.length > 0 ? '✅ Validation fired' : '❌ No validation'}`);

  // Test 2: Valid submit
  await safeType(page, 'input[name="email"]', 'test@example.com');
  await safeType(page, 'input[name="name"]', 'Alex Jordan');
  await safeType(page, 'textarea[name="message"]', 'Test message from Playwright.');
  await safeClick(page, 'button[type="submit"]');
  await page.waitForTimeout(1000);
  console.log('Valid submit: check for success state above ↑');

  await browser.close();
})();
```

---

### Screenshot Capture

Takes a clean screenshot at desktop viewport. Useful for before/after comparisons.

```javascript
// /tmp/playwright-test-screenshot.js
const { chromium } = require('playwright');
const URL = 'http://localhost:3000';
const NAME = 'homepage'; // change per page

(async () => {
  const browser = await chromium.launch({ headless: true }); // headless for clean screenshot
  const page = await browser.newPage();
  await page.setViewportSize({ width: 1440, height: 900 });
  await page.goto(URL);
  await page.waitForLoadState('networkidle');
  await page.waitForTimeout(500); // let animations settle
  await page.screenshot({
    path: `/tmp/${NAME}-${Date.now()}.png`,
    fullPage: true,
  });
  console.log(`Screenshot saved to /tmp/${NAME}-*.png`);
  await browser.close();
})();
```

---

### Accessibility Quick Scan

Checks for the most common accessibility violations without axe-core.

```javascript
// /tmp/playwright-test-a11y.js
const { chromium } = require('playwright');
const URL = 'http://localhost:3000';

(async () => {
  const browser = await chromium.launch({ headless: false });
  const page = await browser.newPage();
  await page.goto(URL);
  await page.waitForLoadState('networkidle');

  const issues = await page.evaluate(() => {
    const results = [];

    // Images without alt text
    document.querySelectorAll('img:not([alt])').forEach(img =>
      results.push(`❌ Missing alt: <img src="${img.src.slice(-40)}">`));

    // Inputs without labels
    document.querySelectorAll('input, textarea, select').forEach(input => {
      const id = input.id;
      const hasLabel = id && document.querySelector(`label[for="${id}"]`);
      const hasAriaLabel = input.getAttribute('aria-label') || input.getAttribute('aria-labelledby');
      if (!hasLabel && !hasAriaLabel)
        results.push(`❌ Input without label: type="${input.type}" name="${input.name}"`);
    });

    // Buttons without accessible text
    document.querySelectorAll('button').forEach(btn => {
      if (!btn.textContent?.trim() && !btn.getAttribute('aria-label'))
        results.push(`❌ Button without text or aria-label`);
    });

    // Multiple h1s
    const h1s = document.querySelectorAll('h1');
    if (h1s.length > 1)
      results.push(`⚠️  Multiple <h1> tags (${h1s.length}) — only one per page`);

    // Skip link
    const skipLink = document.querySelector('a[href="#main"], a[href="#content"], .skip-link');
    if (!skipLink) results.push(`⚠️  No skip-to-content link found`);

    return results;
  });

  if (issues.length === 0) {
    console.log('✅ No basic accessibility issues found');
  } else {
    console.log(`Found ${issues.length} issue(s):`);
    issues.forEach(i => console.log(i));
  }

  await browser.close();
})();
```

---

## Manual Validation Checklist

Use this when you cannot run Playwright. Work through it systematically before shipping.

### Layout & Responsiveness
- [ ] No horizontal overflow at 375px, 768px, 1440px
- [ ] Navigation collapses correctly below 768px
- [ ] All images maintain correct aspect ratio at all breakpoints
- [ ] Text never overlaps images or other text
- [ ] Sections use `min-height: 100dvh` not `height: 100vh`

### Interaction States
- [ ] Every `<a>` has a valid, working href (not `#` or empty)
- [ ] Every `<button>` has a visible `:hover` and `:active` state
- [ ] All form inputs have visible `:focus-visible` outlines
- [ ] Loading state shown when any async action fires
- [ ] Error state shown for any form with invalid input

### Accessibility
- [ ] Every `<img>` has an `alt` attribute
- [ ] Every `<input>` has an associated `<label>`
- [ ] Only one `<h1>` per page
- [ ] Headings nest logically (h1 → h2 → h3, no skipping)
- [ ] Color is not the only indicator of state (errors also use text/icon)
- [ ] Keyboard tab order follows the visual reading order
- [ ] All interactive elements reachable and activatable by keyboard
- [ ] Skip-to-content link present for keyboard users

### Visual Quality
- [ ] No placeholder names ("John Doe", "Acme Corp")
- [ ] No round fake numbers (99%, $100, 1000 users)
- [ ] No lorem ipsum in any visible text
- [ ] No broken image links (all images load)
- [ ] No gradient text (`background-clip: text`)
- [ ] No neon outer glows or AI purple aesthetic
- [ ] No `transition: all` in CSS

### Performance
- [ ] No animations on `top`, `left`, `width`, `height` — only `transform` + `opacity`
- [ ] Large images compressed and served at correct dimensions
- [ ] No layout thrashing (style reads inside animation loops)
- [ ] `prefers-reduced-motion` respected

---

## Tips

- **Detect servers first** — never hardcode `localhost:3000`; the port changes between projects
- **Visible browser by default** — `headless: false` lets you see what's happening; only use headless for clean screenshots
- **Use waitForSelector, not fixed timeouts** — `waitForTimeout(3000)` is fragile; `waitForSelector('.loaded')` is reliable
- **Write tests to `/tmp`** — never save test scripts inside the project; they're throwaway
- **One test file per concern** — responsive / links / forms / a11y / screenshot as separate files

---

## Setup (If Using Full Playwright)

```bash
# Clone and set up playwright-skill
git clone https://github.com/lackeyjb/playwright-skill.git ~/.claude/skills/playwright-skill
cd ~/.claude/skills/playwright-skill/skills/playwright-skill
npm run setup

# Verify
npx playwright --version
```

After setup, you can run any of the scripts above via:
```bash
cd ~/.claude/skills/playwright-skill/skills/playwright-skill
node run.js /tmp/playwright-test-responsive.js
```

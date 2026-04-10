---
name: playwright
description: "Headless browser diagnostics with Playwright. Load pages, take screenshots, read console logs, check network requests, verify rendering. Use for debugging deployed sites."
allowed-tools:
  - Bash
  - Read
---

# Playwright Diagnostics

Run headless browser diagnostics on deployed sites. Load a page, capture screenshots, read console output, check for errors, verify rendering.

Requires: `npx playwright` (installed via npm, no global install needed).

## Commands

### Screenshot a page

```bash
npx playwright screenshot --wait-for-timeout 3000 "<url>" /tmp/playwright-screenshot.png
```

Then read the screenshot with the Read tool to view it.

### Screenshot with full page capture

```bash
npx playwright screenshot --full-page --wait-for-timeout 3000 "<url>" /tmp/playwright-fullpage.png
```

### Save page as PDF

```bash
npx playwright pdf "<url>" /tmp/playwright-page.pdf
```

### Run diagnostic script

For console logs, network errors, DOM checks, or any custom diagnostic, write a Playwright script and run it:

```bash
cat > /tmp/playwright-diag.js << 'SCRIPT'
const { chromium } = require('playwright');

(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage();

  // Capture console messages
  const consoleLogs = [];
  page.on('console', msg => consoleLogs.push(`[${msg.type()}] ${msg.text()}`));

  // Capture page errors
  const errors = [];
  page.on('pageerror', err => errors.push(err.message));

  // Capture failed network requests
  const failedRequests = [];
  page.on('requestfailed', req => failedRequests.push(`${req.method()} ${req.url()} - ${req.failure().errorText}`));

  await page.goto('URL_HERE', { waitUntil: 'networkidle', timeout: 30000 });

  // Wait for dynamic content
  await page.waitForTimeout(3000);

  // Output results
  console.log('=== Console Logs ===');
  consoleLogs.forEach(l => console.log(l));

  console.log('\n=== Page Errors ===');
  errors.forEach(e => console.log(e));

  console.log('\n=== Failed Requests ===');
  failedRequests.forEach(r => console.log(r));

  console.log('\n=== Page Title ===');
  console.log(await page.title());

  // Take screenshot
  await page.screenshot({ path: '/tmp/playwright-diag.png', fullPage: true });
  console.log('\nScreenshot saved to /tmp/playwright-diag.png');

  await browser.close();
})();
SCRIPT

# Replace URL_HERE with the actual URL, then run
sed -i '' "s|URL_HERE|<actual-url>|" /tmp/playwright-diag.js
npx playwright test --config=/dev/null /tmp/playwright-diag.js 2>&1 || node /tmp/playwright-diag.js 2>&1
```

### Check specific elements

```bash
cat > /tmp/playwright-check.js << 'SCRIPT'
const { chromium } = require('playwright');

(async () => {
  const browser = await chromium.launch();
  const page = await browser.newPage();
  await page.goto('URL_HERE', { waitUntil: 'networkidle', timeout: 30000 });

  // Check if an element exists
  const exists = await page.$('SELECTOR_HERE');
  console.log('Element exists:', !!exists);

  // Get element text
  if (exists) {
    const text = await exists.textContent();
    console.log('Text:', text);
  }

  // Get page HTML snippet
  const html = await page.$eval('body', el => el.innerHTML.substring(0, 2000));
  console.log('\nFirst 2000 chars of body:\n', html);

  await browser.close();
})();
SCRIPT

sed -i '' "s|URL_HERE|<actual-url>|; s|SELECTOR_HERE|<css-selector>|" /tmp/playwright-check.js
node /tmp/playwright-check.js 2>&1
```

## Common Diagnostic Patterns

| What you want to check | Approach |
|------------------------|----------|
| Page loads without errors | Diagnostic script, check console + page errors |
| Specific element renders | Check specific elements script |
| Visual appearance | Screenshot command, then Read the image |
| Console errors after deploy | Diagnostic script, filter console logs |
| API calls failing | Diagnostic script, check failed requests |
| Full page looks correct | Full page screenshot |
| Page performance | Diagnostic script with timing: `performance.timing` |

## Tips

- Use `waitUntil: 'networkidle'` for SPAs that load data after initial render
- Add `page.waitForTimeout(3000)` after navigation for JS-heavy pages
- Screenshots are saved to `/tmp/` and can be viewed with the Read tool
- For authenticated pages, use `page.context().addCookies()` before navigation
- Chromium must be installed: run `npx playwright install chromium` if screenshots fail

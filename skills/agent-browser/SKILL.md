---
name: agent-browser
description: Drive a real browser (Chromium or the user's installed Chrome) end-to-end — navigate, click, fill forms, read rendered DOM, take screenshots, follow multi-step flows. Use when the target page needs JavaScript to render, when the task involves login, when scraping requires session state, or when verifying a UI from the user's perspective.
---

# agent-browser

When `WebFetch` returns a JS-only shell or "enable JavaScript" page, you need a real browser. `agent-browser` orchestrates a headless or headed browser session that renders pages, holds cookies, follows redirects, and lets the agent interact like a user.

## When to use

- The page is client-rendered (React/Vue/Svelte/etc.) and HTTP fetch returns no content.
- The flow requires login (the agent has credentials or the user is willing to sign in once).
- Scraping multi-step forms or pagination.
- Verifying that a UI behaves correctly (visual / interaction check).
- Triggering a downloadable resource that only appears after a JS interaction.

## When NOT to use

- The target offers a real API or RSS — use those.
- A simple HTTP GET would work — use `WebFetch`.
- The page's robots.txt or terms forbid automation.

## Capabilities

- **Navigate** to a URL.
- **Wait** for a selector, network idle, or timeout.
- **Read** the rendered text or the DOM tree for a region.
- **Click** any selector (CSS, XPath, accessible role).
- **Type** into inputs; submit forms.
- **Screenshot** a region or the full page.
- **Download** a file triggered by a click.
- **Run JS** in the page context (last resort).
- **Inspect** console messages and network requests.

## Workflow

1. **Confirm policy.** Check the site's robots.txt and ToS. If automation is forbidden, stop and tell the user.
2. **Plan the flow.** Each step should be a single user-visible action: navigate, wait, click, type, read.
3. **Use durable selectors.** Prefer `role`, `name`, `data-testid`, then stable CSS. Avoid nth-child unless you have to.
4. **Wait deliberately.** Wait for the next selector you need, not a fixed delay.
5. **Capture state.** Screenshot key transitions; save raw HTML at the moment you extract data.
6. **Extract.** Pull text from the rendered DOM, not the HTTP response.
7. **Handle errors.** Captchas, rate-limits, login walls — surface these clearly, don't retry blindly.

## Selector strategy

1. **Accessible role / name.** `role="button"` `name="Sign in"` — survives styling changes.
2. **Data attributes.** `[data-testid="checkout-button"]` — stable if the team uses them.
3. **Stable CSS classes.** Tailwind classes are not stable; semantic class names are.
4. **Text content.** `text="Continue"` — fragile to localization but readable.
5. **XPath as last resort.**

## Tactics

- **Session persistence.** Reuse cookies / localStorage across runs to avoid re-login.
- **Headed for dev, headless for prod.** Watch the browser while developing; run headless for repeat jobs.
- **Throttle.** Add realistic delays between actions — many sites detect ms-scale bot behavior.
- **One tab per flow.** Avoid cross-tab interference.

## Output

For a scrape: return the extracted data + a screenshot of the final state.
For a verification: return PASS/FAIL + screenshots at each checkpoint + console errors.
For an action: return the resulting URL + a screenshot.

## Pitfalls

- **Brittle selectors.** Anything from devtools "copy selector" is usually too specific.
- **Sleep-based waits.** Use `waitForSelector`, not `sleep(2000)`.
- **Captcha denial.** If a site shows a captcha, the polite answer is to stop, not to bypass.
- **Leaving state behind.** Clean up: close pages, dismiss modals, log out if asked.

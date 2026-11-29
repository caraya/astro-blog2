---
title: Playwright visual regression testing guide
date: 2027-01-01
tags:
  - playwright
  - visual regression
  - testing
---

Traditional automated tests (like unit, integration, and functional end-to-end tests) verify that application logic works and elements exist in the DOM, but they are blind to how an interface actually looks. A seemingly harmless CSS tweak, dependency update, or browser engine quirk can easily introduce overlapping text, broken responsive layouts, clipped buttons, or misaligned components that pass every functional assertion. Visual regression testing solves this problem by capturing screenshots of your rendered UI and comparing them pixel-by-pixel against approved baseline images, automatically catching unintended styling and cross-browser rendering defects before they reach production.

This guide walks through setting up deterministic, cross-browser visual regression testing with Playwright across Chromium (Chrome), Firefox, and WebKit (Safari), using a 50-pixel diff threshold, element masking, frozen clocks, and Mock Service Worker (MSW).

## Prerequisites and installation

Use Node.js 22.12.0 or later. If the project you are testing already uses Playwright or MSW, retain its tested versions and install compatible versions of any missing packages. Otherwise, install Playwright along with `msw` and the official `@msw/playwright` integration package:

```bash
npm install -D @playwright/test msw @msw/playwright
npx playwright install
```

For consistent dependency versions across environments, commit your project's lockfile and use `npm ci` for subsequent installations.

The TypeScript examples use ES modules. Set `"type": "module"` in your project's `package.json`, and use `import.meta.dirname` to resolve paths relative to each file.

## 1. Configure browsers, thresholds, and global styles

Before running the tests, start the application on port 3000 or update `baseURL` in `playwright.config.ts` to match the running server.

Configure all three browser engines in `playwright.config.ts`. Setting `maxDiffPixels: 50` under `expect.toHaveScreenshot` applies the 50-pixel tolerance globally. Setting `timezoneId: 'UTC'` ensures date strings render identically across local machines and CI runners.

```ts
// playwright.config.ts
import path from 'node:path';
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  fullyParallel: true,
  reporter: 'html',
  expect: {
    toHaveScreenshot: {
      maxDiffPixels: 50,
      animations: 'disabled',
      caret: 'hide',
      stylePath: path.join(import.meta.dirname, 'tests/screenshot.css'),
    },
  },
  use: {
    baseURL: 'http://localhost:3000',
    timezoneId: 'UTC',
    trace: 'on-first-retry',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
  ],
});


```

### Global screenshot stylesheet

Create `tests/screenshot.css` to hide persistently volatile elements (such as embedded iframes or live tickers) across all pages while preserving their layout geometry with `visibility: hidden`:

```css
/* tests/screenshot.css */
iframe,
.live-ticker,
[data-dynamic="hide"] {
  visibility: hidden !important;
}

```

Playwright injects this stylesheet only during screenshot capture. It pierces Shadow DOM and applies to inner frames, as described in the [`stylePath` documentation](https://playwright.dev/docs/api/class-pageassertions#page-assertions-to-have-screenshot-1-option-style-path).

## 2. Neutralizing dynamic content: Masking vs. mocking

Visual regression tests compare screenshots pixel by pixel against a static baseline. Uncontrolled timestamps, animations, random avatars, and live API data create false positives, erode trust in the test suite, and lead to developers blindly updating baselines.

Use a hybrid strategy based on what each element requires:

| Dimension | Mocking (`@msw/playwright`, `page.clock`) | Masking (`mask`, `stylePath`) |
| ----- | ----- | ----- |
| **Visual coverage** | High (tests real rendering, typography, truncation, and alignment inside the element). | Low (a solid box hides the element's pixels, so visual defects inside the masked region often go undetected). |
| **Best suited for** | Core UI content (tables, cards, charts, relative timestamps, user profiles). | Third-party embeds, ads, video players, WebGL canvases, and live system indicators. |
| **Maintenance** | Typed fixtures stay aligned with your API schema at compile time. | Minimal (only breaks if the locator or CSS selector changes). |

> **Why programmatic mocks over HAR files?**
> While Playwright supports `page.routeFromHAR()`, the HAR 1.2 format has no active W3C working standard and records full HTTP transactions (including `Authorization` headers, cookies, and production PII) verbatim as unencrypted JSON. Authoring explicit, typed synthetic mocks with MSW avoids credential leakage, eliminates manual scrubbing steps, and prevents silent format drift.

## 3. Define typed MSW handlers

Keep your baseline mock data in a shared handlers file so unit tests, Storybook, and Playwright all reference the same typed API contract.

Replace `https://api.example.com/v1/dashboard` in both handlers with the dashboard API URL used by your application.

```ts
// mocks/handlers.ts
import { http, HttpResponse } from 'msw';

export interface DashboardPayload {
  user: {
    name: string;
    role: string;
  };
  lastUpdated: string;
  metrics: Array<{ label: string; value: string }>;
}

export const handlers = [
  http.get('https://api.example.com/v1/dashboard', () => {
    const data: DashboardPayload = {
      user: {
        name: 'Alex Rivera',
        role: 'Admin',
      },
      lastUpdated: '2026-03-15T14:30:00.000Z',
      metrics: [
        { label: 'Active users', value: '1,420' },
        { label: 'Conversion rate', value: '4.8%' },
      ],
    };

    return HttpResponse.json(data, { status: 200 });
  }),
];
```

## 4. Create the Playwright network fixture

Extend Playwright's base `test` object with `defineNetworkFixture` from `@msw/playwright`. This routes your MSW handlers through Playwright's native network interception without requiring a Service Worker script in your app bundle. Marking `network` as `auto: true` enables your default handlers automatically for every test.

The `handlers` fixture is configurable with `test.use()` at the file or `describe` level. To override a handler within an individual test, use `network.use()`, as shown below.

```ts
// tests/fixtures.ts
import { test as base, expect } from '@playwright/test';
import { defineNetworkFixture, type NetworkFixture } from '@msw/playwright';
import type { RequestHandler } from 'msw';
import { handlers as defaultHandlers } from '../mocks/handlers';

interface TestFixtures {
  handlers: RequestHandler[];
  network: NetworkFixture;
}

export const test = base.extend<TestFixtures>({
  handlers: [defaultHandlers, { option: true }],
  network: [
    async ({ context, handlers }, use) => {
      const network = defineNetworkFixture({
        context,
        handlers,
      });

      await network.enable();
      await use(network);
      await network.disable();
    },
    { auto: true },
  ],
});

export { expect };


```

## 5. Write deterministic visual regression tests

Import `test` and `expect` from `./fixtures` instead of `@playwright/test`. Combine:

1. Call **`page.clock.setFixedTime()`** before `page.goto()` so relative dates like `"2 minutes ago"` remain deterministic without stalling timers or framework hydration.
2. **`page.route()`** for intercepting external media/avatar URLs with local static placeholder images.
3. **`mask`** for third-party widgets or non-deterministic regions you do not own.
4. **`network.use()`** to override MSW handlers per test for edge cases like error or empty states.

Before taking each screenshot, assert that the expected state is visible. Adapt the text assertions below to match your application's UI.

Replace the avatar URL pattern with one that matches your application, and provide a local placeholder image at `tests/fixtures/placeholder-avatar.png` or update the path to your own image.

```ts
// tests/visual.spec.ts
import path from 'node:path';
import { http, HttpResponse } from 'msw';
import { test, expect } from './fixtures';

test.describe('Dashboard visual regression', () => {
  test.beforeEach(async ({ page }) => {
    // 1. Freeze system time before navigation
    await page.clock.setFixedTime(new Date('2026-03-15T14:32:00.000Z'));

    // 2. Serve a local placeholder for external user avatars
    await page.route('**/avatars/*.png', async (route) => {
      await route.fulfill({
        path: path.join(import.meta.dirname, 'fixtures/placeholder-avatar.png'),
      });
    });
  });

  test('renders populated dashboard state', async ({ page }) => {
    await page.goto('/dashboard');
    await expect(page.getByText('1,420', { exact: true })).toBeVisible();

    // Wait for web fonts to finish loading before capture
    await page.evaluate(() => document.fonts.ready);

    await expect(page).toHaveScreenshot('dashboard-populated.png', {
      fullPage: true,
      maxDiffPixels: 50,
      mask: [
        page.getByTestId('third-party-chat-widget'),
        page.locator('[data-dynamic="mask"]'),
      ],
      maskColor: '#000000',
    });
  });

  test('renders API error state', async ({ page, network }) => {
    // Override the default MSW handler for this test only
    network.use(
      http.get('https://api.example.com/v1/dashboard', () => {
        return HttpResponse.json(
          { error: 'Service temporarily unavailable' },
          { status: 503 }
        );
      })
    );

    await page.goto('/dashboard');
    await expect(page.getByText('Service temporarily unavailable', { exact: true })).toBeVisible();
    await page.evaluate(() => document.fonts.ready);

    await expect(page).toHaveScreenshot('dashboard-error.png', {
      fullPage: true,
      maxDiffPixels: 50,
    });
  });
});


```

## 6. Generate baselines and run tests

Playwright automatically saves separate baseline snapshots per browser engine and operating system.

Review newly generated snapshots to confirm they show the intended appearance before adding them to version control as approved baselines.

```bash
# 1. Generate initial baseline snapshots across Chromium, Firefox, and WebKit
npx playwright test --update-snapshots

# 2. Run visual regression checks against the baselines
npx playwright test

# 3. Inspect side-by-side visual diffs if a test fails
npx playwright show-report
```

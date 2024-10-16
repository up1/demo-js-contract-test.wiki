# Playwright workshop

## 1. Initial Playwright
```
$cd frontend

$mkdir ui-test
$cd ui-test
$npm init playwright@latest 
```

## 2. Config file `playwright.config.js`
```
// @ts-check
const { defineConfig, devices } = require('@playwright/test');

/**
 * Read environment variables from file.
 * https://github.com/motdotla/dotenv
 */
// require('dotenv').config({ path: path.resolve(__dirname, '.env') });

/**
 * @see https://playwright.dev/docs/test-configuration
 */
module.exports = defineConfig({
  ..

  reporter: [ ['html', { open: 'never' }] ],
  use: {
    
    trace: 'on-first-retry',
    video: 'on',
  },

  /* Configure projects for major browsers */
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
  ],
});


```

## 3. Create test case
```
// @ts-check
const { test, expect } = require('@playwright/test');

test('has title', async ({ page }) => {
  await page.goto('http://localhost:5173/');

  // Expect a title "to contain" a substring.
  await expect(page).toHaveTitle("Vite + React");
});

```

## 4. Run test
```
$
```
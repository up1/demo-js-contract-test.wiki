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
$npx playwright test
```

## 5. Add code coverage in test
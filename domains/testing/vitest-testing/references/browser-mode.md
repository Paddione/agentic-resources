# Browser Mode

Apply this reference when a test needs a real browser — component rendering, CSS layout, genuine event dispatch — rather than a DOM shim.

Verified against Vitest 4.1.10, where Browser Mode is stable — <https://vitest.dev/guide/browser/>

## Choosing Browser Mode

Browser Mode exercises a browser engine’s layout, computed styles, focus, and input handling. Budget for browser startup and a browser binary in CI.

**Guidelines:**

- SHOULD use Browser Mode when the result depends on real rendering or input.
- SHOULD keep pure logic tests in Node.

## Provider Setup

`vitest init browser` scaffolds the dependencies and configuration. For an existing Node suite, follow the [Node and browser project example](./test-projects.md#node-and-browser-projects) to enable the provider only for browser tests. Browser Mode uses port 63315 by default. Component tests also need the framework's Vite plugin when the framework requires one.

**Guidelines:**

- MUST configure an official or custom provider factory result for each browser instance. An instance inherits `test.browser.provider` unless its `test.browser.instances` entry supplies its own `provider`. For an official provider, install its package (`@vitest/browser-playwright`, `@vitest/browser-webdriverio`, or `@vitest/browser-preview`).
- SHOULD use Playwright for parallel browser tests in CI. Playwright and WebdriverIO send input through their browser drivers. The preview provider simulates events and suits local preview.

## Locators and Interaction

The suite renders a Help button whose tooltip appears on CSS `:hover` and a visible Settings heading outside the button’s hover area. With Playwright or WebdriverIO, hover the heading first so a previous test’s pointer position cannot affect the initial visibility check.

```ts
import { expect, test } from "vitest";
import { page, userEvent } from "vitest/browser";

test("shows help on hover", async () => {
  const tooltip = page.getByRole("tooltip", { includeHidden: true });
  await userEvent.hover(page.getByRole("heading", { name: "Settings" }));
  await expect.element(tooltip).not.toBeVisible();
  await userEvent.hover(page.getByRole("button", { name: "Help" }));
  await expect.element(tooltip).toBeVisible();
});
```

**Guidelines:**

- MUST import `page` and `userEvent` from `vitest/browser` in v4. It replaces `@vitest/browser/context`. Mixing Testing Library's synthetic input with provider-driven interactions gives inconsistent results.
- MUST await `expect.element(locator)` for a DOM assertion that retries until it passes or times out. A synchronous assertion checks once.
- SHOULD follow the project's locator and test-hook conventions when choosing among `getByRole`, `getByLabelText`, and `getByTestId`.

## Rendering Components

`vitest-browser-react`, `vitest-browser-vue`, and `vitest-browser-svelte` render components; Lit, Preact, Qwik, Solid, and Marko are also supported. For a framework without an official package, `page.elementLocator()` bridges a Testing Library render into Vitest's locator API.

**Guidelines:**

- SHOULD use the official `vitest-browser-*` package for the project's framework rather than a Testing Library render plus a bridge.
- MUST NOT mix Testing Library queries with Vitest locators against the same element; use one query API per test.

## Documented Limits

- `alert`, `confirm`, and `prompt` block the thread and hang the run. Vitest provides default mocks; mocking them explicitly is safer.
- ESM module namespaces are **sealed**, so spying on an export does not work. `vi.mock(..., { spy: true })` is the supported way.
- Modern browsers only: Chrome >= 87, Firefox >= 78, Safari >= 15.4, Edge >= 88.
- `headless` requires Playwright or WebdriverIO; `preview` cannot run headless.

**Guidelines:**

- MUST mock dialog APIs explicitly in any test whose code path can reach one.
- MUST use `{ spy: true }` to observe a module export in Browser Mode; direct spying fails on the sealed namespace.

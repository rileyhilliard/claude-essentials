# TypeScript/React Testing Patterns

Language-specific patterns for testing TypeScript and React applications with Vitest, React Testing Library, and Playwright.

## Contents

- [Integration Test Pattern (React Testing Library)](#integration-test-pattern-react-testing-library)
- [E2E Test Pattern (Playwright)](#e2e-test-pattern-playwright)
- [Query Strategy](#query-strategy)
- [String Management](#string-management)
- [React-Specific Anti-Patterns](#react-specific-anti-patterns)
- [Async Waiting Patterns](#async-waiting-patterns)
- [Tooling Quick Reference](#tooling-quick-reference)
- [Setup Patterns](#setup-patterns)
- [Isolating servers and confirming a flaky fix](#isolating-servers-and-confirming-a-flaky-fix)
- [Browser tests: flaky, slow and review traps](#browser-tests-flaky-slow-and-review-traps)

## Integration Test Pattern (React Testing Library)

```typescript
import { render, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { ItemList } from "./ItemList";
import { StateProvider } from "@/providers/StateProvider";

describe("ItemList", () => {
  const setup = (initialState: Partial<AppState> = {}) => {
    const user = userEvent.setup();
    const result = render(<ItemList />, {
      wrapper: ({ children }) => (
        <StateProvider initialState={initialState}>{children}</StateProvider>
      ),
    });
    return { user, ...result };
  };

  it("should show confirmation when user adds item", async () => {
    const { user } = setup({ items: [] });

    const button = screen.getByRole("button", { name: /add item/i });
    await user.click(button);

    await waitFor(() => {
      expect(screen.getByText(/item added/i)).toBeVisible();
    });
  });
});
```

## E2E Test Pattern (Playwright)

```typescript
import { test, expect } from "@playwright/test";

test("should complete checkout workflow", async ({ page }) => {
  await page.goto("/dashboard");

  // Given: user is on dashboard
  await expect(page.getByRole("heading", { name: "Dashboard" })).toBeVisible();

  // When: user adds item to cart
  await page.getByRole("button", { name: "Add to Cart" }).click();

  // Then: confirmation appears
  await expect(page.getByText("Added to cart")).toBeVisible();
});
```

## Query Strategy

**Use semantic queries (order of preference):**

1. `getByRole("button", { name: /submit/i })` - Accessibility-based
2. `getByLabelText(/email/i)` - Form labels
3. `getByText(/welcome/i)` - Visible text
4. `getByPlaceholderText(/search/i)` - Input placeholders

**Avoid:**

- `getByTestId` - Implementation detail
- CSS selectors - Brittle, breaks during refactoring
- Internal state queries - Not user-observable

## String Management

**Use source constants, not hard-coded strings:**

```typescript
// Good - References actual constant
import { MESSAGES } from "@/constants/messages";
expect(screen.getByText(MESSAGES.SUCCESS)).toBeVisible();

// Bad - Hard-coded, breaks when copy changes
expect(screen.getByText("Action completed successfully!")).toBeVisible();
```

## React-Specific Anti-Patterns

### Testing Mock Behavior

```typescript
// BAD: Testing mock existence, not real behavior
test("renders sidebar", () => {
  render(<Page />);
  expect(screen.getByTestId("sidebar-mock")).toBeInTheDocument();
});

// GOOD: Test real component with semantic query
test("renders sidebar", () => {
  render(<Page />);
  expect(screen.getByRole("navigation")).toBeInTheDocument();
});
```

### Mocking Internal Components

```typescript
// BAD: Mock internal dependencies
vi.mock("./Sidebar", () => ({
  Sidebar: () => <div data-testid="sidebar-mock" />,
}));

// GOOD: Use real components, mock at system boundaries only
// Only mock external APIs, not internal components
```

## Async Waiting Patterns

Use framework-provided waiting utilities, not arbitrary timeouts:

```typescript
// BAD: Guessing at timing
await new Promise((r) => setTimeout(r, 500));
expect(screen.getByText("Done")).toBeVisible();

// GOOD: Wait for the actual condition
await waitFor(() => {
  expect(screen.getByText("Done")).toBeVisible();
});

// GOOD: Playwright auto-waits
await expect(page.getByText("Done")).toBeVisible();
```

For async waiting patterns (waitFor, findBy, Playwright auto-waiting), see [waiting-typescript.md](waiting-typescript.md).

## Tooling Quick Reference

| Tool                  | Purpose            | Best For                        |
| --------------------- | ------------------ | ------------------------------- |
| Vitest                | Test runner        | Vite projects, fast, TS native  |
| Jest                  | Test runner        | Legacy projects, wide ecosystem |
| React Testing Library | Component testing  | Integration tests with real DOM |
| Playwright            | Browser automation | E2E tests, cross-browser        |
| MSW                   | API mocking        | Mock fetch at network level     |

## Setup Patterns

### Vitest + RTL Setup

```typescript
// vitest.config.ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",
    setupFiles: ["./vitest.setup.ts"],
    globals: true,
  },
});
```

```typescript
// vitest.setup.ts
import "@testing-library/jest-dom/vitest";
import { cleanup } from "@testing-library/react";
import { afterEach, vi } from "vitest";

afterEach(() => {
  cleanup();
  vi.clearAllMocks();
});
```

### Playwright Setup

```typescript
// playwright.config.ts
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./e2e",
  fullyParallel: true,
  use: {
    baseURL: "http://localhost:3000",
    trace: "on-first-retry",
  },
  projects: [
    { name: "chromium", use: { ...devices["Desktop Chrome"] } },
    { name: "firefox", use: { ...devices["Desktop Firefox"] } },
  ],
});
```

### MSW Setup for API Mocking

```typescript
// mocks/handlers.ts
import { http, HttpResponse } from "msw";

export const handlers = [
  http.get("/api/users", () => {
    return HttpResponse.json([
      { id: 1, name: "John" },
      { id: 2, name: "Jane" },
    ]);
  }),
];
```

```typescript
// mocks/server.ts
import { setupServer } from "msw/node";
import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

```typescript
// vitest.setup.ts
import { server } from "./mocks/server";

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

## Isolating servers and confirming a flaky fix

Let the OS pick a free port so parallel workers never collide:

```typescript
// Let the OS pick a free port
const server = app.listen(0);
const { port } = server.address();
```

Confirm a flaky fix by running the file many times in parallel after `--runInBand` (Jest) or `--maxWorkers=1` (Vitest) passes.

## Browser tests: flaky, slow and review traps

These add to [flaky-tests.md](flaky-tests.md), [slow-tests.md](slow-tests.md) and [reviewing-tests.md](reviewing-tests.md) for tests that run in a browser.

Patterns that flake later:

| Pattern | Fails when | Instead |
| --- | --- | --- |
| Polling for a short CSS animation or transition state | The state ends before the poll sees it | Pause only that animation, and end it with its real end event |
| A network lull (`networkidle`) as proof that nothing loaded | A request starts after the lull | Log requests for the whole test and assert the ordered log around a marker |
| Host differences: scrollbars, fonts, device scale, locale | The test moves to a runner on another platform | Pin the difference once for the whole project in its setup file, not in one test |
| Faking a browser preference (`matchMedia` for reduced motion or color scheme) that the browser driver can emulate | The spy misses CSS media rules and anything else that reads the real setting | Emulate it through the driver (`page.emulateMedia`), and reset it when the test ends |

Slow patterns:

| Pattern | Cost | Instead |
| --- | --- | --- |
| Browser tests on the framework's development build | Development-only checks and warnings can take a quarter to a third of CPU | Run most of the suite on the production build and one shard on development to keep the warnings. Without React's `act()`, render returns before the app mounts, so wait for a mounted landmark before checking that a loading state is gone |
| Pointer clicks for setup steps that aren't about the pointer | Each click waits on actionability checks (tens of milliseconds) plus the app's work, and clicks dominate browser-test time | Use keyboard input for setup in shared helpers (close a dialog with Escape), and keep clicks where the click is the behavior |
| Captures nobody asserts (screenshots for a human to compare) in the default run | A page load and a render per capture | Put them behind an opt-in variable |

Review traps:

| Trap | Why it passes when it shouldn't | Fix |
| --- | --- | --- |
| Absence of lazy requests checked after a page settles, reading `response` events | A request that started but hasn't answered isn't in the log yet; one scheduled on idle comes later | Log `request` events for the whole test, wait one idle round, push a marker before the user action, and assert the whole ordered log |
| Every animation in a file paused to make one transient state assertable | Entry animations freeze at their start, so later steps act on elements a user can't see | Pause only the animation under test, and end it through its real end event |
| A per-worker shared fixture captured right after an action | Fonts or a redraw that hasn't settled poison every consumer's reference | Wait for fonts and a stable drawing before capturing |

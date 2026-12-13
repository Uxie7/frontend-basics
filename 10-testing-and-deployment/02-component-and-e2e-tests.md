# Component and End-to-End Tests

## Component test
Needs a DOM environment such as `jsdom`.
```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";
import ReviewForm from "./ReviewForm";

it("submits the review", async () => {
  const onAdd = vi.fn();
  render(<ReviewForm onAdd={onAdd} />);
  await userEvent.type(screen.getByLabelText("Review"), "Great");
  await userEvent.click(screen.getByRole("button", { name: "Post" }));
  expect(onAdd).toHaveBeenCalledWith("Great");
});
```
Query by role or label first, as users do.

## End to end
```ts
import { test, expect } from "@playwright/test";

test("opens a book", async ({ page }) => {
  await page.goto("/"); // needs baseURL in the config
  await page.getByRole("link", { name: "Dune" }).click();
  await expect(page.getByRole("heading", { name: "Dune" })).toBeVisible();
});
```
Mock network calls in component tests, for example with MSW.

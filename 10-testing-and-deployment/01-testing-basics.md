# Testing Basics

| Level | Tests | Speed | Tool |
|---|---|---|---|
| Unit | One function | Fast | Vitest, Jest |
| Component | UI behaviour | Medium | React Testing Library |
| End to end | Full user flow in a browser | Slow | Playwright |

```ts
// average.test.ts
import { describe, it, expect } from "vitest";
import { average } from "./average";

describe("average", () => {
  it("averages ratings", () => expect(average([4, 5])).toBe(4.5));
  it("handles no ratings", () => expect(average([])).toBe(0));
});
```
Follow **Arrange, Act, Assert**. Test behaviour rather than implementation, and write many fast tests with a few end-to-end ones.

# Unions and Narrowing

A union allows several types; narrowing works out which one you have.

```ts
function format(id: string | number) {
  if (typeof id === "string") return id.toUpperCase();
  return id.toFixed(0);         // number here
}
```
Other guards: `instanceof`, `in`, equality checks, truthiness.

## Discriminated unions
Ideal for UI request states, as impossible combinations cannot be written.
```ts
type State =
  | { status: "loading" }
  | { status: "error"; message: string }
  | { status: "success"; books: string[] };

function view(s: State): string {
  switch (s.status) {
    case "loading": return "Loading...";
    case "error":   return s.message;
    case "success": return s.books.join(", ");
    default: {
      const unreachable: never = s; // fails if a case is missed
      return unreachable;
    }
  }
}
```

## Custom guard
```ts
const isString = (v: unknown): v is string => typeof v === "string";
```

# Types and Interfaces

TypeScript adds static types to JavaScript. Types are checked before running and removed from the output.

```ts
interface Book {
  id: number;
  title: string;
  author?: string;              // optional
  readonly createdAt: string;
}
type ID = string | number;
type Pair = [string, number];   // tuple

function rate(book: Book, stars = 5): string {
  return `${book.title}: ${stars}`;
}
```

| | `interface` | `type` |
|---|---|---|
| Object shapes | Yes | Yes |
| Unions, tuples | No | Yes |
| Extending | `extends` | `&` intersection |
| Declaration merging | Yes | No |

| Type | Meaning |
|---|---|
| `any` | Turns checking off |
| `unknown` | Must be narrowed before use |
| `never` | A value that cannot occur |
| `void` | No useful return value |

Enable `"strict": true` in `tsconfig.json`.

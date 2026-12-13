# Generics and Utility Types

Generics keep type information while staying reusable.
```ts
function first<T>(items: T[]): T | undefined {
  return items[0];
}

interface ApiResponse<T> { data: T; error: string | null; }

function getKey<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
```

| Utility | Result |
|---|---|
| `Partial<T>` | All properties optional |
| `Required<T>` | All required |
| `Pick<T, K>` | Selected keys |
| `Omit<T, K>` | All except those keys |
| `Record<K, V>` | Object with keys K and values V |
| `ReturnType<F>` | A function's return type |

```ts
interface Review { id: number; rating: number; text: string; }
type NewReview = Omit<Review, "id">;
type ReviewPatch = Partial<NewReview>;
```
Types do not validate API data at runtime. Use a schema library such as Zod for that.

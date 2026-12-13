# App Router

Next.js is a React framework with routing, server rendering and a backend. Folders inside `app/` define routes.

| File | Role |
|---|---|
| `page.tsx` | The route's UI |
| `layout.tsx` | Shared wrapper that persists across navigation |
| `loading.tsx` | Loading fallback |
| `error.tsx` | Error boundary (client component) |
| `not-found.tsx` | 404 UI |
| `route.ts` | API endpoint |
| `proxy.ts` (project root) | Runs before requests, formerly `middleware.ts` |

## Dynamic route
```tsx
// app/books/[id]/page.tsx
export default async function Page({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params; // params is async
  return <h1>Book {id}</h1>;
}
```
Use `<Link href="/books/1">` for client-side navigation. `(group)` folders organise routes without changing the URL.

# Data Fetching and Caching

Fetch directly in server components.
```tsx
export default async function Books() {
  const res = await fetch("https://api.example.com/books", {
    next: { revalidate: 60 },   // cache for 60 seconds
  });
  if (!res.ok) throw new Error("Failed to load");
  const books: { id: number; title: string }[] = await res.json();
  return <ul>{books.map(b => <li key={b.id}>{b.title}</li>)}</ul>;
}
```
`fetch` is not cached by default.

## Server Actions
Server functions that forms can call.
```tsx
// app/actions.ts
"use server";
import { revalidatePath } from "next/cache";

export async function addReview(formData: FormData) {
  const text = String(formData.get("text") ?? "").trim();
  if (!text) return;
  // check the session, then save to the database
  revalidatePath("/books");
}
```
Treat every action as a public endpoint: authenticate and validate inside it.

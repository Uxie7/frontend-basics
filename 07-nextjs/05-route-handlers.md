# Route Handlers

API endpoints inside the same project.
```ts
// app/api/reviews/route.ts
export async function GET() {
  return Response.json([{ id: 1, rating: 5 }]);
}

export async function POST(request: Request) {
  const body = await request.json().catch(() => null);
  if (!body || typeof body.rating !== "number" || body.rating < 1 || body.rating > 5) {
    return Response.json({ error: "Rating must be 1 to 5" }, { status: 400 });
  }
  return Response.json(body, { status: 201 });
}
```

| Use | When |
|---|---|
| Route handler | External clients, webhooks, public API |
| Server Action | Mutations from your own UI |
| Direct query | Reading data in a server component |

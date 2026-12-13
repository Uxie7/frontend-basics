# HTTP for Frontend

| Method | Use | Idempotent |
|---|---|---|
| GET | Read | Yes |
| POST | Create | No |
| PUT | Replace | Yes |
| PATCH | Partial update | Not guaranteed |
| DELETE | Remove | Yes |

| Status | Meaning | UI response |
|---|---|---|
| 200, 201 | Success | Show result |
| 400, 422 | Invalid input | Show field errors |
| 401 | Not authenticated | Send to login |
| 403 | Not allowed | Show access message |
| 404 | Not found | Show empty page |
| 429 | Too many requests | Retry later |
| 500 | Server error | Offer retry |

```js
await fetch("/api/reviews", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ rating: 5, text: "Loved it" }),
});
```
Caching is controlled by `Cache-Control` and `ETag`; a 304 response reuses the cached copy.

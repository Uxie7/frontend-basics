# Promises and async/await

A promise is a future result: **pending**, then **fulfilled** or **rejected**.

```js
async function getBook(id) {
  try {
    const res = await fetch(`/api/books/${id}`);
    // fetch does not reject on 404 or 500
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return await res.json();
  } catch (err) {
    console.error(err);
    throw err;
  }
}
```

| Combinator | Behaviour |
|---|---|
| `Promise.all` | All succeed, or rejects on first failure |
| `Promise.allSettled` | Waits for all, reports each |
| `Promise.race` | First to settle |
| `Promise.any` | First to succeed |

Run independent requests together: `await Promise.all([getBook(1), getBook(2)])`.

# Fetch and Axios

| | `fetch` | Axios |
|---|---|---|
| Availability | Built in | Library |
| HTTP error status | Does not reject | Rejects by default |
| JSON | Manual `res.json()` | Automatic |
| Interceptors | No | Yes |

## A small wrapper
```ts
export async function api<T>(path: string, options: RequestInit = {}): Promise<T> {
  const headers = new Headers(options.headers);
  if (options.body) headers.set("Content-Type", "application/json");
  const res = await fetch(`/api${path}`, {
    signal: AbortSignal.timeout(8000), // give up after 8 seconds
    ...options,
    headers,
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.status === 204 ? (undefined as T) : res.json();
}
```
This wrapper assumes a JSON API. Keeping requests in one place makes errors and headers consistent.

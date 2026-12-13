# Authentication Flows

| | Session cookie | JWT |
|---|---|---|
| State | Stored on the server | Carried in the token |
| Revoking | Easy | Harder before expiry |
| Browser storage | `HttpOnly` cookie | Prefer `HttpOnly` cookie |

## Flow
1. User submits credentials
2. Server verifies and sets an `HttpOnly`, `Secure` cookie
3. Browser sends it with later requests
4. On 401, redirect to login
5. Logout clears the session and cookie

```ts
await fetch("https://api.example.com/me", {
  credentials: "include", // needed to send cookies cross-origin
});
```
Hiding a button is not security; the server checks every request. For real projects use a maintained library or provider such as Auth.js or Clerk.

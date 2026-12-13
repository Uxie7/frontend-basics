# Storage and Cookies

| | localStorage | sessionStorage | Cookies | IndexedDB |
|---|---|---|---|---|
| Lifetime | Until cleared | Tab session | Set by expiry | Until cleared |
| Sent to server | No | No | Yes | No |
| Size | About 5 MB | About 5 MB | About 4 KB each | Large |

```js
localStorage.setItem("theme", JSON.stringify("dark"));
const theme = JSON.parse(localStorage.getItem("theme") ?? '"light"');
```

## Secure cookie
```
Set-Cookie: session=abc; HttpOnly; Secure; SameSite=Lax
```
`HttpOnly` hides it from JavaScript, `Secure` restricts it to HTTPS, `SameSite` limits cross-site sending. Avoid keeping auth tokens in localStorage, since any injected script can read them.

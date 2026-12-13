# CORS and Security

## Same-origin policy
Origin = scheme + host + port. A page cannot read responses from another origin unless the server allows it with **CORS** headers.
```
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Credentials: true
```
Non-simple requests (such as `PUT`, or a JSON content type) first send an `OPTIONS` **preflight**. CORS is fixed on the server, not in frontend code.

## Common attacks
| Attack | What happens | Defence |
|---|---|---|
| XSS | Injected script runs on your page | Escape output, avoid `innerHTML`, set CSP |
| CSRF | Another site triggers a request with your cookies | `SameSite`, CSRF tokens |
| Clickjacking | Page hidden inside a frame | CSP `frame-ancestors` |

Never ship secrets in frontend code; users can read all of it.

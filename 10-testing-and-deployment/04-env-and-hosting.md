# Environment Variables and Hosting

| Framework | Exposed to the browser |
|---|---|
| Vite | `VITE_` prefix, read via `import.meta.env` |
| Next.js | `NEXT_PUBLIC_` prefix, read via `process.env` |

Anything exposed is public. Keep secrets server-side, and add `.env*` files to `.gitignore`.

| Host | Suits |
|---|---|
| Vercel | Next.js |
| Netlify | Static sites and SPAs |
| GitHub Pages | Static files only |

## Simple CI
```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 24, cache: npm }
      - run: npm ci
      - run: npm test
      - run: npm run build
```
A single page app needs a rewrite to `index.html`, or refreshing a nested route returns 404.

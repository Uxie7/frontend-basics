# Build Tools

| Tool | Role |
|---|---|
| npm, pnpm | Install packages, run scripts |
| Vite | Dev server and production build |
| Turbopack | Default bundler in Next.js |
| TypeScript | Type checking |
| ESLint, Prettier | Code quality, formatting |

A build **transpiles** (TSX to JavaScript), **bundles**, **minifies** and tree shakes.

```bash
npm create vite@latest my-app -- --template react-ts
npm run dev      # local server
npm run build    # production output in dist/
```
`dependencies` are needed by the app; `devDependencies` only for development. Commit the lock file and use `npm ci` in CI for repeatable installs.

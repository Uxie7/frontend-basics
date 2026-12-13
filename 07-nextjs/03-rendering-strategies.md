# Rendering Strategies

| Strategy | HTML built | Good for |
|---|---|---|
| CSR | In the browser | Private dashboards |
| SSR | On each request | Personalised pages |
| SSG | At build time | Docs, blogs |
| ISR | Built, then refreshed periodically | Book pages |

```tsx
// ISR: regenerate at most once an hour
export const revalidate = 3600;

// Pre-build known dynamic pages
export async function generateStaticParams() {
  return [{ id: "1" }, { id: "2" }];
}
```
With **Cache Components** enabled (`cacheComponents: true`), one page can mix a static shell, cached parts (`"use cache"`) and streamed dynamic parts wrapped in `<Suspense>`. The `revalidate` export is for projects without that setting.

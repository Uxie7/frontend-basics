# Code Splitting and Lazy Loading

Send only the JavaScript needed now.

```jsx
import { lazy, Suspense } from "react";
const Reviews = lazy(() => import("./Reviews")); // separate chunk, default export

<Suspense fallback={<p>Loading...</p>}>
  <Reviews />
</Suspense>
```
In Next.js, routes are split automatically; `next/dynamic` splits individual components and `next/image` resizes and lazy loads images.

| Technique | Benefit |
|---|---|
| Route splitting | Smaller first load |
| Tree shaking | Removes unused exports |
| Compression (Brotli, gzip) | Smaller transfer |
| CDN | Lower latency |
| List virtualisation | Renders only visible rows |

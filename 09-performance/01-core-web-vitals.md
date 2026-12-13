# Core Web Vitals

| Metric | Measures | Good | Common fix |
|---|---|---|---|
| LCP (Largest Contentful Paint) | Loading | 2.5 s or less | Optimise and preload the main image, faster server |
| INP (Interaction to Next Paint) | Responsiveness | 200 ms or less | Break up long tasks, less JavaScript |
| CLS (Cumulative Layout Shift) | Visual stability | 0.1 or less | Set image dimensions, reserve space |

Targets apply at the 75th percentile of page visits.

```html
<img src="cover.webp" width="300" height="450" alt="Dune cover" fetchpriority="high">
<img src="other.webp" width="300" height="450" alt="Emma cover" loading="lazy">
```
Do not lazy load the main above-the-fold image.

Tools: Lighthouse for lab tests, the DevTools Performance panel for debugging, and the `web-vitals` library for real users.

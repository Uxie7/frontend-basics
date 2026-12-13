# How Browsers Render

## From URL to page
DNS lookup, TCP and TLS setup (QUIC for HTTP/3), HTTP request, response, then rendering.

## Critical rendering path
| Step | Output |
|---|---|
| Parse HTML | DOM |
| Parse CSS | CSSOM |
| Combine | Render tree (visible nodes only) |
| Layout | Size and position |
| Paint | Pixels |
| Composite | Layers assembled on screen |

CSS blocks rendering. A script without `async` or `defer` blocks parsing.

## Reflow vs repaint
Changing size or position triggers **reflow** (layout); changing colour triggers only **repaint**. Reading layout right after writing it forces extra reflows.
```js
// Read everything first, then write
const widths = items.map(el => el.offsetWidth);
items.forEach((el, i) => { el.style.height = `${widths[i]}px`; });
```

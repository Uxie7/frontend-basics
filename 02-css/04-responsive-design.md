# Responsive Design

One layout that adapts to any screen. Requires the viewport meta tag.

## Mobile first
Write the small-screen styles first, then add to them.
```css
.layout { display: grid; gap: 1rem; }
@media (min-width: 768px) {
  .layout { grid-template-columns: 250px 1fr; }
}
```

## Fluid sizing
```css
h1  { font-size: clamp(1.5rem, 4vw, 3rem); } /* min, preferred, max */
img { max-width: 100%; height: auto; }
```

## Container queries
Respond to the size of a parent instead of the viewport.
```css
.wrapper { container-type: inline-size; }
@container (min-width: 400px) {
  .card { display: flex; }
}
```

## User preferences
```css
@media (prefers-color-scheme: dark) { body { background: #111; color: #eee; } }
```

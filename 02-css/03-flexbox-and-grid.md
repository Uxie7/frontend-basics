# Flexbox and Grid

Flexbox lays out in **one dimension**, Grid in **two**.

## Flexbox
```css
.navbar {
  display: flex;
  justify-content: space-between; /* main axis */
  align-items: center;            /* cross axis */
  gap: 1rem;
}
.search { flex: 1; } /* takes the remaining space */
```
`flex: 1` means grow 1, shrink 1, basis 0%. With `flex-direction: column` the axes swap.

## Grid
```css
.books {
  display: grid;
  /* responsive columns without media queries */
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap: 1.5rem;
}
.featured { grid-column: span 2; }
```
`auto-fill` keeps empty tracks; `auto-fit` collapses them so items stretch.

## Centering
```css
.center { display: grid; place-items: center; min-height: 100vh; }
```

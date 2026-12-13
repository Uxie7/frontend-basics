# Positioning

| Value | Behaviour |
|---|---|
| `static` | Default, normal flow |
| `relative` | Offset from its own place, space is kept |
| `absolute` | Removed from flow, placed against nearest positioned ancestor |
| `fixed` | Placed against the viewport |
| `sticky` | Scrolls normally, then sticks at a threshold |

```css
.card  { position: relative; }
.badge { position: absolute; top: 8px; right: 8px; }
.nav   { position: sticky; top: 0; z-index: 10; }
```

## Stacking
`z-index` works on positioned elements and on flex or grid items. It only competes within the same stacking context. `opacity` below 1 and `transform` create a new context, a common cause of "z-index not working".

## display vs visibility
| Rule | Space kept | Clickable |
|---|---|---|
| `display: none` | No | No |
| `visibility: hidden` | Yes | No |
| `opacity: 0` | Yes | Yes |

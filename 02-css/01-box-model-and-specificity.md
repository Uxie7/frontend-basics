# Box Model and Specificity

Every element is a box: **content, padding, border, margin** (inside to outside).

```css
/* width now includes padding and border */
*, *::before, *::after { box-sizing: border-box; }
.card { width: 300px; padding: 16px; border: 1px solid #ddd; margin: 12px; }
```
With the default `content-box`, the card would be 334px wide. Vertical margins of adjacent blocks collapse into the larger one.

## Specificity
| Selector | Weight (id, class, element) |
|---|---|
| `p` | 0,0,1 |
| `.title`, `:hover`, `[type="text"]` | 0,1,0 |
| `#header` | 1,0,0 |
| Inline style | Beats any selector |

Higher weight wins; on a tie, the later rule wins. `!important` overrides normal declarations and is best avoided. `:where()` adds zero specificity.

## Units
| Unit | Relative to |
|---|---|
| `px` | Fixed CSS pixel |
| `em` | Font size of the element (of the parent for `font-size`) |
| `rem` | Root font size |
| `%` | Containing block |
| `vw`, `vh` | Viewport |

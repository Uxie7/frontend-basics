# Accessibility (a11y)

Making pages usable by everyone, including keyboard and screen reader users. WCAG groups this into four principles: Perceivable, Operable, Understandable, Robust.

## Checklist
| Area | Rule |
|---|---|
| Images | Meaningful `alt`; `alt=""` if decorative |
| Forms | Every input has a `label` |
| Keyboard | Everything reachable with Tab, focus visible |
| Headings | Logical order, no skipped levels |
| Contrast | At least 4.5:1 for normal text (AA) |

## ARIA
Use native elements first. ARIA changes what is announced, not how an element behaves.
```html
<!-- Poor: no keyboard support, not announced as a button -->
<div onclick="save()">Save</div>

<!-- Good -->
<button type="button" onclick="save()">Save</button>

<!-- ARIA is useful for icon-only controls and live updates -->
<button aria-label="Close">×</button>
<p aria-live="polite">Review saved</p>
```
`tabindex="0"` adds an element to the tab order, `-1` allows focus only from script, positive values should be avoided.

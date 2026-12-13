# Transitions and Animations

| | Transition | Animation |
|---|---|---|
| Trigger | A state change | Can run on its own |
| Steps | Start and end | Any number of keyframes |

```css
.button { transition: transform 200ms ease; }
.button:hover { transform: translateY(-2px); }

@keyframes fade-in {
  from { opacity: 0; }
  to   { opacity: 1; }
}
.card { animation: fade-in 400ms ease both; }

/* Respect users who prefer less motion */
@media (prefers-reduced-motion: reduce) {
  * { animation: none !important; transition: none !important; }
}
```
Prefer animating `transform` and `opacity`. They usually skip layout and paint, while `width` or `top` force recalculation.

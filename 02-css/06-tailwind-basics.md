# Tailwind CSS Basics

A utility-first framework: style by composing small classes in markup.

```css
/* Tailwind v4 entry file */
@import "tailwindcss";

@theme {
  --color-brand: #7c3f58; /* enables bg-brand, text-brand */
}
```
```html
<article class="rounded-lg border p-4 hover:shadow-md md:flex md:gap-4">
  <h2 class="text-lg font-semibold text-brand">Dune</h2>
</article>
```

| Pros | Cons |
|---|---|
| Fast to build, consistent scale | Long class lists |
| Unused styles are not generated | Class names to learn |

Unprefixed classes apply to all sizes; `md:` applies from that breakpoint up. Write class names in full, since strings built as `"text-" + color` are not detected.

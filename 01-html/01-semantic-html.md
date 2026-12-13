# Semantic HTML

Semantic elements describe what content **means**, not how it looks. Browsers, screen readers and search engines rely on that meaning.

## Document skeleton
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Le Livre</title>
</head>
<body>
  <header><nav>...</nav></header>
  <main>...</main>
  <footer>...</footer>
</body>
</html>
```
Without `<!DOCTYPE html>` the browser falls back to quirks mode, which changes layout behaviour.

## Key elements
| Element | Use it for |
|---|---|
| `header`, `footer` | Intro or closing content of a page or section |
| `nav` | Major navigation links |
| `main` | The primary content, one visible per page |
| `article` | Self-contained content, such as one review |
| `section` | A themed group, usually with a heading |
| `aside` | Related but secondary content |
| `button` vs `a` | Button performs an action, link navigates |

## Block, inline, data attributes
Block elements (`div`, `p`) start on a new line; inline elements (`span`, `a`) flow within text.
`data-*` stores custom values: `<li data-book-id="42">` is read with `li.dataset.bookId`.

## Script loading
| Attribute | Download | Runs |
|---|---|---|
| none | Blocks parsing | Immediately |
| `async` | In parallel | As soon as ready, order not guaranteed |
| `defer` | In parallel | After parsing, in order |

# Forms and Validation

## A well-built form
```html
<form action="/signup" method="post">
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required autocomplete="email">

  <label for="pw">Password</label>
  <input id="pw" name="password" type="password" minlength="8" required>

  <button type="submit">Sign up</button>
</form>
```
Only fields with a `name` are submitted.

## GET vs POST
| | GET | POST |
|---|---|---|
| Data location | URL query string | Request body |
| Bookmarkable | Yes | No |
| Use for | Search, filters | Creating or changing data |

## Built-in validation
`required`, `type`, `minlength`, `maxlength`, `min`, `max`, `pattern`.

## Custom validation
```js
const pw = document.querySelector("#pw");
pw.addEventListener("input", () => {
  // A non-empty message marks the field invalid
  pw.setCustomValidity(/\d/.test(pw.value) ? "" : "Include at least one number");
});
```
Client-side validation is for user experience only. The server must validate again, since requests can bypass the page.

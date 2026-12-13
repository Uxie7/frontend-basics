# DOM and Events

```js
const list = document.querySelector("#list");
const li = document.createElement("li");
li.textContent = userInput;   // safe; innerHTML with user input risks XSS
list.append(li);
```

## Event flow
Capture (down), target, then bubble (up).
- `preventDefault()` stops the browser's default action
- `stopPropagation()` stops further travel

## Delegation
One listener on a parent handles current and future children.
```js
list.addEventListener("click", e => {
  const item = e.target.closest("li");
  if (item) item.classList.toggle("done");
});
```

## Debounce
```js
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}
```
Debounce waits for a pause; throttle runs at most once per interval.

# Closures and `this`

A **closure** is a function that keeps access to variables from where it was defined.
```js
function counter() {
  let count = 0;            // private
  return () => ++count;
}
const next = counter();
next(); next();             // 2
```
Used for private state, debouncing and event handlers.

## `this`
| Call style | `this` |
|---|---|
| `obj.fn()` | `obj` |
| `fn()` | `undefined` in strict mode, else global object |
| `new Fn()` | The new object |
| `call`, `apply`, `bind` | The given value |
| Arrow function | Inherited from the surrounding scope |

```js
const user = {
  name: "Asha",
  later() { setTimeout(() => console.log(this.name), 100); } // "Asha"
};
```

# Scope and Hoisting

| | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function | Block | Block |
| Redeclare | Yes | No | No |
| Reassign | Yes | Yes | No |
| Before declaration | `undefined` | ReferenceError | ReferenceError |

Declarations are processed before code runs (**hoisting**). `let` and `const` stay in the temporal dead zone until their line.

```js
console.log(a); // undefined
var a = 1;
greet();        // works: function declarations are fully hoisted
function greet() {}
```
`const` fixes the binding, not the value: `const list = []; list.push(1);` is valid.

## Equality and falsy values
`===` compares without type conversion; `==` converts first.
Falsy: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.
`??` falls back only on `null` or `undefined`; `||` falls back on any falsy value.

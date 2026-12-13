# Event Loop

JavaScript runs one task at a time on the call stack. The browser handles timers and network, then queues callbacks.

| Queue | Examples | Priority |
|---|---|---|
| Microtasks | Promise callbacks, `queueMicrotask` | Emptied first |
| Tasks | `setTimeout`, events | One per loop turn |

```js
console.log(1);
setTimeout(() => console.log(2), 0);
Promise.resolve().then(() => console.log(3));
console.log(4);
// 1, 4, 3, 2
```
Long synchronous work blocks rendering and input. Split it up or move it to a Web Worker.

# State and Rendering

**State** is data a component remembers. Updating it schedules a re-render.

```jsx
const [count, setCount] = useState(0);
setCount(c => c + 1); // updater form: safe for repeated updates
setCount(c => c + 1); // adds 2 in total
```
Never mutate state; create a new value.
```jsx
setBooks(bs => bs.map(b => (b.id === id ? { ...b, read: true } : b)));
```

## Render cycle
| Phase | What happens |
|---|---|
| Trigger | Initial mount or state update |
| Render | Components are called to compute the UI |
| Commit | Only the differences are applied to the DOM |

A component re-renders when its state, parent or consumed context changes. Compute derived values during render instead of storing them in state.

# Memoization

Reusing a previous result to skip repeated work.

| Tool | Caches |
|---|---|
| `React.memo` | A component, while its props are unchanged |
| `useMemo` | A computed value |
| `useCallback` | A function reference |

```jsx
const sorted = useMemo(
  () => books.toSorted((a, b) => b.rating - a.rating),
  [books]
);
const open = useCallback(id => setSelected(id), []);
const Row = React.memo(BookRow); // declare outside the component
```
Measure with the React Profiler first; memoization has its own cost. The React Compiler, when enabled, applies much of it automatically.

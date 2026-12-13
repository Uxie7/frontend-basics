# Hooks

Call hooks only at the top level of components or custom hooks.

| Hook | Purpose |
|---|---|
| `useState` | Local state |
| `useEffect` | Sync with external systems |
| `useRef` | Value that persists without re-rendering, DOM access |
| `useContext` | Read shared values |
| `useReducer` | Complex state transitions |
| `useMemo`, `useCallback` | Cache a value or function |

```jsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/books/${id}`, { signal: controller.signal })
    .then(r => { if (!r.ok) throw new Error(r.status); return r.json(); })
    .then(setBook)
    .catch(e => { if (e.name !== "AbortError") setError(e); });
  return () => controller.abort(); // cleanup
}, [id]);                          // runs again when id changes
```

## Custom hook
```jsx
function useDebounce(value, delay = 300) {
  const [v, setV] = useState(value);
  useEffect(() => {
    const t = setTimeout(() => setV(value), delay);
    return () => clearTimeout(t);
  }, [value, delay]);
  return v;
}
```

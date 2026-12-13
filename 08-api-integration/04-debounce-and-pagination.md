# Debounce and Pagination

## Debounced search
```tsx
const [q, setQ] = useState("");
const term = useDebounce(q.trim(), 300); // hook from 06-react

const { data } = useQuery({
  queryKey: ["search", term],
  queryFn: ({ signal }) =>
    api<Book[]>(`/books?q=${encodeURIComponent(term)}`, { signal }),
  enabled: term.length > 1,
});
```
The query key and abort signal stop old responses from replacing newer ones.

## Pagination
| Type | How | Trade-off |
|---|---|---|
| Offset | `?page=2&limit=20` | Simple, can skip or repeat items when data changes |
| Cursor | `?after=abc&limit=20` | Stable and fast, no page jumping |

Infinite scroll uses `useInfiniteQuery` with an `IntersectionObserver` on a sentinel element.

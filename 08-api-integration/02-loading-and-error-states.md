# Loading and Error States

Every request view needs four states: **loading, error, empty, success**.

## With TanStack Query
```tsx
const { data, isPending, isError, refetch } = useQuery({
  queryKey: ["books"],
  queryFn: () => api<Book[]>("/books"),
});

if (isPending) return <p>Loading...</p>;
if (isError) return <button onClick={() => refetch()}>Retry</button>;
if (data.length === 0) return <p>No books yet</p>;
return <BookList books={data} />;
```
It also handles caching, retries and duplicate requests. The app must be wrapped in `QueryClientProvider`.

## Optimistic updates
Show the result immediately, then roll back if the request fails. Suits likes and shelf toggles, not payments.

Skeleton screens reduce layout shift better than spinners.

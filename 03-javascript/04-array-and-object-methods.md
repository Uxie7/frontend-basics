# Array and Object Methods

| Method | Returns |
|---|---|
| `map` | New array, same length |
| `filter` | Matching items |
| `reduce` | A single accumulated value |
| `find` | First match or `undefined` |
| `some`, `every` | Boolean |
| `toSorted` | Sorted copy (`sort` mutates) |

```js
const avg = reviews.reduce((sum, r) => sum + r.rating, 0) / (reviews.length || 1);
const top = books.filter(b => b.rating >= 4).map(b => b.title);
```

## Objects, spread, destructuring
```js
const { title, author = "Unknown" } = book;
const updated = { ...book, rating: 5 };     // shallow copy
const deep = structuredClone(book);         // deep copy
Object.entries(book).forEach(([k, v]) => console.log(k, v));
```

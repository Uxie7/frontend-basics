# Components and Props

A component is a function that returns UI. **Props** are its read-only inputs.

```jsx
function BookCard({ title, rating = 0, children }) {
  return (
    <article>
      <h2>{title}</h2>
      <p>{rating} / 5</p>
      {children}
    </article>
  );
}
<BookCard title="Dune" rating={5}><button>Save</button></BookCard>
```

## JSX rules
- Return one root element, or a fragment `<>...</>`
- Use `className` and `htmlFor`
- Component names start with a capital letter
- `{}` embeds expressions

Data flows down through props; children report up through callback props. Prefer composition over inheritance.

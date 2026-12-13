# Routing

A single page app changes views without a full reload. This example uses React Router.

```jsx
import { BrowserRouter, Routes, Route, Link, useParams } from "react-router";

function Book() {
  const { id } = useParams();
  return <h1>Book {id}</h1>;
}

export default function App() {
  return (
    <BrowserRouter>
      <Link to="/books/1">Open book</Link>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/books/:id" element={<Book />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```
`Home` and `NotFound` are your own components. Protected routes check the user and redirect with `<Navigate to="/login" />`; the server must still enforce access.

# Forms and Lists

## Controlled input
State is the source of truth.
```jsx
function ReviewForm({ onAdd }) {
  const [text, setText] = useState("");
  function submit(e) {
    e.preventDefault();
    if (!text.trim()) return;
    onAdd(text.trim());
    setText("");
  }
  return (
    <form onSubmit={submit}>
      <label htmlFor="review">Review</label>
      <textarea id="review" value={text} onChange={e => setText(e.target.value)} />
      <button>Post</button>
    </form>
  );
}
```
An uncontrolled input keeps its value in the DOM and is read with a ref or `FormData`.

## Lists and keys
```jsx
{reviews.length === 0
  ? <p>No reviews yet</p>
  : <ul>{reviews.map(r => <li key={r.id}>{r.text}</li>)}</ul>}
```
Keys identify items across renders. Avoid array indexes when the list can reorder.

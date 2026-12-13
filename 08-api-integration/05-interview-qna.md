# API Integration Interview Q&A

| Question | Answer |
|---|---|
| Does `fetch` reject on 404? | No, check `res.ok` |
| How do you cancel a request? | `AbortController` |
| Where should tokens be stored? | `HttpOnly` cookies are preferred |
| What is a race condition here? | An older response arriving after a newer one |
| Debounce use case? | Search as the user types |
| Offset vs cursor pagination? | Page numbers vs a position marker |
| What is an optimistic update? | Updating the UI before the server confirms |
| What is an interceptor? | Code run on every request or response |

# React Interview Q&A

| Question | Answer |
|---|---|
| What is the virtual DOM? | An in-memory UI description compared between renders |
| Props vs state? | Passed in vs owned by the component |
| Why are keys needed? | To match list items across renders |
| When does an effect run? | After commit, when dependencies change |
| Controlled vs uncontrolled? | Value in state vs in the DOM |
| What is prop drilling? | Passing props through layers that do not use them |
| `useMemo` vs `useCallback`? | Caches a result vs a function |
| What is lifting state up? | Moving it to the closest common parent |
| Why does an effect run twice in development? | Strict Mode tests that cleanup works |

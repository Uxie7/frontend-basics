# State Management

| Need | Choice |
|---|---|
| Used by one component | `useState` |
| Shared by siblings | Lift state to the parent |
| App-wide, changes rarely | Context |
| Complex client state | Zustand or Redux Toolkit |
| Server data | TanStack Query or SWR |

```jsx
const ThemeContext = createContext("light");

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Page />
    </ThemeContext.Provider>
  );
}
const theme = useContext(ThemeContext); // inside any descendant
```
All consumers re-render when the context value changes, so keep contexts focused.

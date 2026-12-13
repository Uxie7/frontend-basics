# Server and Client Components

Components are **server components** by default.

| | Server | Client (`"use client"`) |
|---|---|---|
| State and effects | No | Yes |
| Event handlers | No | Yes |
| Database and secrets | Yes | No |
| Sends component JavaScript | No | Yes |

```tsx
"use client";
import { useState } from "react";

export function LikeButton() {
  const [liked, setLiked] = useState(false);
  return <button onClick={() => setLiked(!liked)}>{liked ? "Liked" : "Like"}</button>;
}
```
Keep client components small and near the leaves. Props passed from server to client must be serializable. Client components are still pre-rendered to HTML, then **hydrated** in the browser.

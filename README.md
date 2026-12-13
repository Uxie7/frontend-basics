# Frontend Basics

A hands-on reference for the core concepts every frontend developer should know: crisp theory, interview questions with concise answers, and working code in HTML, CSS, JavaScript, TypeScript, React and Next.js.

It is not a textbook. Each topic gives enough understanding to explain the idea clearly in an interview and to build it from scratch when asked.

---

## Purpose

| Goal | How this repo helps |
|---|---|
| Explain concepts in interviews | Short, plain-language notes per topic |
| Build UI live | Reference code for common components and patterns |
| Revise quickly | Every folder has a Q&A sheet |
| Learn by building | Topics are ordered so each builds on the last |

---

## Topics at a Glance

| # | Folder | Covers | Priority |
|---|---|---|---|
| 01 | `01-html` | Semantics, forms, accessibility, SEO | Core |
| 02 | `02-css` | Box model, layouts, responsive design | Core |
| 03 | `03-javascript` | Scope, closures, async, DOM, events | Core |
| 04 | `04-browser-and-web` | Rendering, storage, HTTP, CORS | Core |
| 05 | `05-typescript` | Types, interfaces, generics | Often asked |
| 06 | `06-react` | Components, hooks, state, rendering | Core |
| 07 | `07-nextjs` | Routing, rendering strategies, server components | Often asked |
| 08 | `08-api-integration` | Fetching, UI states, auth flows | Core |
| 09 | `09-performance` | Core Web Vitals, lazy loading, memoization | Often asked |
| 10 | `10-testing-and-deployment` | Component tests, builds, hosting | Good to have |

---

## Repository Structure

```
frontend-basics/
├── README.md
│
├── 01-html/
│   ├── 01-semantic-html.md
│   ├── 02-forms-and-validation.md
│   ├── 03-accessibility.md
│   ├── 04-seo-basics.md
│   ├── 05-interview-qna.md
│   └── code/
│
├── 02-css/
│   ├── 01-box-model-and-specificity.md
│   ├── 02-positioning.md
│   ├── 03-flexbox-and-grid.md
│   ├── 04-responsive-design.md
│   ├── 05-animations.md
│   ├── 06-tailwind-basics.md
│   ├── 07-interview-qna.md
│   └── code/
│
├── 03-javascript/
│   ├── 01-scope-and-hoisting.md
│   ├── 02-closures-and-this.md
│   ├── 03-prototypes-and-classes.md
│   ├── 04-array-and-object-methods.md
│   ├── 05-promises-and-async.md
│   ├── 06-event-loop.md
│   ├── 07-dom-and-events.md
│   ├── 08-interview-qna.md
│   └── code/
│
├── 04-browser-and-web/
│   ├── 01-how-browsers-render.md
│   ├── 02-http-for-frontend.md
│   ├── 03-storage-and-cookies.md
│   ├── 04-cors-and-security.md
│   ├── 05-interview-qna.md
│   └── code/
│
├── 05-typescript/
│   ├── 01-types-and-interfaces.md
│   ├── 02-unions-and-narrowing.md
│   ├── 03-generics-and-utility-types.md
│   ├── 04-interview-qna.md
│   └── code/
│
├── 06-react/
│   ├── 01-components-and-props.md
│   ├── 02-state-and-rendering.md
│   ├── 03-hooks.md
│   ├── 04-forms-and-lists.md
│   ├── 05-state-management.md
│   ├── 06-routing.md
│   ├── 07-interview-qna.md
│   └── code/
│
├── 07-nextjs/
│   ├── 01-app-router.md
│   ├── 02-server-and-client-components.md
│   ├── 03-rendering-strategies.md
│   ├── 04-data-fetching-and-caching.md
│   ├── 05-route-handlers.md
│   ├── 06-interview-qna.md
│   └── code/
│
├── 08-api-integration/
│   ├── 01-fetch-and-axios.md
│   ├── 02-loading-and-error-states.md
│   ├── 03-authentication-flows.md
│   ├── 04-debounce-and-pagination.md
│   ├── 05-interview-qna.md
│   └── code/
│
├── 09-performance/
│   ├── 01-core-web-vitals.md
│   ├── 02-code-splitting-and-lazy-loading.md
│   ├── 03-memoization.md
│   ├── 04-interview-qna.md
│   └── code/
│
├── 10-testing-and-deployment/
│   ├── 01-testing-basics.md
│   ├── 02-component-and-e2e-tests.md
│   ├── 03-build-tools.md
│   ├── 04-env-and-hosting.md
│   ├── 05-interview-qna.md
│   └── code/
│
└── lelivre/                 (Le Livre, the book review platform)
```

---

## Folder Template

| Item | Purpose |
|---|---|
| Numbered concept files | Theory in reading order, with small snippets |
| Interview Q&A file | Likely questions with concise answers |
| `code/` | Working examples for the topic |

---

## Suggested Learning Path

| Stage | Folders | Goal |
|---|---|---|
| 1. Foundations | 01, 02 | Build accessible, responsive pages |
| 2. Language | 03, 04 | Understand JavaScript and the browser |
| 3. Framework | 05, 06, 07 | Build typed React and Next.js apps |
| 4. Connect | 08 | Work with real APIs |
| 5. Ship | 09, 10 | Optimize, test and deploy |

---

## Tools Used

| Area | Tools |
|---|---|
| Core | HTML, CSS, JavaScript, TypeScript |
| Frameworks | React, Next.js, Tailwind CSS |
| Build | Vite, npm |
| Testing | Vitest, React Testing Library, Playwright |
| Deployment | Vercel, Netlify, GitHub Actions |

---

## Author

### Vaibhavi Srivastava | [GitHub](https://github.com/archangel2006)

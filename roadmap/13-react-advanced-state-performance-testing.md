[← React Fundamentals](12-react-fundamentals.md) · [← Roadmap index](README.md) · [Next.js & Full-Stack Integration →](14-next-js-full-stack-integration.md)

# 13. React Advanced: State, Performance & Testing

*Phase 3 · Frontend · Topic 13 of 23  ·  **Priority:** High (full stack)*

> **About:** For 1+ year full stack roles, interviewers go past basics: re-render performance, memoization, custom hooks, state management choices, auth on the client and testing.  
> **Focus:** Re-renders, memo, useMemo, useCallback · Custom hooks · Redux / Zustand / TanStack Query · Auth and API handling · Testing, code splitting

### 13.1 When does a React component re-render?

When its state changes, when its parent re-renders, or when a context it uses changes. A parent re-render re-renders all children by default, even if their props didn't change.

### 13.2 What do React.memo, useMemo and useCallback do?

React.memo skips re-rendering a component if its props are shallowly equal. useMemo caches a computed value until its dependencies change. useCallback caches a function so its reference stays the same, which matters when passing it to a memoized child. Use them when you measure a real problem, not everywhere.

### 13.3 What is a custom hook? Example?

A function starting with 'use' that combines other hooks to reuse logic. Examples: useDebounce(value, delay), useAuth() returning the current user and login/logout, or useFetch(url) returning data, loading and error.

### 13.4 How do you choose a state management approach?

Local state with useState for component data. Context for a few global values like auth and theme. A server-state library like TanStack Query for API data, since it handles caching and refetching. A store like Redux Toolkit or Zustand only when complex client state is shared widely.

### 13.5 Server state vs client state?

Server state lives on the backend and you have a cached copy, like a job list; it can go stale and needs refetching. Client state belongs only to the UI, like whether a modal is open. Mixing them in one store causes bugs, which is why tools like TanStack Query exist for server state.

### 13.6 Explain Redux briefly.

One central store holds app state. Components dispatch actions, reducers (pure functions) compute the new state, and components subscribe to the parts they need. Redux Toolkit removes most boilerplate with createSlice and includes RTK Query for data fetching.

### 13.7 How do you handle authentication in a React app?

After login, keep the user in a context or store. Prefer an httpOnly cookie for the token; if using bearer tokens, keep the access token in memory and refresh it via a refresh endpoint. Protect routes with a wrapper that redirects if not logged in, and an HTTP interceptor that refreshes on 401. The server still enforces permissions.

### 13.8 How do you call APIs cleanly from React?

Create one API client, for example axios or fetch with a base URL, that adds auth headers, handles errors and token refresh in interceptors. Wrap endpoints in typed functions, ideally sharing types with the NestJS backend, and use them through TanStack Query hooks.

### 13.9 What is code splitting and lazy loading?

Splitting the JavaScript bundle so users only download code for what they view. React.lazy with Suspense loads a component on demand, like an admin page or a heavy chart. Next.js splits by route automatically.

### 13.10 How do you find and fix React performance problems?

Measure with the React DevTools Profiler to see what re-renders and how long it takes. Common fixes: move state down closer to where it's used, memoize expensive children, avoid creating new objects in props each render, virtualize long lists with react-window, and code-split heavy parts.

### 13.11 What are error boundaries?

Components that catch rendering errors in their child tree and show a fallback UI instead of crashing the whole app. They don't catch errors in event handlers or async code; handle those with try/catch.

### 13.12 How do you test React components?

With React Testing Library and Jest or Vitest. Render the component, interact like a user (click, type) and assert on what the user sees, not internal state. Mock API calls, for example with MSW. Use Playwright or Cypress for end-to-end flows.

### 13.13 What is a portal?

createPortal renders children into a different DOM node, like document.body, while keeping them in the React tree. It's used for modals, tooltips and dropdowns so they aren't clipped by parent overflow.

### 13.14 What is useReducer and when do you use it?

An alternative to useState for complex state with several related values or many update types. You dispatch actions to a reducer function. It's good for multi-step forms or anything where the next state depends on the action type.

### 13.15 What are higher-order components and render props?

Older patterns for reusing logic: an HOC is a function that takes a component and returns an enhanced one; render props pass a function as a prop that returns UI. Custom hooks replaced most of these uses.

### 13.16 How would you show real-time updates in the UI?

Use WebSockets or Server-Sent Events for live data, or polling for simple cases. On mobile, push notifications, like the FCM flow I built for our React Native app. On the client, update the cached query data when an event arrives.

### 13.17 How would you stream an LLM response into a React UI?

The backend streams tokens with Server-Sent Events or a streaming HTTP response. The frontend reads the stream with fetch and a reader, appends chunks to state as they arrive, and shows a typing indicator and a stop button using AbortController. This makes AI answers feel instant.

### 13.18 What is optimistic UI?

Updating the UI immediately as if the request succeeded, then rolling back if the server returns an error. It makes actions like liking or toggling feel instant. TanStack Query supports it with onMutate and rollback on error.

### 13.19 What's new in recent React versions?

React 18 added concurrent rendering, automatic batching, useTransition and Suspense for data. React 19 added Actions for forms, useOptimistic, useActionState, the use hook, and stable Server Components support in frameworks like Next.js.

### 13.20 How is React Native different from React?

Same component model and hooks, but instead of HTML it renders native mobile components like View and Text, styled with JavaScript objects and flexbox. You deal with mobile concerns like navigation, permissions, secure storage and push notifications, which I worked on for our app's notification flows.

---

[← React Fundamentals](12-react-fundamentals.md) · [← Roadmap index](README.md) · [Next.js & Full-Stack Integration →](14-next-js-full-stack-integration.md)

[← HTML, CSS & Browser Basics](11-html-css-browser-basics.md) · [← Roadmap index](README.md) · [React Advanced: State, Performance & Testing →](13-react-advanced-state-performance-testing.md)

# 12. React Fundamentals

*Phase 3 · Frontend · Topic 12 of 23  ·  **Priority:** Must know (full stack)*

> **About:** React is the most asked frontend topic. Expect components, props vs state, the virtual DOM, keys, and core hooks, often with a small live coding task like a todo list or search filter.  
> **Focus:** Components, JSX, props, state · Virtual DOM and reconciliation · useState and useEffect · Lists, keys, forms · Lifting state, composition

### 12.1 What is React and why use it?

React is a JavaScript library for building UIs from reusable components. You describe what the UI should look like for a given state, and React updates the DOM efficiently when state changes. It has a huge ecosystem and works for web with React and mobile with React Native.

### 12.2 What is JSX?

A syntax that looks like HTML inside JavaScript. It compiles to function calls like React.createElement or the new JSX runtime. You can embed expressions with curly braces, and use className instead of class.

### 12.3 Props vs state?

Props are inputs passed from a parent; the component can't change them. State is data the component owns and can change, and changing it re-renders the component. Data flows down through props, and events flow up through callback props.

### 12.4 What is the virtual DOM and reconciliation?

React keeps a lightweight copy of the UI in memory. When state changes, it renders a new virtual tree, compares it with the previous one (diffing), and applies only the necessary changes to the real DOM. This process is called reconciliation.

### 12.5 Why are keys important in lists?

Keys tell React which item is which between renders, so it can reuse, move or remove the right elements. Use a stable unique ID. Using the array index breaks when items are reordered or removed, causing wrong state or input values to stick to the wrong row.

### 12.6 How does useState work?

const [value, setValue] = useState(initial) gives a state value and a setter. Calling the setter schedules a re-render with the new value. Updates are batched, so if the new value depends on the old one, use the function form: setCount(c => c + 1).

### 12.7 Explain useEffect and its dependency array.

useEffect runs side effects after render, like fetching data, subscriptions or timers. With no array it runs after every render; with [] it runs once after mount; with [a, b] it runs when a or b change. Returning a function cleans up before the next run or on unmount.

### 12.8 Why might useEffect run twice in development?

In React 18+ Strict Mode, React mounts, unmounts and remounts components in development to expose missing cleanup. It doesn't happen in production. The fix is to write effects with proper cleanup, not to remove Strict Mode.

### 12.9 How do you fetch data in a React component?

In simple cases, useEffect with loading, error and data state, and an AbortController to cancel on unmount. In real apps I prefer a library like TanStack Query, which handles caching, retries, loading states and refetching, or server-side fetching in Next.js.

### 12.10 Controlled vs uncontrolled components?

A controlled input gets its value from React state and updates it with onChange, so React is the source of truth; good for validation and dynamic forms. An uncontrolled input keeps its own value in the DOM and you read it with a ref. Libraries like React Hook Form use uncontrolled inputs for performance.

### 12.11 What is lifting state up?

When two sibling components need the same data, move the state to their closest common parent and pass it down as props, with callbacks to change it. It keeps a single source of truth.

### 12.12 What is prop drilling and how do you avoid it?

Passing props through many layers that don't use them just to reach a deep child. Avoid it with the Context API for app-wide data like the current user or theme, component composition (passing children), or a state library.

### 12.13 What is the Context API?

It lets you provide a value at the top of a tree and read it anywhere below with useContext, without passing props. It's good for auth user, theme or language. Every consumer re-renders when the value changes, so don't put fast-changing data in one big context.

### 12.14 What is conditional rendering?

Showing different UI based on state, using if statements, the ternary operator, or && for show-or-nothing. Careful with && and numbers: {count && &lt;List/>} renders 0 when count is 0, so use count > 0.

### 12.15 Functional vs class components?

Class components use lifecycle methods and this.state. Functional components with hooks are simpler, reuse logic more easily through custom hooks, and are the modern standard. I write functional components.

### 12.16 What are the rules of hooks?

Only call hooks at the top level of a component or custom hook, never inside loops, conditions or nested functions, and only from React functions. React relies on the call order to match hooks with their state.

### 12.17 What is useRef used for?

To hold a mutable value that persists across renders without causing re-renders, like a timer ID or previous value, and to access DOM elements directly, like focusing an input.

### 12.18 How do you handle forms and validation in React?

For small forms, controlled inputs and simple validation. For bigger forms, React Hook Form with a schema validator like Zod, so the same rules can match the backend DTO validation. Always validate on the server too.

### 12.19 What is component composition?

Building components by combining smaller ones and passing children or elements as props, like a Modal or Card that wraps any content. It's React's preferred way to reuse UI instead of inheritance.

### 12.20 Live coding: build a search filter over a list.

Keep the search text in useState, bind it to a controlled input, and compute the filtered list during render with items.filter(i => i.name.toLowerCase().includes(query.toLowerCase())). Don't store the filtered list in state; derive it. For a large list or API search, add debouncing.

> [!TIP]
> Practise building a todo list, a search filter and a fetch-with-loading component in under 15 minutes each.

---

[← HTML, CSS & Browser Basics](11-html-css-browser-basics.md) · [← Roadmap index](README.md) · [React Advanced: State, Performance & Testing →](13-react-advanced-state-performance-testing.md)

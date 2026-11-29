[← Roadmap index](README.md) · [TypeScript →](02-typescript.md)

# 1. JavaScript Core

*Phase 1 · Foundations · Topic 1 of 23  ·  **Priority:** Must know*

> **About:** Every Node/NestJS interview starts here. Expect closures, this, async and event-loop output questions in the first 15 minutes.  
> **Focus:** Scope, hoisting, closures · this and arrow functions · Promises and async/await · Event loop output questions · Array methods, copying objects

### 1.1 What is the difference between var, let and const?

var is function-scoped and hoisted with the value undefined, so you can use it before declaring it. let and const are block-scoped and sit in the 'temporal dead zone' until declared, so early access throws. const cannot be reassigned, but an object declared with const can still be mutated.

> [!TIP]
> 'Can you change a property of a const object?' Yes, const locks the binding, not the value. Use Object.freeze for shallow immutability.

### 1.2 What is hoisting?

Before code runs, JavaScript moves declarations to the top of their scope. Function declarations are hoisted fully, so you can call them early. var is hoisted as undefined. let, const and class are hoisted but not initialized, so accessing them early throws a ReferenceError.

### 1.3 What is a closure? Give a real use.

A closure is a function that remembers variables from the scope where it was created, even after that scope has finished. I use it for things like a rate-limit counter or a memoize helper: the inner function keeps access to a private cache without exposing it globally.

> [!TIP]
> Classic trap: a for loop with var and setTimeout prints the final value every time. Using let fixes it because each iteration gets a new binding.

### 1.4 Explain == vs ===.

=== checks value and type with no conversion. == converts types first, which gives surprises like '0' == 0 being true. I always use ===, except value == null, which is a short way to check for both null and undefined.

### 1.5 How does 'this' work in JavaScript?

'this' depends on how a function is called. In a method call obj.fn(), this is obj. In a plain call it is undefined in strict mode. With new, it is the new object. call, apply and bind set it explicitly. Arrow functions don't have their own this; they take it from the surrounding scope.

### 1.6 Arrow functions vs regular functions?

Arrow functions are shorter, have no own this, arguments or prototype, and can't be used with new. They're great for callbacks because they keep the outer this. I avoid them as object methods when I need this to point to the object.

### 1.7 What is the event loop?

JavaScript runs on one thread with a call stack. Async work like timers and I/O is handed off, and when it finishes its callback is queued. The event loop takes callbacks from the queues and runs them when the stack is empty. Microtasks (promise callbacks) always run before the next macrotask (setTimeout).

> [!TIP]
> Likely follow-up: predict the output of console.log, setTimeout 0 and Promise.then. Answer: sync logs, then promise, then timeout.

### 1.8 Microtasks vs macrotasks?

Microtasks are promise callbacks, queueMicrotask and, in Node, process.nextTick (which runs even before them). Macrotasks are setTimeout, setInterval, I/O callbacks and setImmediate. After every macrotask, the engine drains the whole microtask queue before moving on.

### 1.9 What is a Promise and what are its states?

A Promise represents a value that will be available later. It is pending, then either fulfilled or rejected, and once settled it never changes. You consume it with then/catch/finally or with await.

### 1.10 Promise.all vs allSettled vs race vs any?

all waits for every promise and fails fast on the first rejection. allSettled waits for all and gives every result, success or failure. race settles with the first promise to settle. any resolves with the first success and only fails if all fail. I used allSettled when sending batch notifications so one failure doesn't hide the others.

### 1.11 How do you handle errors with async/await?

Wrap awaits in try/catch, or let the error bubble up to a central handler; in NestJS, exception filters do that. A common bug is forgetting to await, so the error becomes an unhandled rejection. For independent calls, I run them in parallel with Promise.all instead of awaiting one by one.

### 1.12 What is the difference between shallow and deep copy?

A shallow copy, like spread or Object.assign, copies only the top level, so nested objects are still shared. A deep copy duplicates everything. Today I use structuredClone for deep copies; JSON.parse(JSON.stringify()) works but loses dates, undefined and functions.

### 1.13 Explain map, filter and reduce.

map transforms each item and returns a new array of the same length. filter keeps items that pass a test. reduce folds the array into one value, like a sum or a grouped object. None of them mutate the original array.

### 1.14 What is prototypal inheritance?

Every object has a hidden link to a prototype object. If a property isn't found on the object, JS looks up the prototype chain. Classes in JS are mostly syntax sugar over this mechanism.

### 1.15 What are debounce and throttle?

Debounce waits until calls stop for a set time, then runs once, like search-as-you-type. Throttle runs at most once per interval, like a scroll handler. Both are built with closures and timers.

### 1.16 What is the difference between null and undefined?

undefined means a value was never assigned. null is an explicit 'no value' set by the developer. typeof null returns 'object', which is a historic bug in the language.

### 1.17 What are truthy and falsy values?

Falsy values are false, 0, -0, 0n, empty string, null, undefined and NaN. Everything else is truthy, including empty arrays and empty objects. That's why I use ?? instead of || when 0 or an empty string is a valid value.

### 1.18 What do optional chaining and nullish coalescing do?

Optional chaining (a?.b?.c) stops and returns undefined if something in the chain is null or undefined, instead of throwing. Nullish coalescing (x ?? y) uses y only when x is null or undefined, unlike || which also replaces 0 and empty string.

### 1.19 What are ES modules vs CommonJS?

CommonJS uses require and module.exports and loads synchronously; it's Node's original system. ES modules use import/export, are static so tools can tree-shake them, and support top-level await. NestJS projects usually compile TypeScript to CommonJS.

### 1.20 How would you explain a memory leak in JavaScript?

A leak happens when objects stay reachable so the garbage collector can't free them. Common causes are growing global caches with no limit, event listeners never removed, timers not cleared, and closures holding big objects. In production I'd watch heap usage over time and add TTL or a max size to any in-memory cache.

---

[← Roadmap index](README.md) · [TypeScript →](02-typescript.md)

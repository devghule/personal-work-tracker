[← JavaScript Core](01-javascript-core.md) · [← Roadmap index](README.md) · [OOP, SOLID & CS Fundamentals →](03-oop-solid-cs-fundamentals.md)

# 2. TypeScript

*Phase 1 · Foundations · Topic 2 of 23  ·  **Priority:** Must know*

> **About:** Your whole production stack is TypeScript. Interviewers check that you use types to design, not just to silence errors.  
> **Focus:** interface vs type · Generics · Union, narrowing, unknown vs any · Utility types · Decorators (NestJS link)

### 2.1 Why use TypeScript over JavaScript?

It catches type errors at compile time, gives better autocomplete and makes refactoring safe. On a codebase with 79 endpoints and 22 models, like ReportPilot, types let me change a model and see every place that breaks before running anything. It compiles to plain JavaScript, so runtime is the same.

### 2.2 interface vs type?

Both describe object shapes. Interfaces can be extended and merged (declaration merging), so they suit public object contracts. Type aliases can also express unions, intersections, tuples and mapped types. My rule: interface for object shapes, type for unions and complex compositions.

### 2.3 any vs unknown vs never?

any turns off type checking, so it's a hole in safety. unknown means 'could be anything, but you must check before use', so it's the safe choice for things like parsed JSON or LLM output. never means a value that can't exist, used for exhaustive checks and functions that always throw.

### 2.4 What are generics? Example?

Generics let you write code that works with many types while keeping type safety. For example, a function paginate&lt;T>(items: T[]): Page&lt;T> returns a page of whatever type you pass. Repositories and API response wrappers like ApiResponse&lt;T> are common real uses.

### 2.5 What is type narrowing?

Narrowing is how TypeScript refines a broad type to a specific one inside a branch. You narrow with typeof, instanceof, the in operator, equality checks or a discriminant field. After the check, TypeScript knows the exact type in that block.

### 2.6 What is a discriminated union?

It's a union of object types that share a literal field, like type: 'success' or type: 'error'. Switching on that field narrows to the right shape. I use it for results like { ok: true, data } | { ok: false, error }, which forces callers to handle both cases.

### 2.7 Name some utility types you use.

Partial makes all fields optional (good for update DTOs), Required does the opposite, Pick and Omit select or drop fields, Record&lt;K, V> builds a key-value map, and ReturnType gets a function's return type. NestJS also has PartialType for DTOs.

### 2.8 What is a type guard?

A function that returns a boolean typed as 'x is SomeType', so TypeScript narrows the type when it returns true. I'd write one to check that an unknown value coming from an external API actually has the fields I need.

### 2.9 Does TypeScript validate data at runtime?

No. Types are erased after compilation, so data from requests, databases or LLMs is not checked. That's why I use class-validator DTOs in NestJS or Zod/Pydantic schemas to validate at the boundary. In my agent project, malformed LLM output fails closed because of runtime schema validation, not TypeScript.

> [!TIP]
> This is a very common follow-up. Saying 'types are erased at runtime' shows real understanding.

### 2.10 What does strict mode enable?

strict turns on checks like strictNullChecks, noImplicitAny and strict function types. strictNullChecks is the big one: null and undefined become separate types, so you must handle them explicitly. It prevents the classic 'cannot read property of undefined' bugs.

### 2.11 What are decorators?

Decorators are functions that attach behaviour or metadata to classes, methods, properties or parameters using @ syntax. NestJS is built on them: @Controller, @Get, @Injectable, @Body. Under the hood they store metadata that Nest reads to wire routes and dependency injection.

### 2.12 What is the difference between readonly and const?

const applies to variables. readonly applies to properties of a class or type, so the property can't be reassigned after creation. Both are shallow: nested objects can still change unless you make them readonly too.

### 2.13 What are enums, and do you prefer them?

Enums are named sets of constants. Numeric enums generate extra runtime code and allow odd values, so many teams prefer string literal unions like 'ACTIVE' | 'INACTIVE' or an 'as const' object. I use string enums or unions depending on the codebase convention, and Prisma enums for database fields.

### 2.14 What does 'as const' do?

It makes a literal as narrow and readonly as possible. An array ['a','b'] becomes readonly ['a','b'] instead of string[]. It's handy for deriving a union type from a list of constants.

### 2.15 What is keyof and typeof in types?

keyof T gives a union of T's property names. typeof value, used in a type position, gives the type of an existing variable. Together, keyof typeof config gives the union of a config object's keys.

### 2.16 What are mapped and conditional types?

Mapped types build a new type by looping over keys, like { [K in keyof T]?: T[K] }, which is how Partial works. Conditional types pick a type based on a condition, like T extends string ? 'text' : 'other'. I mostly consume them through built-in utility types.

### 2.17 How do you type an async function?

Its return type is Promise&lt;T>, where T is what you resolve with. For example async getUser(id: string): Promise&lt;User | null>. Explicit return types on public service methods catch mistakes early.

### 2.18 What is declaration merging?

When two interfaces with the same name are declared, TypeScript merges them. It's used to extend library types, like adding a user property to Express's Request interface after JWT authentication.

### 2.19 What is structural typing?

TypeScript compares types by their shape, not their name. If an object has all the required properties, it fits the type, even if it was never declared as that type. That's different from Java or C#, which are nominal.

### 2.20 How do you share types between a NestJS backend and React frontend?

Options are a shared package in a monorepo, generating types from an OpenAPI spec, or using Prisma-generated types on the backend and exposing DTO types. Generation from OpenAPI keeps both sides in sync automatically.

---

[← JavaScript Core](01-javascript-core.md) · [← Roadmap index](README.md) · [OOP, SOLID & CS Fundamentals →](03-oop-solid-cs-fundamentals.md)

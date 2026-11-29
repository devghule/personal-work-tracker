[← React Advanced: State, Performance & Testing](13-react-advanced-state-performance-testing.md) · [← Roadmap index](README.md) · [Redis & Caching →](15-redis-caching.md)

# 14. Next.js & Full-Stack Integration

*Phase 3 · Frontend · Topic 14 of 23  ·  **Priority:** High (full stack)*

> **About:** Full stack roles want to know you can connect a frontend to a backend end to end: rendering strategies, routing, auth across both sides, CORS, deployments and type sharing.  
> **Focus:** CSR vs SSR vs SSG vs ISR · App Router, Server Components · Data fetching and caching · Auth across frontend and backend · Deploying a full-stack app

### 14.1 What is Next.js and why use it over plain React?

Next.js is a React framework that adds file-based routing, server-side rendering, static generation, API routes, image and font optimization, and built-in code splitting. It gives better SEO and faster first load than a client-only React app.

### 14.2 CSR vs SSR vs SSG vs ISR?

CSR renders in the browser after loading JavaScript; good for dashboards behind login. SSR renders HTML on the server per request; good for personalized or fresh SEO pages. SSG builds HTML at build time; fastest, for marketing pages and blogs. ISR is static but regenerates in the background after a set time.

### 14.3 Which rendering would you use for a company website vs a student dashboard?

A company website like onekampas.com: static generation for speed and SEO. A logged-in student dashboard: client rendering or server rendering with user data, since SEO doesn't matter and data is personal and changes often.

### 14.4 What are React Server Components?

Components that run only on the server. They can fetch data directly and send rendered output without shipping their JavaScript to the browser, so bundles are smaller. Client Components, marked with 'use client', are needed for state, effects and event handlers.

### 14.5 App Router vs Pages Router?

The Pages Router uses the pages folder with getServerSideProps and getStaticProps. The App Router uses the app folder with layouts, Server Components by default, nested routing, loading and error files, and server actions. New projects use the App Router.

### 14.6 How does routing work in the Next.js App Router?

Folders define routes and page.tsx makes a route public. Dynamic segments use brackets, like app/jobs/[id]/page.tsx. layout.tsx wraps child routes and keeps state between navigations. loading.tsx and error.tsx handle loading and error states.

### 14.7 What is hydration, and what is a hydration error?

Hydration is when React attaches event handlers to server-rendered HTML in the browser. A hydration error happens when the server HTML and the first client render differ, like using Date.now(), window or random values during render. Fix by moving browser-only code into useEffect or using consistent data.

### 14.8 What are Next.js API routes or route handlers?

Server endpoints inside the Next.js app, under app/api. They're fine for small backends or a backend-for-frontend layer. For a large system with queues, scheduled jobs and many modules, I prefer a separate NestJS backend, like I did with ReportPilot.

### 14.9 What is middleware in Next.js?

Code that runs before a request is completed, at the edge. It's used for redirects, auth checks before rendering protected pages, locale detection and A/B tests. Keep it light, since it runs on every matching request.

### 14.10 How do you handle auth between a Next.js or React frontend and a NestJS backend?

The backend issues tokens after login. For browsers, I prefer an httpOnly, Secure, SameSite cookie, so JavaScript can't steal it. The frontend sends requests with credentials, the Nest guard validates the token, and refresh happens on 401. If frontend and backend are on different domains, configure CORS with credentials and the allowed origin.

### 14.11 Why do you get a CORS error and how do you fix it?

The browser blocks calls from your frontend origin to an API on a different origin unless the API responds with the right headers. Fix it on the backend: in NestJS, app.enableCors with the specific frontend origin and credentials: true if using cookies. Avoid '*' with credentials. A proxy in development also works.

### 14.12 How does data fetching and caching work in the App Router?

Server Components can await fetch directly. Next.js can cache fetch results, and you control freshness with revalidate times or by tagging and calling revalidateTag or revalidatePath after a mutation. For dynamic, per-user data, opt out of caching.

### 14.13 What are server actions?

Functions marked 'use server' that run on the server and can be called directly from forms or client components, without writing an API route. Good for simple mutations. You must still validate input and check auth inside them.

### 14.14 How do you share types between frontend and backend?

In a monorepo with a shared types package, or by generating a typed client from the NestJS OpenAPI spec. Shared validation schemas like Zod can also be used on both sides. It catches contract mismatches at compile time.

### 14.15 How do you handle environment variables in Next.js?

Server-only variables stay private. Variables prefixed with NEXT_PUBLIC_ are embedded into the browser bundle, so never put secrets there. API keys for LLMs or OAuth secrets must stay on the server.

### 14.16 How would you deploy a full-stack app like ReportPilot?

Frontend on Vercel or as a static or Node build behind a CDN. Backend as a Docker container on a cloud service with managed PostgreSQL and Redis. GitHub Actions runs tests and builds on every push and deploys on merge. Use health checks, environment-based config and migrations as a deploy step.

### 14.17 How do you improve SEO in Next.js?

Use server or static rendering so content is in the HTML, set titles and meta descriptions with the Metadata API, use semantic HTML, add a sitemap and robots.txt, optimize images and Core Web Vitals, and add Open Graph tags for link previews.

### 14.18 Monorepo vs separate repos for frontend and backend?

A monorepo, with tools like Turborepo or Nx, makes sharing types and changing both sides in one PR easy. Separate repos give independent deploys and permissions. For a small team building one product, a monorepo is usually more productive.

### 14.19 How do you handle errors and loading states across the stack?

Backend returns a consistent error shape with a code and message. The frontend API client maps those to user-friendly messages, shows field errors for validation, and retries or shows a fallback for network errors. Use skeleton loaders, error boundaries, and error.tsx in Next.js.

### 14.20 Walk me through a feature end to end, frontend to database.

Example, a student applying to a job: React form with validation calls POST /applications with the auth cookie. A Nest guard checks the user and tenant, a DTO validates input, the service checks eligibility and writes to the database with a unique constraint against duplicates, then publishes an event to RabbitMQ for notifications. The frontend updates the job list optimistically or refetches.

> [!TIP]
> Full stack interviewers love this question. Practise it with one feature from your own work.

---

[← React Advanced: State, Performance & Testing](13-react-advanced-state-performance-testing.md) · [← Roadmap index](README.md) · [Redis & Caching →](15-redis-caching.md)

[← Python, FastAPI & ML Basics](21-python-fastapi-ml-basics.md) · [← Roadmap index](README.md) · [Behavioral & HR →](23-behavioral-hr.md)

# 22. Resume & Project Deep-Dive

*Phase 6 · Your Story · Topic 22 of 23  ·  **Priority:** Must know (asked in every round)*

> **About:** Most of your interview time will be spent on your own work. Every number on your resume (45%→80%, 30%, 40%, 750 runs) needs a clear how and how-measured, and as a full stack candidate you should be ready to walk through both the UI and the backend of each project.  
> **Focus:** 60-second introduction · One architecture diagram per project · How each metric was measured · Your exact role vs team's · What you'd do differently

### 22.1 Tell me about yourself.

I'm a full stack engineer with about a year of experience, strongest on the backend. At OneKampas I worked on a multi-tenant SaaS platform with NestJS, MongoDB, PostgreSQL, Redis and RabbitMQ: I owned an AI support assistant with RAG, built a prompt-injection defense, cut LLM costs with caching and routing, and built notification flows for our React Native app. On the frontend I built and launched the company website and React frontends for my projects. On my own I built ReportPilot, a Meta Ads to Google Sheets automation with a NestJS backend and React frontend, and a reliability layer for LLM agents. I'm looking for a full stack role where I can own features from UI to database.

> [!TIP]
> Keep it under 90 seconds. Practise until it sounds natural, not memorized.

### 22.2 What was OneKampas and what did you own?

OneKampas is a multi-tenant campus placement platform connecting students, institutions and recruiters, piloted with about 150 students in internal testing. I owned the AI support assistant end to end, the prompt-injection defense and cost controls, the RabbitMQ notification pipeline, Redis caching on hot APIs, and I led the AI-assisted coding assessments on Judge0.

### 22.3 Your RAG assistant: what was the problem?

Students and staff kept asking the same questions about the placement process, assessments and the app. Support was manual and slow. The assistant answers from the institution's own knowledge base, which is over 300 chunks, scoped per tenant, with costs kept under control.

### 22.4 How exactly did you measure '45% to 80% answer relevance'?

I built an internal test set of representative questions with expected answers, and scored whether each answer was relevant and correct. The baseline with simple semantic retrieval scored around 45%; after hybrid retrieval, intent routing and context filtering, it reached about 80% on the same set.

> [!TIP]
> Fill in your real details: number of questions and who or what scored them. Never guess in an interview.

### 22.5 What was the hardest bug or challenge in the RAG project?

A good answer structure: semantic search kept missing questions with exact terms like specific codes or names, so the right chunk wasn't retrieved and the model answered vaguely. I diagnosed it by checking retrieval results separately from the final answer, then added lexical search and merged scores. Pick your real example and tell it as situation, what you found, what you did, result.

### 22.6 Was this in production with real users?

Be precise: the platform was piloted with about 150 students in internal testing, and the numbers come from internal test sets and testing runs. Being exact here builds trust; interviewers respect honesty much more than inflated claims.

### 22.7 Walk me through ReportPilot.

It's a Google Sheets add-on for marketers. Users connect Meta Ads with OAuth, choose metrics, and the backend imports data on a schedule into their sheet, then generates AI insights, formulas and column suggestions with OpenAI or Gemini. The backend is NestJS with PostgreSQL and Prisma: 21 modules, 79 endpoints, 22 models, 130 tests, CI on GitHub Actions, health checks, metrics and audit logging.

### 22.8 Why did you need a timezone-aware scheduler?

Users want reports at, say, 9 AM their time, not server time. I stored each schedule's timezone, calculated the next run in UTC, and handled daylight saving changes by using a proper timezone library. Failed runs retried with backoff, and a heartbeat showed the scheduler was alive.

### 22.9 Why both OpenAI and Gemini in ReportPilot?

For flexibility and resilience: different models suit different tasks and costs, and if one provider is down or rate-limited, the other can serve. A common interface keeps the rest of the code provider-agnostic.

### 22.10 Why 10 AI requests per minute and 120 globally?

AI calls are slow and cost money, so they get a tighter limit to stop abuse and runaway costs. Normal API calls are cheap, so they get a higher general limit. Tiered limits protect both cost and availability.

### 22.11 Explain the Agent Recovery Platform in one minute.

LLM agents call tools over unreliable networks. If a write succeeds but the response is lost, a naive agent retries and duplicates the write. I built a layer where the LLM only proposes the next step and a deterministic policy decides, verifying real state before retrying non-idempotent writes. In 750 benchmark runs, the constrained strategy had zero unsafe duplicates, backed by 580+ tests on real PostgreSQL.

### 22.12 Why did you build the Agent Recovery Platform?

While working with LLM features, I saw that model confidence is not the same as correctness. As agents take real actions, the failures that matter are things like duplicate payments or writes. I wanted to show how to make agents safe with classic backend ideas: idempotency, verification and audit trails.

### 22.13 How did you get the ~30% fewer LLM calls?

By checking cheaper paths first: FAQ matching for very common questions and a Redis cache for repeated questions per tenant. I tracked how many requests were answered without calling the LLM compared to the total.

### 22.14 What did 'consolidated multiple Student Employability Index implementations' mean?

The same score was calculated in several places with slightly different logic, so different screens could show different numbers. I merged them into one tested service that every feature calls, so the score is consistent and changes happen in one place.

### 22.15 What did you do as a trainee, and walk me through the company website you launched.

As a trainee I built REST APIs in NestJS and MongoDB, including JWT authentication and push-notification flows for our React Native app, and I owned the company website. For the website, explain your real stack, how you turned designs into reusable responsive components, how you handled performance and SEO (static rendering, optimized images, meta tags), how you tested across devices, and how it was deployed and launched as the production site.

> [!TIP]
> Fill in your actual framework, hosting and any numbers like page speed scores before interviews.

### 22.16 What was your role in the team, and who did you work with?

Answer with your real setup: team size, who you reported to, and how you worked with frontend, mobile and product. Make clear what you personally owned versus what the team did. Use 'I' for your work and 'we' for team work.

### 22.17 If you rebuilt the RAG assistant, what would you change?

I'd set up the evaluation set and automated scoring from day one, add a reranker, track quality and cost per tenant on a dashboard, and add the injection test suite to CI so every prompt change is checked.

### 22.18 What are you most proud of technically?

Pick one and explain why. For example the prompt-injection defense, because it needed both security thinking and backend design, and tenant-scoped retrieval meant even a successful injection couldn't leak another institution's data.

### 22.19 Which part of your resume are you least confident about?

Answer honestly and positively: name an area you've used less, like Kubernetes or large-scale production traffic, and how you're learning it. Then review that area before interviews so the gap is small.

### 22.20 Why should we hire you?

I can build features end to end, from a React or Next.js UI to a NestJS API with real databases, caching and queues, and I've shipped LLM features with attention to security, cost and correctness, which is rare at my level. I measure what I build and I'm careful about failure cases. I'm ready to take ownership quickly.

---

[← Python, FastAPI & ML Basics](21-python-fastapi-ml-basics.md) · [← Roadmap index](README.md) · [Behavioral & HR →](23-behavioral-hr.md)

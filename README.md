# Rinshad P R

**Full-Stack Developer | Implementation Engineer**

Calicut, Kerala, India

[Portfolio](https://portfolio-rinshad.vercel.app/) · [LinkedIn](https://linkedin.com/in/rinshadpr477-cell) · [Email](mailto:rinshadpr477@gmail.com)

---

## About

Full-stack developer with 1+ year of experience building production software: ERP platforms for business clients, and real-time AI voice and bulk messaging systems for banking and logistics clients.

I work across React / Next.js frontends and NestJS / Node.js backends with PostgreSQL and MySQL, and I take features from schema design through to Docker and AWS deployment.

**What I focus on**

- **Business workflows:** accounting, payroll, HR, inventory, purchasing, and role-based access in multi-branch ERP systems
- **Real-time and queue-based systems:** voice streaming, background jobs, idempotent retries
- **Backend performance:** API response times, query efficiency, and removing N+1 problems
- **Reliable delivery:** automated tests, CI/CD, and maintainable code

---

## Tech Stack

| Area | Tools |
|---|---|
| **Languages** | TypeScript, JavaScript (ES6+), Python |
| **Frontend** | React.js, Next.js, Redux, React Hook Form, Zod, Tailwind CSS |
| **Backend** | Node.js, NestJS, Express.js, REST APIs, WebSocket, JWT, RBAC |
| **Databases** | PostgreSQL, MySQL, MongoDB, Prisma ORM |
| **Real-Time and Integrations** | Twilio Media Streams, Gemini Live API, Redis, BullMQ, Razorpay |
| **DevOps and Testing** | Docker, AWS EC2, NGINX, GitHub Actions, Jest |

---

## Experience

### Full Stack Developer, Matamix International Pvt Ltd
*Kozhikode · Oct 2026 to Present*

- Full-stack development across the company's ERP products (DOSO organisation, spa, laundry, and gym ERPs) using React, Next.js, TypeScript, NestJS, Prisma ORM, and MySQL
- Improve backend performance by reducing redundant queries, removing N+1 problems, and implementing efficient data fetching
- Build scalable REST APIs, write automated tests, and debug performance bottlenecks

### React Frontend Developer (Full-Stack Contributions), AIKING Software Solutions
*Sep 2025 to Oct 2026*

- Worked in a team of 5 developers, 1 senior developer, and 2 DevOps engineers on two production platforms for banking and logistics clients
- Contributed to a CSV-driven bulk SMS backend (personalization, batching, idempotent retries): 15,000+ messages per campaign, 98.5% delivery success, zero duplicates
- Containerized services with Docker and deployed to AWS EC2 with NGINX and GitHub Actions CI/CD, alongside the DevOps team

---

## Selected Projects

### Bank AI Calling Platform
AI-powered outbound voice calling SaaS for a banking client.
`Next.js` `TypeScript` `PostgreSQL` `Prisma` `Redis` `BullMQ` `Twilio` `Gemini Live API`

- Live platform handling 300+ calls/day
- Contributed to the real-time voice pipeline on Twilio Media Streams and the Gemini Live API, helping cut call-connect latency from 5s to 2.9s
- Built proof-of-concept Redis/BullMQ call orchestration, RBAC authentication, and Razorpay billing integration

[Repository](https://github.com/rinshadpr477-cell/bank-ai-calling-platform)

### Enterprise Bank Communication & Collections Platform
Personal project: event-driven banking notification and recovery platform.
`Java 21` `Spring Boot 3` `Apache Kafka` `PostgreSQL` `Docker`

- Implemented the transactional outbox pattern with `FOR UPDATE SKIP LOCKED` and consumer-side idempotency
- Built notification workflows with exponential-backoff retries and dead letter queues
- Added JWT-based RBAC, PII masking, and immutable audit logging
- Validated exactly-once processing across 1,000+ simulated events; 70%+ test coverage with JUnit 5 and Mockito

[Repository](https://github.com/rinshadpr477-cell/Enterprise-Bank-Communication-Platform)

### Groundcrew: RAG and Multi-Agent GitHub Issue Triage
Personal project: grounded issue classification and resolution drafting.
`Next.js` `TypeScript` `FastAPI` `PostgreSQL` `Qdrant` `Ollama`

- Router, retrieval, draft, and critic agents over 5,318 real GitHub issues
- 96.7% auto-approval in evaluation (29/30); unverifiable drafts escalate to human review
- CI-gated evaluation harness (72.5% accuracy, 0.82 retrieval relevance) that blocks regressions before merge
- Pluggable Ollama and Hugging Face backend, running at no inference cost

[Repository](https://github.com/rinshadpr477-cell/groundcrew)

> ERP work at Matamix is proprietary client software, so the code is not public.

---

## Education

**B.Tech, Computer Science and Engineering**
Visvesvaraya Technological University, Bangalore · 2021 to 2025

---

## Contact

Open to full-stack and implementation engineering roles in Bengaluru, Kochi, and Calicut.

[LinkedIn](https://linkedin.com/in/rinshadpr477-cell) · [Email](mailto:rinshadpr477@gmail.com) · [Portfolio](https://portfolio-rinshad.vercel.app/)

## Hi, I'm Krishna Negi 👋

**B.Tech Computer Science & Engineering Student | Aspiring Software Engineer**

I'm a Computer Science student at **Graphic Era University**, passionate about software development, backend
engineering, and building practical solutions to real-world problems.

I enjoy understanding how software systems work behind the scenes, exploring backend architectures, solving
challenging problems, and continuously improving my engineering skills.

Currently focused on **Java Backend Development**, **Distributed Systems**, and **Data Structures & Algorithms**.

---

## 🚀 Featured Projects

### [Concord – Event-Driven E-Commerce Order System](https://github.com/krishna17081708/ecommerce-microservices)

A microservices order system built to prove one guarantee under failure: every order ends **confirmed or cancelled**,
stock is never oversold, and money charged always equals confirmed totals, even when a service crashes mid-load.

**Key Engineering Concepts:**

- Six Spring Boot microservices communicating through **Apache Kafka** (choreography saga with compensation).
- **Transactional outbox** and **idempotent consumers**, so no event is lost and none is applied twice.
- Database-per-service architecture with MySQL; dead-letter topics for failed messages.
- API gateway with **RS256 JWT** verification, role-based routes and rate limiting.
- Crash tests that kill real service processes, then reconcile every database against every Kafka record.
- React operations dashboard with a live consistency report and a per-order event trace.

**Measured Results:**

- **0 consistency violations** across 121 orders and 483 Kafka records after crash tests.
- Flash sale: 40 concurrent orders for 5 units → **exactly 5 confirmed, 0 oversold**.
- 126 backend tests (Testcontainers with real MySQL + Kafka) and 42 frontend tests, all passing.

**Tech Stack:** Java, Spring Boot, Apache Kafka, MySQL, Spring Cloud Gateway, Testcontainers, React, TypeScript, Docker.

### [Kosh – Digital Wallet & Financial Ledger System](https://github.com/krishna17081708/kosh)

A full-stack financial application focused on exploring real-world fintech backend engineering concepts, secure
transactions, and financial data consistency.

**Key Engineering Concepts:**

- Double-entry bookkeeping and financial ledger architecture.
- JWT-based authentication and authorization.
- Secure password hashing and role-based access control.
- Transaction idempotency and reliable money transfers.
- Database transactions and concurrency control.
- Rule-based fraud detection.
- REST API development and backend security.

**Tech Stack:** Java, Spring Boot, Spring Security, MySQL, Hibernate, JPA, React, TypeScript.

---

## 🛠️ Tech Stack & Skills

**Programming Languages**

![Languages](https://skillicons.dev/icons?i=java,ts,js)

**Backend Development**

![Backend](https://skillicons.dev/icons?i=spring,kafka,hibernate)

**Frontend**

![Frontend](https://skillicons.dev/icons?i=react,vite)

**Database & Tools**

![Tools](https://skillicons.dev/icons?i=mysql,docker,git,github,maven,idea)

**Computer Science Fundamentals**

- Data Structures & Algorithms
- Object-Oriented Programming
- Database Management Systems
- Operating Systems
- Problem Solving

---

## 📚 Currently Learning

- System Design and Backend Architecture
- Advanced Kafka: consumer groups, delivery guarantees, stream processing
- Spring Security in depth: OAuth2, refresh tokens
- Database Design and Optimization
- Advanced Data Structures & Algorithms

---

## 📊 GitHub Statistics

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=krishna17081708&theme=github_dark" alt="GitHub stats" height="180" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=krishna17081708&theme=github_dark" alt="Top languages" height="180" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=krishna17081708&theme=github-compact&hide_border=true" alt="Contribution graph" />
</p>

---

## 🤝 Let's Connect

I'm always interested in connecting with developers, learning new technologies, collaborating on projects, and
discussing software engineering.

[LinkedIn](<https://www.linkedin.com/in/krishna-negi-3b3bb8379>)

⭐ *Learning, building, breaking things, and becoming a better engineer every day.*

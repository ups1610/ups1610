# Hi, I'm Upendra Pratap Singh 👋

**Software Engineer | Backend-focused Full Stack Developer**

I build backend systems and full-stack applications, with a focus on Java, Spring Boot, distributed systems, cloud infrastructure, and practical AI integrations.

- **Backend:** Java 21, Spring Boot, REST APIs, microservices
- **Frontend:** React, JavaScript, TypeScript
- **Data & messaging:** PostgreSQL, MySQL, MongoDB, Redis, Apache Kafka
- **Cloud & DevOps:** AWS, Azure, Docker, Kubernetes, Helm, CI/CD
- **AI integrations:** LLM APIs, LangChain, embeddings, FAISS, MCP, voice-agent workflows

## Featured projects

### 1. HobbyGhar — Event Booking Platform

A microservices-based event booking platform built with Java 21 and Spring Boot. The backend is split by business capability, including user identity and authentication, event discovery and booking, payment processing, and invoice generation.

**Architecture and engineering highlights**
- **User service:** JWT-based authentication, OTP verification, OAuth2 login, role-based access, user profiles and address management.
- **Event service:** Event and booking APIs, seat holds, booking cancellation, event media uploads, and booking lifecycle handling.
- **Payment service:** PayU payment initiation, success/failure callbacks, payment status lookup, and Kafka event publishing.
- **Invoice service:** Kafka-driven invoice generation, PDF creation, and delivery/storage integrations.
- **Platform:** PostgreSQL and MongoDB across service domains, Redis, Kafka, AWS integrations, Docker, Kubernetes, Helm and GitHub Actions CI/CD.

The services are maintained in separate repositories. Some implementation repositories are currently private; a shareable architecture and setup guide will be added to this portfolio.

### 2. [StyleKart Returns — Bilingual AI Voice Agent](https://github.com/ups1610/stylekart-returns)

A RinggAI multi-agent voice workflow for a fictional fashion e-commerce retailer, backed by a FastAPI + SQLite mock commerce API. The 13-node, 36-connection flow supports English and Hindi customer conversations.

**Capabilities**
- Caller identification, customer/order lookup and item-level return eligibility.
- Policy-aware return decisions, including delivery status, return windows, non-returnable categories and duplicate-return checks.
- Reason capture, pickup-slot lookup and return creation only after an explicit customer confirmation.
- Refund-status queries, damaged-item quality tickets, next-item handling and scheduled callbacks.
- Backend-owned policy decisions, idempotent booking behaviour and voice-friendly responses.

**Evaluation:** 31 of 31 scenarios passed in the documented evaluation: 28 exercised through live calls and 3 verified directly against the API. These are demo evaluation results, not production performance claims.

### 3. [Library Management System](https://github.com/ups1610/Library_Management_System)

A full-stack library management application built with Spring Boot microservices and React, covering catalog, members, library operations, transactions and authentication.

## Engineering interests

- Designing clear service boundaries and reliable REST APIs.
- Event-driven workflows and asynchronous processing with Kafka.
- Improving performance with caching and thoughtful data access.
- Building secure, observable and deployable cloud-native services.
- Integrating AI agents with deterministic backend tools and workflows.

## Connect

- [LinkedIn](https://www.linkedin.com/in/upendra-pratap-singh-1610/)
- [GitHub](https://github.com/ups1610)

---

*Always interested in solving meaningful engineering problems and learning from strong teams.*

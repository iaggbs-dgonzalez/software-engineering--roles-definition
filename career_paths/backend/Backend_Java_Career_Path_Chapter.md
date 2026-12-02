# Backend Java Developer · Career Path Chapter

**Globant Academy · Iberia**  
**Reference stack:** Java + Spring Boot · AWS (approved stack)

## Purpose

This chapter provides a navigable overview of the Backend Java career path and its cross-cutting expectations. Use it with the [profile overview](./README.md) and the detailed [L1–L5 pages](#seniority-pages). The level pages distribute the technical criteria, observable soft skills, and promotion gates for discussion in product-team context.

A criterion is consolidated when it is demonstrated consistently in day-to-day squad work, not only once or in isolated conversations. Promotion is based on demonstrated impact, not tenure alone.

## Audience and assessment

The path supports Tech Leads, Product Owners, Coaches, Managers, Mentors, Architects, and Developers. Hard skills should be observable in real squad work; soft skills must be demonstrated or in progress, with none marked "Not observed". The source sets an 80% hard-skills threshold and 100% soft-skills observation expectation. Assessment involves the Coach (technical), Tech Lead (behaviour), Mentor (career), and Architect (L4+).

From L3 onwards, contribution to the community of practice (CoP), mentoring, and improvement proposals are expected. At L5, standards, alignment, and capability uplift extend across products and suppliers.

## Levels and minimum time

| Level | Minimum time in level | Role focus |
| --- | --- | --- |
| [L1 · Junior](./l1-junior.md) | 12 months | Learn Backend Java fundamentals, work safely with guidance, and build reliable delivery habits. |
| [L2 · Jr Advanced](./l2-jr-advanced.md) | 12 months | Deliver standard Backend work, use Spring Boot with limited guidance, and participate actively in reviews. |
| [L3 · Semi-Senior](./l3-semi-senior.md) | 18 months | Own regular Backend scope, choose sound solutions, and work independently within the squad. |
| [L4 · SSR Advanced](./l4-ssr-advanced.md) | 18 months | Drive squad technical quality, mentor others, and influence design and delivery decisions. |
| [L5 · Senior](./l5-senior.md) | — | Set Backend standards, shape capability growth, and act as a reference across products and suppliers. |

Minimum time is necessary but not sufficient for promotion. Meeting the duration does not replace evidence against the next-level criteria.

## Competency areas

The level pages cover these technical areas at increasing scope and autonomy:

| Area | Scope |
| --- | --- |
| Java & Spring | Language, Spring Boot, configuration, JVM, dependencies, and upgrades. |
| APIs & Testing | REST design, OpenAPI contracts, and testing strategy and levels. |
| Concurrency & Performance | Threads, shared state, virtual threads, latency, throughput, and tuning. |
| Engineering & Security | Clean code, SOLID, patterns, secure coding, OWASP, and Spring Security. |
| Data, Resilience & AI Literacy | JPA/JDBC, SQL, migrations, resilience, messaging, and responsible AI use. |
| Architecture & Integration | Layers, hexagonal and vertical-slice approaches, DDD, Volatility Architecture, integrations, and events. |
| Cloud & Delivery | Delivery tools and practices, approved AWS services, and operational/security trade-offs. |

## Promotion checkpoints

| Transition | Evidence and key criteria |
| --- | --- |
| L1 → L2 | Reliable delivery; basic Java/Spring; unit and integration tests; clear communication; work with guidance. |
| L2 → L3 | Independent stories; standard APIs; JPA and Flyway; standard CI/CD; risk and security awareness; limited supervision. |
| L3 → L4 | Independent ownership; architecture and data decisions; contract, E2E, and performance quality; CoP contribution; **AWS Cloud Practitioner certification**. |
| L4 → L5 | Technical influence; mentoring and standards; ownership of resilience, cloud, security, and observability; sustained impact across teams. |

See each [level page](#seniority-pages) for its complete technical criteria, soft skills, and promotion gate.

## Cross-cutting expectations

### Cloud & Delivery

Progress from Docker, Docker Compose, Git, GitHub, Maven, and GitHub Actions to safe use of the approved AWS stack: ECS, Fargate, S3, ECR, CodeArtifact, API Gateway, SQS, SNS, EventBridge, RDS, Aurora, DynamoDB, ElastiCache, AppConfig, Secrets Manager, and Parameter Store. Senior-level expectations include complex architectures involving VPCs, Fargate, and EventBridge, and infrastructure as code with Terraform. Understand operational and security trade-offs, pipelines, credentials, IAM roles, and policies. Apply GitHub Flow or Gitflow according to team maturity.

### Security

Apply OAuth2 and JWT with Spring Security. Understand OWASP Top 10 risks, including SQL injection, XSS, CSRF, and access control. Protect secrets and personal data; understand secure containers, dependency vulnerabilities, and supply-chain risks. Do not introduce dependencies, credentials, APIs, or AWS services without understanding their security impact.

### Observability

Build services with useful metrics, logs, and distributed traces. Use OpenTelemetry and Dynatrace; understand dashboards, alerts, SLIs/SLOs, and incident response. Operational ownership grows with seniority: explain system behaviour, correlate signals, learn from incidents, and improve observability as part of normal development.

### AI literacy & community

Understand agents, prompts, MCP, RAG, skills, tools, and RPI as concepts. Evaluate outputs, account for prompt injection, privacy, and cost, keep human judgement in the loop, and understand prompt/model versioning. From L3, contribute to communities of practice, mentor peers, and propose improvements to the Backend stack, quality, security, delivery, or observability.

## Glossary

| Term | Definition |
| --- | --- |
| CoP | Community of Practice — a technical community spanning squads. |
| API First / Code First | Design the OpenAPI contract first and generate code, or derive the contract from code. |
| Contract testing | Tests that verify producer and consumer adherence to an agreed API contract. |
| ArchUnit | Java library for testing architectural rules such as dependencies between layers or packages. |
| Karate | API testing framework for functional, contract, and performance tests using a DSL. |
| Mutation testing | Introduces code changes to measure the effectiveness of tests. |
| N+1 | Data-access antipattern: one main query plus N additional queries for its results. |
| Flyway | Tool for versioned database-schema migrations. |
| Outbox | Persists events in the same transaction as data so they can be published reliably. |
| DLQ | Dead Letter Queue — queue for messages that could not be processed. |
| Circuit breaker | Resilience pattern that stops calls to a failing dependency. |
| Hexagonal | Ports-and-adapters architecture that isolates domain logic from infrastructure. |
| Vertical slice | Organises code by feature or use case instead of technical layer. |
| DDD | Domain-Driven Design — modelling software around the business domain. |
| Volatility Architecture | Decomposition by volatility into Managers (flow), Engines (rules), and Resource Access (data). |
| Virtual threads | Lightweight Java threads (Project Loom) for high concurrency in blocking operations. |
| SLI / SLO | Service Level Indicator / Objective — a service metric and its target. |
| MCP / RAG | Model Context Protocol / Retrieval-Augmented Generation. |
| RPI | AI-literacy concept named in the source; no expansion is specified. |
| Demonstrated | Shown consistently in day-to-day work (80%+ of the time). |
| In progress | The skill is actively developing. |
| Not observed | There is no evidence of the skill. |
| Soft skills | Behavioural capabilities such as communication, ownership, and leadership. |
| Hard skills | Technical capabilities such as frameworks, tools, and patterns. |

## Seniority pages

- [L1 · Junior](./l1-junior.md)
- [L2 · Jr Advanced](./l2-jr-advanced.md)
- [L3 · Semi-Senior](./l3-semi-senior.md)
- [L4 · SSR Advanced](./l4-ssr-advanced.md)
- [L5 · Senior](./l5-senior.md)

[Backend overview](./README.md) · [Academy index](../README.md)

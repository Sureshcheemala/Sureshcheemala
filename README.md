[![Suresh Cheemala | Java full-stack developer, Spring Boot, React and microservices](./banner.svg)](https://sureshcheemala.github.io/)

I’m looking for Java backend and full-stack engineering roles. I build Spring Boot services, React web apps and React Native tools that work offline.

**[1st place · TCS Xplore Xpedition Accelerate Capstone](https://sureshcheemala.github.io/#xpedition)** · Team SEA, December 2026

I was one of seven finalists from 1,200+ aspirants. I opened our winning pitch by explaining how duplicate work and manual data checks slowed software adoption, then helped defend our proposed recovery plan before the jury.

[Résumé (PDF)](https://sureshcheemala.github.io/Suresh-Cheemala-Resume.pdf) · [**Interactive demos**](https://sureshcheemala.github.io/demos/) · [Portfolio](https://sureshcheemala.github.io/) · [LinkedIn](https://www.linkedin.com/in/sureshcheemala/) · [Credentials](https://sureshcheemala.github.io/#credentials)

| Backend engineering | Mobile development | Application security |
| --- | --- | --- |
| **41 REST endpoints** across six Spring Boot services | **Top 200** in TCS Zeta Innovate with Daymark Offline | **Top 8%** on TryHackMe in August 2026 |

## Selected projects

### [FounderLink](https://github.com/Sureshcheemala/founderlink-ci-cd) · Startup collaboration and investment

Founders can invite teammates and review investment requests. I used Spring Security and JWT to enforce permissions for four roles. RabbitMQ handles notifications asynchronously so users don’t have to wait for delivery.

<details>
<summary>View the request and notification flow</summary>

```mermaid
flowchart LR
    A[React client] --> B[Spring Cloud Gateway]
    B --> C[Auth and users]
    B --> D[Startups and teams]
    B --> E[Investments]
    D --> F[(RabbitMQ)]
    E --> F
    F --> G[Notifications]
```

The diagram groups related services. Eureka handles discovery, and the Spring Cloud Config Server supplies configuration. GitHub Actions publishes Docker images for deployment to an Azure VM.

</details>

[**Launch interactive demo**](https://sureshcheemala.github.io/founderlink/) · [Trace a team invitation](https://sureshcheemala.github.io/founderlink.html) · [API gateway](https://github.com/Sureshcheemala/founderlink-ci-cd/tree/main/founderlink-api-gateway) · [Investment service](https://github.com/Sureshcheemala/founderlink-ci-cd/tree/main/founderlink-investment-service) · [CI/CD workflows](https://github.com/Sureshcheemala/founderlink-ci-cd/actions)

### [Daymark](https://github.com/Sureshcheemala/todo-app-react-native) · Mobile task planning

I built a React Native planner with Android reminders and an Express API that limits each user to their own tasks. MongoDB stores accounts, sessions and tasks.

**Daymark Offline** is a separate SQLite scheduler. It fits interrupted tasks around fixed commitments. I wrote 23 Jest tests for overlaps, time boundaries and tie-breaking.

### [BrandSentinel](https://github.com/Sureshcheemala/brandsentinel) · Content review

[![Python tests](https://github.com/Sureshcheemala/brandsentinel/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Sureshcheemala/brandsentinel/actions/workflows/tests.yml)

My Python review tool checks drafts against brand guidelines. It cites the rule behind each finding and leaves editing decisions to the reviewer. [Explore the tests](https://github.com/Sureshcheemala/brandsentinel/tree/main/tests).

<details>
<summary>See a draft review and the approval workflow</summary>

[![BrandSentinel review screen with highlighted findings and suggested edits](https://github.com/Sureshcheemala/brandsentinel/blob/main/docs/screenshots/03_findings.png?raw=true)](https://github.com/Sureshcheemala/brandsentinel/blob/main/docs/screenshots/03_findings.png)

[View the approval screen](https://github.com/Sureshcheemala/brandsentinel/blob/main/docs/screenshots/06_approved.png) · [Browse demo screenshots](https://github.com/Sureshcheemala/brandsentinel/tree/main/docs/screenshots)

</details>

## Technical skills

| Area | Tools |
| --- | --- |
| Backend | Java, Spring Boot, Spring Cloud, Spring Security, Python, Express |
| Web and mobile | TypeScript, React, React Native, Jest |
| Data and messaging | MySQL, MongoDB, SQLite, RabbitMQ |
| Delivery | Docker Compose, GitHub Actions, Azure VMs |

## Certifications

- [IBM DevOps and Software Engineering · Verify on Coursera](https://coursera.org/verify/professional-cert/IB4L7X09TUE0)
- IBM Junior Cybersecurity Analyst
- HackerRank Software Engineer, Software Engineer Intern and Java (Basic)

## Background

- **B.Tech in Computer Science and Engineering**, Lovely Professional University, 2026
- **Java full-stack training**, Capgemini employability program through TestYantra and TopBrains, 2025–2026
- **Artificial intelligence internship**, InternsElite, 2024
- **Security practice** — Completed 60+ TryHackMe rooms and ranked in the global top 8% in August 2026. Placed 23rd among more than 200 participants in a university capture-the-flag competition.

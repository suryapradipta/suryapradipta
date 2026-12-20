<img src="assets/header.png" alt="Surya Pradipta, backend engineer. I build the integrations that let hospital systems talk to each other." width="100%">

Backend Software Engineer with ~3 years building healthcare SaaS in Java and Spring Boot. I build and operate the HL7 FHIR R4 integration connecting 30+ hospitals to a national health exchange, and ship LLM-backed clinical features.

📍 Bali, Indonesia (UTC+8) · Open to remote work or relocation

**[Portfolio](https://suryapradipta-portfolio.netlify.app)** · **[LinkedIn](https://www.linkedin.com/in/suryapradipta)** · **[LinguaFlow on the App Store](https://apps.apple.com/app/id6791685993)**

![Java](https://img.shields.io/badge/Java-141414?style=flat&logo=openjdk&logoColor=FF5B14) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-141414?style=flat&logo=springboot&logoColor=FF5B14) ![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-141414?style=flat&logo=spring&logoColor=FF5B14) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-141414?style=flat&logo=postgresql&logoColor=FF5B14) ![HL7 FHIR](https://img.shields.io/badge/HL7%20FHIR%20R4-141414?style=flat) ![Docker](https://img.shields.io/badge/Docker-141414?style=flat&logo=docker&logoColor=FF5B14) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-141414?style=flat&logo=githubactions&logoColor=FF5B14) ![Python](https://img.shields.io/badge/Python-141414?style=flat&logo=python&logoColor=FF5B14) ![TypeScript](https://img.shields.io/badge/TypeScript-141414?style=flat&logo=typescript&logoColor=FF5B14) ![Angular](https://img.shields.io/badge/Angular-141414?style=flat&logo=angular&logoColor=FF5B14) ![Swift](https://img.shields.io/badge/Swift-141414?style=flat&logo=swift&logoColor=FF5B14) ![Supabase](https://img.shields.io/badge/Supabase-141414?style=flat&logo=supabase&logoColor=FF5B14) ![Claude Code](https://img.shields.io/badge/Claude%20Code-141414?style=flat&logo=claude&logoColor=FF5B14)

## At work

**Software Engineer, Ksatria Medical Systems** (Perth, remote) · Feb 2024 – present

- Built and operated the HL7 FHIR R4 integration layer connecting 30+ hospitals to a government-mandated national health information exchange, carrying 50k+ patient transactions monthly.
- Built 4 of 7 services (health-exchange integration, notifications, AI, agent orchestration) in a monolith-to-microservices migration, enabling independent deploys without full-platform downtime.
- Cut a slow API's response time from ~3s to ~1s by cutting synchronous calls between services by ~60%, tuning PostgreSQL queries and adding Spring caching.
- Restored the backend test suite by removing 889 broken auto-generated test files that blocked every test run, and added a GitHub Actions check that compiles tests on every pull request.
- Built a Claude Code agent workflow that takes production Jira tickets to tested pull requests (spec, test-first code, real-browser tests with screenshot evidence).

The work code is private. Happy to walk through the design in an interview.

## Projects

### LinguaFlow · [App Store](https://apps.apple.com/app/id6791685993) · [Website](https://uselinguaflow.com)

iOS app for learning Chinese from video, 330+ downloads. The video pipeline runs 100% on the device (Apple Speech, Apple Translation), so processing costs $0 per video and user data stays on the phone. The backend runs on Supabase Edge Functions: a JWT-authenticated AI proxy with per-user daily quotas and automatic refunds on failed model calls, plus App Store subscription verification.

`SwiftUI` `TypeScript` `Supabase` `OpenAI`

### Message Notification Router · [Repo](https://github.com/suryapradipta/hackerrank-orchestrate-august26)

Ranked **25 / 1,983 (top 1.3%)** in HackerRank Orchestrate, Aug 2026. A multimodal router for text, images and voice notes: deterministic Python rules and feature extraction wrap an LLM judge held to a strict JSON schema, reaching 96.7% action accuracy on the labelled sample set. The safety rules (prompt injection, credential harvesting, impostor businesses) can't be bypassed by a model regression; they resisted 5/5 prompt-injection attacks.

`Python` `OpenAI` `JSON Schema`

# Candidate Profile

<!-- SETUP: This file is populated by running /setup -->
<!-- After running /setup, all sections will be filled with your actual information -->

## Identity
- **Name:** Álvaro López Álvarez
- **Location:** C. Poeta Artola, n.º 19, puerta 17, Valencia, España
- **Phone:** +34 640764553
- **Email:** alvaro.lopez.dev@gmail.com
- **LinkedIn:** https://www.linkedin.com/in/alvarolopez-dev
- **GitHub:** https://github.com/alerone
- **Portfolio:** https://alerone.github.io/portfolio
- **Languages:** Spanish (native), Catalan (native), English (B2, certified; confident conversational)
- **Status:** Available now. R&D internship at ITI ended June 2026; Master's degree completed September 2026. Actively job searching.
- **Constraints:** Valencia city and nearby area only, no relocation

## Education

| Degree | Period | Institution | Key Topics |
|--------|--------|-------------|------------|
| Master's Degree in Computer Engineering (MUIINF) | Oct 2024 - Sep 2026 (completed) | Polytechnic University of Valencia (UPV) | Final grade 8.8/10. Distributed systems, high-performance computing, cybersecurity, embedded systems; coursework: Sistemas Empotrados y Ubicuos, Redes y Seguridad |
| Grado en Ingeniería Informática (BSc Computer Engineering, Software Engineering track) | 2020 - 2024 | Polytechnic University of Valencia (UPV) | GPA 8.88/10. Thesis (TFG): ValenMove, grade 9/10 |

## Professional Experience

### R&D Developer - Instituto Tecnológico de Informática (ITI) (Feb 2026 - Jun 2026)
Valencia, España
- Implemented LLM-based improvements to a search engine
- Built a LangGraph multi-step agent that converts natural-language questions into validated, read-only SQL queries to resolve data-access policies over a PostgreSQL data-governance schema (schema/table selection, structured SQL generation, safety validation, retry-on-error)
- Worked within an application focused on management, governance, and sovereignty of industrial data

### Full-Stack Developer Intern - Instituto Tecnológico de Informática (ITI) (Feb 2024 - Jun 2024)
Valencia, España
- Developed and maintained the corporate personnel management application (Intranet)
- Implemented new frontend features using React and TypeScript, improving internal usability
- Contributed to backend development, ensuring smooth integration between services

## Independent Projects
<!-- Projects outside of employment: freelance, open source, personal -->
- **AIDucate**: AI-powered SaaS platform generating personalized study plans, content, and exercises via the Gemini API. Go/Gin backend with JWT auth, PostgreSQL persistence, React/TypeScript/Tailwind frontend. Deployed on Render (backend) and Vercel (frontend). (in progress)
- **ValenMove**: Native Android app (Kotlin, MVVM) unifying Valencia's public transport (EMT, Metrovalencia, Valenbisi) into one interface; reverse-engineered public APIs and used JSoup web scraping plus the city's Open Data portal for real-time arrivals. Final Degree Project, grade 9/10.
- **FaaS with Golang**: Distributed Function-as-a-Service platform; Go workers execute arbitrary Docker-image functions, NATS JetStream work-queues for reliable task distribution, Apache APISIX gateway for JWT auth and rate limiting, horizontal scaling via Docker Compose replicas.
- **HTTP from TCP (Go)**: HTTP/1.1 server built directly on raw TCP sockets with no external framework; supports chunked transfer encoding and includes a reverse proxy implementation.
- **Monkey Interpreter**: Tree-walking interpreter for a custom language ("Monkey"), built from the book *Writing an Interpreter in Go*: hand-written lexer, Pratt parser, AST, evaluator, and REPL.
- **RAG Course**: End-to-end Retrieval-Augmented Generation pipeline built from scratch: FAISS vector store, Sentence-Transformers embeddings, LangChain orchestration, OpenAI API generation.
- **Pokédex CLI**: Interactive terminal Pokédex consuming PokeAPI, with a custom concurrent (goroutine-based) cache with automatic expiry.
- **RocketSweeper**: 3D reimagining of Minesweeper built with Three.js/WebGL; custom particle effects, TWEEN-based animations, real-time GUI customization.
- **CleanApp (Limpieza del piso)**: Gamified household chore tracker for roommates; React 19/TypeScript/Vite frontend, Firebase realtime DB and auth, algorithmic task rotation and a points/leaderboard system.
- **OAuth RSE**: Task manager implementing the OAuth 2.0 Authorization Code flow with Google Drive API integration; Python/Flask backend, Dockerized.
- **Kafka + Spring Boot ticketing platform**: Event-driven microservices (reservation, payment, notification, audit) built with Spring Boot 3 and Apache Kafka; outbox pattern, dead-letter topics, idempotent processing, Testcontainers integration tests.
- **HTTP from TCP (Java)**: Java re-implementation of an HTTP/1.1 server directly on raw sockets, built to deepen Java fundamentals (I/O, concurrency via executors, JUnit testing).
- **English Learning API**: Spring Boot REST API for practicing English phrasal verbs and collocations; JPA entities, DTOs/mappers, Jakarta validation, centralized error handling, randomized practice challenges with attempt tracking.
- **GuildBoard (hexagonal architecture → microservices)** ([github.com/alerone/learning-hex-architecture-v2](https://github.com/alerone/learning-hex-architecture-v2)): Guild quest-board system evolved chapter by chapter from a hexagonal monolith into microservices (Java 21, Spring Boot 4.1, Gradle multi-module). Each service split into `domain` / `application` / `adapters` / `bootstrap` modules so the compiler enforces dependency direction, plus ArchUnit architecture tests; pure domain (no Spring/JPA), sealed `DomainError` with exhaustive `switch`. Services: quests, adventurers, treasury, API gateway (Spring Cloud Gateway), Config Server, JWT token-issuer (RS256/JWKS, resource servers with role-based authorization). Sync REST with Resilience4j (timeouts, retry with exponential backoff, circuit breaker); async Kafka events with dead-letter topics and idempotent consumers; PostgreSQL per service with Flyway migrations (in-memory repos switchable by profile). Full system in Docker Compose with healthchecks, Actuator metrics and distributed tracing (Zipkin). Self-study following a guided course; Testcontainers, outbox pattern and Prometheus/Grafana identified as next steps (not yet done in this project).
- **Design Patterns in Java (Emberdeep)** ([github.com/alerone/game-design-patterns](https://github.com/alerone/game-design-patterns); companion repo `design-patterns-java` with a Spring Boot "ShopLab" store): Console dungeon-crawler RPG in Java (Gradle, Lombok, JUnit) built to apply GoF patterns in a realistic codebase: Strategy (attack/damage), Factory Method / Abstract Factory (enemy spawning, biomes), Builder (hero, dungeon), Prototype and Flyweight (enemy templates/registry, tile types), Decorator (stat bonuses/buffs), Chain of Responsibility, Command (undoable actions), Memento (save/restore snapshots), Observer (event bus with HUD/combat-log/achievement listeners), Bridge (swappable output renderers) and Mediator. Self-study following a guided course, with per-chapter exercises.

## Ongoing Learning
<!-- Informal self-study (AI-generated books), not certified. Frame as self-directed learning, never as a formal course/certification. -->
- **Hexagonal Architecture in Java with Spring Boot** (completed Oct 2026, self-study course, 15 chapters): ports & adapters, domain independent of frameworks, multi-module Gradle, ArchUnit, microservices with Kafka, Resilience4j, JWT security, Config Server, API gateway, Docker Compose and observability. See GuildBoard project.
- **Architectural / GoF Design Patterns in Java** (Oct-Nov 2026, self-study course): applied Strategy, Factory, Builder, Prototype, Flyweight, Decorator, Chain of Responsibility, Command, Memento, Observer, Bridge and Mediator. See Emberdeep project. (Repo covers chapters 2-11; do not claim all 23 GoF patterns.)

## Technical Skills

### Programming & ML
- **Golang** (primary): backend services, distributed systems, CLI tools, interpreters
- **Java + Spring Boot** (primary, actively deepening): REST APIs, Kafka-based event-driven microservices, JPA, Testcontainers; hexagonal architecture and microservices (Resilience4j, JWT, Config Server, gateway, Zipkin) and GoF design patterns studied through hands-on projects
- **TypeScript/JavaScript** (primary): React frontends, Node-based tooling
- **React** (primary): frontend features, SPAs (Intranet at ITI, AIDucate, CleanApp)
- **Kotlin** (secondary): native Android development
- **Python** (secondary): Flask, LangChain/LangGraph, RAG pipelines
- **SQL, GDScript, C**: working familiarity

### Domain Expertise
- Backend development & distributed systems architecture
- Containerization (Docker) and API gateways (Apache APISIX)
- Compilers/interpreters and network protocols (built HTTP/1.1 and a language interpreter from scratch)
- Event-driven microservices (Kafka, NATS)
- LLM/RAG and agentic AI tooling (LangChain, LangGraph, Gemini API, OpenAI API)

### Software & Tools
- Docker, Git, GitHub Actions, PostgreSQL, NATS, Apache APISIX, Kafka, Spring Boot, Firebase, Supabase, Vercel, Render, Android Studio, NeoVim, OAuth 2.0/JWT

## Publications
<!-- List peer-reviewed publications, if any -->
None yet.

## Awards
None yet.

## References
- [YOUR_REFERENCES - none provided yet]

More references available upon request.

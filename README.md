<div align="center">
  <h1>Dayron Rojas</h1>
  <p><strong>Applied AI &amp; full-stack developer · Founder of Wasik</strong></p>
  <p>I build AI features around real data and the software that makes them useful.</p>
  <a href="https://github.com/DayronBrusRojas/vokai"><img alt="View Vokai source code" src="https://img.shields.io/badge/VOKAI-View%20source-6D28D9?style=for-the-badge"></a>
  <a href="https://wasik.app/"><img alt="Visit Wasik" src="https://img.shields.io/badge/WASIK-Visit%20product-0F766E?style=for-the-badge"></a>
</div>

## What I've built

| Project | What I built and how it works |
| --- | --- |
| **[Vokai](https://github.com/DayronBrusRojas/vokai)** · AI for language learning | Turns English articles and books into editable flashcards for Spanish speakers. An agent selects vocabulary and proposes meanings in context. The app checks each quotation against the source before adding it to the deck, then adds pronunciation audio and schedules reviews. [Read the Deska integration notes](https://github.com/DayronBrusRojas/vokai/blob/main/docs/DESKA_INTEGRATION.md). |
| **[Wasik](https://wasik.app/)** · Rental SaaS in production with pilot users | I founded and built the platform for managing properties, contracts, payments, and digital receipts. I implemented role-based access and tenant data isolation, and I use Docker to test how key workflows behave under concurrent use. [Read the architecture overview](https://github.com/DayronBrusRojas/wasik-architecture). |
| **[Amazonas](https://github.com/DayronBrusRojas/AMAZONAS)** · Java backend | For this team project, I built the modular backend with Java 21 and Spring Boot, including REST APIs, WebSockets for negotiation, and PostgreSQL migrations with Flyway. |

## How I work with AI

- **Agent orchestration.** I use Claude, Codex, and Gemini through Deska. I maintain a harness for project-specific instructions and use Git branches to isolate changes and review them before merging.
- **Output validation.** In Vokai, the app checks proposed quotes against the original text. For record-based search, I put retrieval ahead of generation so the answer has source data to draw on.
- **Debugging from real reports.** When a user describes a bug in a sentence or two, I use agents to turn the report into specific questions and steps I can try. I verify those steps against the app and use Docker to test concurrent requests where performance matters.

**Stack** · TypeScript · Next.js · Java 21 · Spring Boot · Python · PostgreSQL · Docker

**Open to** · Applied AI, backend, and full-stack software roles

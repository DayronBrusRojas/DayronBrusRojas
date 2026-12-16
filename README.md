<div align="center">
  <img src="https://raw.githubusercontent.com/DayronBrusRojas/DayronBrusRojas/main/dayron-portfolio.png" width="1200" alt="Dayron Rojas. Applied AI, backend and full-stack development. Selected projects: Vokai, Wasik, Karolina.">
  <h1>Dayron Rojas</h1>
  <p><strong>Applied AI &amp; full-stack developer · Founder of Wasik</strong></p>
  <p>I build software that connects agents, data and real user workflows.</p>
  <p><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
    <img alt="Next.js" src="https://img.shields.io/badge/Next.js-111827?style=for-the-badge&logo=nextdotjs&logoColor=white">
    <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white">
    <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
    <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-488522?style=for-the-badge&logo=springboot&logoColor=white">
    <img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white"></p>
</div>

## Selected projects

| Project | What I engineered |
| --- | --- |
| <a href="https://github.com/DayronBrusRojas/vokai"><img src="https://raw.githubusercontent.com/DayronBrusRojas/DayronBrusRojas/main/vokai-cover.png" width="340" alt="Vokai: source-checked AI vocabulary cards"></a> | **[Vokai](https://github.com/DayronBrusRojas/vokai)** · Turns English passages into vocabulary cards. An agent proposes words and meanings, then the code reconstructs each quote from offsets in the source. Kokoro provides local audio. One [documented run](https://github.com/DayronBrusRojas/vokai/blob/main/docs/PERFORMANCE.md) recorded **96/96 exact quote offsets**. |
| <a href="https://github.com/DayronBrusRojas/wasik-architecture"><img src="https://raw.githubusercontent.com/DayronBrusRojas/DayronBrusRojas/main/wasik-cover.png" width="340" alt="Wasik: rental workflows and transactional payments"></a> | **[Wasik](https://github.com/DayronBrusRojas/wasik-architecture)** · Rental SaaS with shared workspaces, tenant history, partial payments and receipts. Built PostgreSQL transaction controls for concurrent payments and documented a local investigation that reduced one class of transaction errors from **217 to 0**. |
| <a href="https://github.com/DayronBrusRojas/karolina-search-case-study"><img src="https://raw.githubusercontent.com/DayronBrusRojas/DayronBrusRojas/main/karolina-cover.png" width="340" alt="Karolina: data ingestion, OCR and PostgreSQL search"></a> | **[Karolina Karley Fans](https://github.com/DayronBrusRojas/karolina-search-case-study)** · Built resumable batch ingestion, OCR reconciliation and indexed name search. A campaign workflow validates a target of **1.1M entries represented by 382K rows**. |

**[Amazonas](https://github.com/DayronBrusRojas/AMAZONAS)** · I built the Java 21 and Spring Boot backend for a team project on custom orders, with REST APIs, WebSockets for negotiation, and PostgreSQL migrations with Flyway.

## How I work

- **AI outputs with evidence.** I put structured contracts and validation around model outputs. In Vokai, the application derives the source citation and checks the exact text before a card is published.
- **Agent-assisted development.** I use Claude, Codex and Gemini through Deska, with a project-specific harness and Git branches to keep implementation and review traceable.
- **Debugging from real reports.** I turn short user reports into reproducible steps, verify them against the application, and use Docker and isolated PostgreSQL environments to investigate concurrent workflows.

**Open to** · Applied AI, backend and full-stack software roles

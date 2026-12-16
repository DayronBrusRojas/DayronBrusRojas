<div align="center">
  <h1>Dayron Rojas</h1>
  <p><strong>Applied AI &amp; full-stack developer · Founder of Wasik</strong></p>
</div>

I build web products and design the **agent harnesses** I use to develop them. Each project gets its own setup, with instructions, tools, and checks tailored to its stack. Within a project, I tune the workflow to the feature I’m building and define what I’ll verify before merging.

I orchestrate **Claude, Codex, and Gemini through Deska**. In Wasik, the workflow might start by reproducing a payment issue and end with a concurrency test against isolated PostgreSQL. In Vokai, it might start with a change to the generation pipeline and end by checking that each quote still points to the exact source text. I track changes in Git so I can review the diff alongside the evidence.

## Selected projects

### [Vokai](https://github.com/DayronBrusRojas/vokai)

Turns English passages into vocabulary cards. An agent proposes words and meanings, then the code reconstructs each quote from offsets in the source. Kokoro provides local audio. One [documented run](https://github.com/DayronBrusRojas/vokai/blob/main/docs/PERFORMANCE.md) recorded **96/96 exact quote offsets**.

![Next.js](https://img.shields.io/badge/Next.js-24272C?style=flat-square&logo=nextdotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-2563A6?style=flat-square&logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-365F85?style=flat-square&logo=postgresql&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX-554882?style=flat-square&logo=onnx&logoColor=white)

### [Wasik](https://github.com/DayronBrusRojas/wasik-architecture)

Rental SaaS with shared workspaces, tenant history, partial payments and receipts. Built PostgreSQL transaction controls for concurrent payments and documented a local investigation that reduced one class of transaction errors from **217 to 0**.

![Next.js](https://img.shields.io/badge/Next.js-24272C?style=flat-square&logo=nextdotjs&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-475569?style=flat-square&logo=prisma&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-365F85?style=flat-square&logo=postgresql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-286997?style=flat-square&logo=docker&logoColor=white)

### [Karolina Karley Fans](https://github.com/DayronBrusRojas/karolina-search-case-study)

Built resumable batch ingestion, OCR reconciliation and indexed name search. A campaign workflow validates a target of **1.1M entries represented by 382K rows**.

![Python](https://img.shields.io/badge/Python-38658A?style=flat-square&logo=python&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-4A507E?style=flat-square&logo=opencv&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-365F85?style=flat-square&logo=postgresql&logoColor=white)

### [Amazonas](https://github.com/DayronBrusRojas/AMAZONAS) · Team project

I built the Java 21 and Spring Boot backend for a team project on custom orders, with REST APIs, WebSockets for negotiation, and PostgreSQL migrations with Flyway.

![Java](https://img.shields.io/badge/Java-96512C?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4F743A?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-365F85?style=flat-square&logo=postgresql&logoColor=white)

## How I work

- **AI outputs with evidence.** I put structured contracts and validation around model outputs. In Vokai, the application derives the source citation and checks the exact text before a card is published.
- **Agent-assisted development.** I use Claude, Codex and Gemini through Deska, with a project-specific harness and Git branches to keep implementation and review traceable.
- **Debugging from real reports.** I turn short user reports into reproducible steps, verify them against the application, and use Docker and isolated PostgreSQL environments to investigate concurrent workflows.

## Technologies & tools

**Languages** ![TypeScript](https://img.shields.io/badge/TypeScript-2563A6?style=flat-square&logo=typescript&logoColor=white) ![Python](https://img.shields.io/badge/Python-38658A?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-96512C?style=flat-square&logo=openjdk&logoColor=white)

**Web & databases** ![React](https://img.shields.io/badge/React-27677D?style=flat-square&logo=react&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-24272C?style=flat-square&logo=nextdotjs&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4F743A?style=flat-square&logo=springboot&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-365F85?style=flat-square&logo=postgresql&logoColor=white)

**Development & delivery** ![Git](https://img.shields.io/badge/Git-9D4839?style=flat-square&logo=git&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-286997?style=flat-square&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-326193?style=flat-square&logo=githubactions&logoColor=white)

**AI tools** ![Claude](https://img.shields.io/badge/Claude-9B553B?style=flat-square&logo=claude&logoColor=white) ![Codex](https://img.shields.io/badge/Codex-534478?style=flat-square&logo=openai&logoColor=white) ![Gemini](https://img.shields.io/badge/Gemini-395C98?style=flat-square&logo=googlegemini&logoColor=white) · Deska

**Open to** · Applied AI, backend and full-stack software roles

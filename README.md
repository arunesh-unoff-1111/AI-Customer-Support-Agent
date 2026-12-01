
# AI Customer Support Agent | Full-Stack AI Engineering

![Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Python](https://img.shields.io/badge/Python-3.13-blue)
![AI](https://img.shields.io/badge/AI-Powered-purple)

> **Project Status: Work in Progress**
>
> An AI-powered customer support system under development. Features and implementation are being built incrementally.

## 1. Overview

A full-stack AI customer support agent designed for an e-commerce business.

The system aims to:

- Monitor incoming customer emails.
- Classify queries by intent and urgency.
- Retrieve relevant information from a product knowledge base.
- Generate context-aware email responses.
- Escalate complex or uncertain queries to human agents.
- Manage conversations through an admin dashboard.

**Goal:** Build a production-oriented AI application that goes beyond a basic LLM chatbot.

## 2. Development Progress

- [x] Python project setup
- [ ] FastAPI backend setup
- [ ] Gmail API integration
- [ ] Database integration
- [ ] AI classification pipeline
- [ ] Knowledge retrieval system
- [ ] Response generation and guardrails
- [ ] AI evaluation framework
- [ ] React admin dashboard
- [ ] Docker deployment

## 3. System Architecture

The application follows a modular, multi-stage AI workflow:

1. **Email Ingestion:** Gmail API retrieves incoming emails through an asynchronous background poller.
2. **Data Persistence:** Supabase stores tickets, messages, and conversation history.
3. **Classification:** An AI agent identifies query intent, category, and urgency.
4. **Knowledge Retrieval:** Relevant product information and policies are retrieved.
5. **Response Generation:** An AI agent generates context-aware responses.
6. **Guardrails:** Uncertain or sensitive queries are flagged for human review.
7. **Human Oversight:** A React dashboard allows support agents to review responses and manage escalations.

**Architecture Flow:**

Customer Email → Gmail API → Background Poller → Supabase → AI Classification → Knowledge Retrieval → Response Generation → Guardrails → Email Response / Human Escalation

## 4. Technology Stack

| Category | Technologies |
|---|---|
| Language | Python 3.13 |
| Package Manager | uv |
| Backend | FastAPI |
| AI Framework | Pydantic AI |
| LLM Provider | Anthropic Claude |
| Frontend | React |
| Database | Supabase (PostgreSQL) |
| Integrations | Gmail API, Google OAuth 2.0 |
| Configuration | Pydantic Settings |
| Deployment | Docker, Linux, Hostinger VPS |
| Tools | Cursor, Glaido |

## 5. Key Engineering Concepts

- **AI Engineering:** Specialized agents, structured outputs, tool calling, and multi-step workflows.
- **RAG:** Knowledge bases, context retrieval, and grounded response generation.
- **AI Reliability:** Guardrails, human-in-the-loop workflows, golden datasets, and evaluations.
- **Backend Engineering:** FastAPI, asynchronous programming, background jobs, OAuth 2.0, and database persistence.
- **DevOps:** Docker, Linux VPS deployment, SSH security, and environment configuration.

## 6. Engineering Decisions

- **Separation of Responsibilities:** Classification and response generation are handled by separate agents.
- **Human Oversight:** Uncertain, unsupported, and sensitive queries can be escalated instead of receiving automatic responses.
- **Evaluation:** Golden datasets help measure AI performance when prompts, models, or knowledge sources change.
- **Modular Architecture:** Integrations and AI components are separated to make future extensions easier.
- **Persistent State:** Database storage maintains ticket information and conversation history.

## 7. Key Learnings

- Production AI systems require more than connecting an LLM API.
- Background workers help manage continuous data ingestion.
- RAG helps ground responses in relevant business information.
- Guardrails and human escalation improve reliability.
- Golden datasets make AI evaluation measurable.
- Docker simplifies deployment and environment consistency.
- Monitoring and logging are essential for production applications.

## 8. Future Areas to Explore

- Advanced RAG and hybrid search
- Multi-agent orchestration
- LLM observability and tracing
- AI evaluation frameworks
- Production monitoring and logging
- Scalable background job processing
- Authentication and application security

<!-- ## 9. Credits & Acknowledgements

This project is based on concepts and practical learnings from:

- **Course:** AI Engineering Full Course - Build and Deploy a Real AI App
- **Instructor:** Dave Ebbelaar
- **Source:** https://youtu.be/XzjSx7u9mGw

This repository contains my own learning notes, technical summaries, and implementation journey. It is not an official repository or a reproduction of the original course.

All credit for the original course content belongs to its respective creator. -->

<!-- ## 10. References

- [Original YouTube Course](https://youtu.be/XzjSx7u9mGw)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [Pydantic AI Documentation](https://ai.pydantic.dev/)
- [Supabase Documentation](https://supabase.com/docs)
- [Gmail API Documentation](https://developers.google.com/gmail/api)
- [Docker Documentation](https://docs.docker.com/) -->

---

**Note:** This repository documents my learning and implementation journey. The project is a work in progress, and its architecture and features may evolve during development.

# Fragments

### An AI-powered personal memory and discovery system

![OpenAI](https://img.shields.io/badge/OpenAI-412991?logo=openai&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?logo=n8n&logoColor=white)
![AWS](https://img.shields.io/badge/AWS_Lightsail-FF9900?logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![REST API](https://img.shields.io/badge/REST_API-009688)
![Google Workspace](https://img.shields.io/badge/Google_Workspace-4285F4?logo=google&logoColor=white)

Fragments helps people capture, recall and rediscover meaningful experiences throughout their lives.

**Status:** Working personal prototype · Active development

---

## Core Experiences

| 🎙️ Scribe | 💬 Recall | 🧭 Discovery |
| :--- | :--- | :--- |
| Capture meaningful moments through voice or text with minimal friction. | Ask natural-language questions about past experiences. | Rediscover connections through AI-generated narrative reflections. |

---

## System Architecture

```mermaid
flowchart TD
    subgraph CLIENT["User Interaction"]
        direction LR
        IPHONE["iPhone<br/>Voice Interaction"]
        MAC["Mac<br/>Keyboard Interaction"]
    end

    subgraph AWS["AWS Lightsail"]
        NGINX["Nginx<br/>HTTPS Reverse Proxy"]

        subgraph DOCKER["Docker"]
            subgraph N8N["n8n Workflow Engine"]
                direction LR
                SCRIBE["Scribe"]
                RECALL["Recall"]
                DISCOVERY["Discovery"]
            end
        end

        NGINX -->|Authenticated Webhooks| SCRIBE
        NGINX -->|Authenticated Webhooks| RECALL
        NGINX -->|Authenticated Webhooks| DISCOVERY
    end

    IPHONE --> NGINX
    MAC --> NGINX

    subgraph SERVICES["External Services"]
        direction LR
        DOCS["Google Docs<br/>Memory Storage"]
        AI["OpenAI API<br/>AI Reasoning"]
        MAIL["Gmail<br/>Email Delivery"]
    end

    SCRIBE --> DOCS
    RECALL <--> DOCS
    RECALL <--> AI
    DISCOVERY --> DOCS
    DISCOVERY <--> AI
    DISCOVERY --> MAIL

    classDef client fill:#334155,stroke:#94a3b8,color:#ffffff
    classDef proxy fill:#166534,stroke:#22c55e,color:#ffffff
    classDef workflow fill:#9a3412,stroke:#fb923c,color:#ffffff
    classDef service fill:#1e40af,stroke:#60a5fa,color:#ffffff

    class IPHONE,MAC client
    class NGINX proxy
    class SCRIBE,RECALL,DISCOVERY workflow
    class DOCS,AI,MAIL service
```

---

## Project Highlights

- AI-powered reasoning across personal memories
- Voice-enabled capture and retrieval
- Natural-language interaction
- Self-hosted AWS cloud infrastructure
- Docker-based deployment
- Authenticated REST webhook integrations
- Automated narrative generation and email delivery
- AI-assisted software engineering
- Human-centred product design

---

## Design Philosophy

> Fragments owns the intelligence and experience.
> The user owns the memories.

Fragments prioritises simplicity, low-friction interaction,
user ownership and meaningful experiences over unnecessary
technical complexity.

---

## Technology Stack

| Layer | Technologies |
| :--- | :--- |
| User Interaction | Apple Shortcuts, iOS, macOS |
| Workflow Automation | n8n, JavaScript |
| Artificial Intelligence | OpenAI API, LLM |
| Integration | REST APIs, Authenticated Webhooks |
| Infrastructure | AWS Lightsail, Linux, Docker, Nginx |
| Data Storage | Google Docs, Google Drive |
| Delivery | Gmail API |
| AI-Assisted Development | ChatGPT, OpenAI Codex |

---

## About This Repository

This repository is a curated technical portfolio showcasing
the architecture, implementation and engineering journey
behind Fragments.

Personal memories, production credentials and sensitive
configuration are intentionally excluded.

Additional technical documentation, workflow examples
and demonstrations will be added progressively.

---

## Author

**Chen Kel Vin**

Software Developer | AI & Automation Practitioner

Exploring the intersection of software engineering,
artificial intelligence, automation and human-centred
solution design.

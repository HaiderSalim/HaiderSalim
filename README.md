# Haider Salim

### Cloud, DevOps & Systems Architecture Engineer · Python & TypeScript Builder

[![Portfolio](https://img.shields.io/badge/Portfolio-haidersalim.netlify.app-3B82F6?style=flat-square&logo=netlify&logoColor=white)](https://haidersalim.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Haider_Salim-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/haider-salim-775924258/)
[![Email](https://img.shields.io/badge/Email-haidersalimkhawaja%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:haidersalimkhawaja@gmail.com)
[![Availability](https://img.shields.io/badge/Open_to-Global_Remote_%26_Relocation-1E293B?style=flat-square)](https://haidersalim.netlify.app/)

I design, build, and troubleshoot cloud-integrated backend services, automated **CI/CD** pipelines on **Linux**, and typed full-stack applications. Currently working as a **Software / Support Consultant at New Elevation**, where I operate across **AWS**, **Jenkins**, **Apache Kafka / Flink**, and enterprise relational databases for international clients.

- **Current Engineering Focus:** Cloud-native infrastructure, containerized microservices, Infrastructure as Code (**Terraform**), and resilient backend/full-stack architectures in **Python** and **TypeScript**.
- **Production Experience:** Debugging distributed bottlenecks, managing Linux CI/CD deployments, tuning SQL/PL-SQL & caching layers, and monitoring live workloads via **AWS CloudWatch** and **Splunk Cloud**.
- **Global Collaboration & Languages:** Experienced working with international engineering teams (fluent in English; open to **remote worldwide and international relocation**). Actively learning Japanese (**JLPT N5 in Dec 2026**; targeting **JLPT N4/N3 in Jul 2027**).

---

### Core Architecture & Technical Stack

| Domain | Technologies & Practices |
| :--- | :--- |
| **Cloud & Infrastructure** | AWS (`EC2`, `Lambda`, `S3`, `Step Functions`, `CloudWatch`, `MSK`) · Containers & Kubernetes *(KodeKloud Certified)* · Linux / Unix CLI · Network Automation *(Cisco Certified)* |
| **CI/CD & Observability** | Jenkins · Git & GitHub Workflows · Splunk Cloud · AWS CloudWatch · Maestro *(Automated E2E Testing)* |
| **Backend & Distributed Systems** | Python · Django & Django REST Framework (`DRF`) · Java (`Servlets`, `JSP`) · RESTful API Design · Apache Kafka · Apache Flink · Server-Side Caching |
| **Frontend & Cross-Platform** | TypeScript · React · React Native (`Expo Router`) · Zustand *(State Management)* · Tailwind CSS · HTML5 / CSS3 |
| **Data & Automation** | PostgreSQL (`Supabase`) · Oracle Database (`SQL / PL-SQL`) · MySQL · MongoDB · scikit-learn · Playwright · BeautifulSoup |

---

### How I Think About End-to-End Systems

```mermaid
flowchart LR
    subgraph Client["Typed Client Layer"]
        UI["React & TypeScript (Zustand)"]
    end

    subgraph App["Application & Data Layer"]
        API["RESTful APIs (Python / Java)"]
        Stream["Event Streams (Kafka / Flink)"]
        DB[("PostgreSQL · Oracle · Cache")]
    end

    subgraph Infra["Cloud, CI/CD & Observability (Linux / AWS)"]
        CICD["Git · Jenkins · E2E Suites"]
        AWS["AWS (EC2, Lambda, S3) & K8s"]
        Obs["CloudWatch & Splunk Telemetry"]
    end

    UI -->|HTTPS / JSON| API
    API --> DB
    API --> Stream
    CICD -->|Automated Release| AWS
    AWS -.-> App
    App -.->|Metrics & Logs| Obs
```

---

### Selected Repositories & Active Work

| Project | Architecture & Stack | Highlights |
| :--- | :--- | :--- |
| [**NimbusOps**](https://github.com/HaiderSalim/NimbusOps) | `AWS` · `Terraform` · `Docker` · `Caddy` · `Python` · `TypeScript` · `GitHub Actions` | Cloud-native microservice & AWS Infrastructure-as-Code reference stack pairing FastAPI and React/TypeScript with multi-stage Docker containers, Caddy reverse proxy, modular Terraform (`VPC, ECS Fargate, ALB, S3`), and automated CI/CD gates. |
| [**JobPulse**](https://github.com/HaiderSalim/JobPulse) | `Python` · `Docker` · `GitHub Actions` · `scikit-learn` · `Linux CLI` | Containerized 2,300+ line ingestion pipeline indexing global & international engineering boards with TF-IDF cosine-similarity ranking, multi-protocol scrapers, and automated CI verification. |
| [**AtlasLens**](https://github.com/HaiderSalim/AtlasLens) | `TypeScript` · `React 19` · `Expo Router` · `Zustand` · `Supabase` · `Maestro` | Cross-platform relocation & cost-of-living analytics app with offline-first state hydration, PostgreSQL cloud sync, multi-currency modeling, and 5 automated E2E test suites on Linux. |
| [**FYP-TraffiQuest**](https://github.com/HaiderSalim/FYP-TraffiQuest) | `React Native` · `REST APIs` · `SQL` · `C#` | Full-stack gamified road-safety simulation platform with user authentication, relational analytics schemas, interactive scenarios, and progress tracking. |

---

### Certifications & Engineering Community

- **Kubernetes Basics for DevOps** — KodeKloud *(Sep 2026 · Credential ID: `0MR6N05D9KOA`)*
- **Git Basics for DevOps** — KodeKloud *(Sep 2026 · Credential ID: `JJWU54ABUPBM`)*
- **Introduction to Network Automation** — Cisco Learning & Certifications *(Sep 2026 · Credential ID: `M3OCJJXS0NJS`)*
- **Hackathons & Competitive Programming:** *UOL Innovation Olympiad 5.0* (Speed Programming, Feb 2025) · *"Out of Thin Air"* 48-Hour Rapid Prototyping Hackathon (Jun 2025) · **5th Place Overall**, *UCP 48-Hour Eco Simulation Jam*

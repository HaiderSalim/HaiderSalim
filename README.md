# Haider Salim

### Cloud, DevOps & Full-Stack Software Engineer · AWS · Kubernetes · Terraform · Python · TypeScript

[![Portfolio](https://img.shields.io/badge/Portfolio-haidersalim.netlify.app-3B82F6?style=flat-square&logo=netlify&logoColor=white)](https://haidersalim.netlify.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Haider_Salim-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/haider-salim/)
[![Email](https://img.shields.io/badge/Email-haidersalimkhawaja%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:haidersalimkhawaja@gmail.com)
[![Availability](https://img.shields.io/badge/Open_to-Global_Remote_%26_Relocation-1E293B?style=flat-square)](https://haidersalim.netlify.app/)

I build, deploy, and troubleshoot cloud-integrated backend services, automated **CI/CD** pipelines on **Linux**, and typed full-stack applications. Currently working as a **Software / Support Consultant at New Elevation**, operating across **AWS**, **Jenkins**, **Apache Kafka / Flink**, and enterprise relational databases for international clients.

- **Current Engineering Focus:** Cloud-native infrastructure (**AWS**, **Terraform**, **Kubernetes**), zero-root containerized microservices (**Docker**, **Caddy**), and typed backend/full-stack systems in **Python** and **TypeScript**.
- **Production Experience:** Executing **7–8 weekly multi-stage Linux CI/CD deployments** (1 Production code release, 1 Production Oracle ATG BCC deployment, and 5–6 Integration builds via **Jenkins** & **Git**), tuning Oracle SQL/PL-SQL & caching layers, and diagnosing live incidents via **AWS CloudWatch** and **Splunk Cloud**.
- **Global Collaboration & Languages:** Experienced working across international engineering teams (fluent in English; open to **remote worldwide and international relocation**). Actively learning Japanese (**JLPT N5 in Dec 2026**; targeting **JLPT N4/N3 in Jul 2027**).

---

### Core Architecture & Technical Stack

| Domain | Technologies & Practices |
| :--- | :--- |
| **Cloud, IaC & Containers** | AWS (`EC2`, `ECS Fargate`, `Lambda`, `S3`, `VPC`, `Step Functions`, `CloudWatch`, `DynamoDB`, `MSK`) · Terraform (`IaC`) · Docker · Kubernetes (`Kustomize`, `HPA` · *KodeKloud Certified*) · Linux / Unix CLI |
| **CI/CD & Observability** | GitHub Actions · Jenkins · Git Workflows · Caddy · Prometheus (`/metrics`) · Splunk Cloud · AWS CloudWatch · Maestro E2E |
| **Backend & Distributed Systems** | Python (`FastAPI`, `Django / DRF`) · Java (`Servlets`, `JSP`) · RESTful API Design · Apache Kafka · Apache Flink · Server-Side Caching |
| **Frontend & Cross-Platform** | TypeScript · React · React Native (`Expo Router`) · Zustand · Tailwind CSS · Semantic HTML5 / CSS3 |
| **Data & Automation** | PostgreSQL (`Supabase`) · Oracle Database (`SQL / PL-SQL`) · DynamoDB · MySQL · MongoDB · scikit-learn · Playwright · BeautifulSoup |

---

### End-to-End Delivery & Runtime Topology

```mermaid
flowchart LR
    subgraph Client["Typed Client Layer"]
        UI["React & TypeScript (Zustand)"]
    end

    subgraph Runtime["Private Container & Stream Layer"]
        Edge["Caddy / AWS ALB (TLS 1.3)"]
        API["FastAPI / Java Services (Fargate & K8s)"]
        Stream["Event Streams (Kafka / Flink)"]
        DB[("PostgreSQL · DynamoDB · Oracle")]
    end

    subgraph Infra["IaC, CI/CD & Telemetry (Linux / AWS)"]
        CICD["GitHub Actions · Jenkins · E2E Gates"]
        IaC["Terraform & Kubernetes Kustomize"]
        Obs["Prometheus · CloudWatch · Splunk"]
    end

    UI -->|HTTPS| Edge --> API
    API --> DB
    API --> Stream
    CICD -->|Immutable SHA Rollout| IaC -.-> Runtime
    Runtime -.->|JSON Logs & /metrics| Obs
```

---

### Selected Repositories (All CI Verified)

| Project | CI | Stack | Architecture Highlights |
| :--- | :---: | :--- | :--- |
| [**NimbusOps**](https://github.com/HaiderSalim/NimbusOps) | [![CI](https://github.com/HaiderSalim/NimbusOps/actions/workflows/ci.yml/badge.svg)](https://github.com/HaiderSalim/NimbusOps/actions/workflows/ci.yml) | `AWS` · `Terraform` · `Kubernetes` · `Docker` · `FastAPI` · `TypeScript` | Private-subnet AWS ECS Fargate + NAT Terraform stack, hardened Kubernetes (`Kustomize` + `HPA`) manifests, `boto3` DynamoDB adapter, Prometheus `/metrics`, Caddy proxy, ADRs, and live Docker Compose smoke-tested CI. |
| [**JobPulse**](https://github.com/HaiderSalim/JobPulse) | [![CI](https://github.com/HaiderSalim/JobPulse/actions/workflows/ci.yml/badge.svg)](https://github.com/HaiderSalim/JobPulse/actions/workflows/ci.yml) | `Python` · `Docker` · `GitHub Actions` · `scikit-learn` · `Linux` | Containerized 2,300+ line job ingestion & NLP pipeline with TF-IDF cosine-similarity ranking, mocked HTTP parser unit tests, and automated in-container CI verification. |
| [**AtlasLens**](https://github.com/HaiderSalim/AtlasLens) | [![CI](https://github.com/HaiderSalim/AtlasLens/actions/workflows/ci.yml/badge.svg)](https://github.com/HaiderSalim/AtlasLens/actions/workflows/ci.yml) | `TypeScript` · `React 19` · `Expo Router` · `Zustand` · `Supabase` · `Maestro` | Offline-first relocation & cost-of-living analytics engine with local state hydration, PostgreSQL cloud sync, multi-currency modeling, and 5 Maestro E2E test suites verified in CI. |
| [**FYP-TraffiQuest**](https://github.com/HaiderSalim/FYP-TraffiQuest) | — | `C#` · `Unity` · `OOP State Machines` | Final Year Capstone — 5-module interactive road-safety traffic simulation featuring scenario state controllers, raycast hazard detection, and learner progression tracking. |

---

### Credentials & Engineering Community

- **Kubernetes for DevOps** — KodeKloud *(Credential ID: `0MR6N05D9KOA`)*
- **Introduction to Network Automation** — Cisco *(Credential ID: `M3OCJJXS0NJS`)*
- **Hackathons & Competitive Programming:** *UOL Innovation Olympiad 5.0* (Speed Programming, Feb 2025) · *"Out of Thin Air"* 48-Hour Rapid Prototyping Hackathon (Jun 2025) · **5th Place Overall**, *UCP 48-Hour Eco Simulation Jam*

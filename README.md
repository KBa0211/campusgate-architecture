# CampusGate Architecture and G1 Gate Repository

Pre-launch architecture documentation and repository governance testbed for CampusGate, a cloud-based access control system (ACS) designed for the KBTU main building pilot.

Note: This repository stores the logical architecture diagram-as-code and branch-protection verification for Security Gate G1. It does not contain deployed application source code, production secrets, or personal data.

## Project Scope

CampusGate replaces static cards, shared QR codes, and slow biometric checks with short-lived, single-use QR passes (20-second TTL) validated server-side.

## Architecture and Security Zones

Dashed zone borders represent trust boundaries. The standalone Mermaid source is stored in [`architecture.mmd`](./architecture.mmd).

```mermaid
%%{init: {"theme": "default", "themeVariables": {"lineColor": "#222222", "edgeLabelBackground": "#ffffff", "primaryTextColor": "#111111"}}}%%
flowchart LR
    subgraph Z1["Zone 1: External / Edge"]
        direction TB
        STU["Student Smartphones<br/>Android 13/14, iOS 17/18<br/>20s Dynamic QR"]
        GRD["Guard Scanner Phones<br/>Android 13/14<br/>No local photo cache (C1)"]
        GST["Guest Pass Clients<br/>SMS / email expiring link"]
        WAF["Public WAF + Load Balancer<br/>TLS termination, rate limits"]
    end

    subgraph Z2["Zone 2: DMZ (10.10.0.0/24)"]
        GW["API Gateway<br/>Reverse proxy, allowlisted routes"]
    end

    subgraph Z3["Zone 3: Internal (10.10.1.0/24)"]
        direction TB
        API1["cg-api-01<br/>Ubuntu 24.04 LTS<br/>2 vCPU / 4 GB"]
        API2["cg-api-02<br/>Ubuntu 24.04 LTS<br/>2 vCPU / 4 GB"]
    end

    subgraph Z4["Zone 4: Data (10.10.2.0/24)"]
        direction TB
        PG[("cg-db-01<br/>Managed PostgreSQL 16<br/>users, access_history")]
        RED[("Redis Token Store<br/>20s TTL, atomic use (I1)")]
    end

    subgraph EG["Controlled Egress"]
        direction TB
        SMS["SMS / OTP Gateway"]
        BAK[("Backup Vault (KZ target)<br/>Encrypted, 30d, RPO 24h")]
        SEN["Sentry Error Tracking<br/>Planned, not connected"]
    end

    STU -->|"HTTPS TCP 443"| WAF
    GRD -->|"HTTPS TCP 443"| WAF
    GST -->|"HTTPS TCP 443"| WAF
    WAF -->|"Filtered HTTPS"| GW
    GW -->|"Approved API calls"| API1
    GW -->|"Approved API calls"| API2
    API1 -->|"TCP 5432"| PG
    API2 -->|"TCP 5432"| PG
    API1 -->|"TCP 6379"| RED
    API2 -->|"TCP 6379"| RED
    API1 -.->|"Controlled egress"| SMS
    PG -.->|"Nightly snapshot"| BAK
    API2 -.->|"Planned, PII masked"| SEN

    classDef nodeBox fill:#ffffff,stroke:#222222,stroke-width:1.2px,color:#111111
    classDef plannedBox fill:#ffffff,stroke:#666666,stroke-width:1.2px,stroke-dasharray: 3 3,color:#222222
    class STU,GRD,GST,WAF,GW,API1,API2,PG,RED,SMS,BAK nodeBox
    class SEN plannedBox

    style Z1 fill:#fafafa,stroke:#333333,stroke-width:1.5px,stroke-dasharray: 5 5,color:#111111
    style Z2 fill:#f1f1f1,stroke:#333333,stroke-width:1.5px,stroke-dasharray: 5 5,color:#111111
    style Z3 fill:#e7e7e7,stroke:#222222,stroke-width:1.5px,stroke-dasharray: 5 5,color:#111111
    style Z4 fill:#dcdcdc,stroke:#111111,stroke-width:2px,stroke-dasharray: 5 5,color:#111111
    style EG fill:#ffffff,stroke:#666666,stroke-width:1.2px,stroke-dasharray: 3 3,color:#111111
```

| Zone | Subnet | Components | Exposure and Permitted Flows |
| :--- | :--- | :--- | :--- |
| Zone 1: External / Edge | Public | Student and guard smartphones (Android 13/14, iOS 17/18), Guest clients, Public WAF + Load Balancer | Inbound HTTPS TCP 443 only; no local student photo cache on guard phones (C1) |
| Zone 2: DMZ | `10.10.0.0/24` | API Gateway | Receives filtered traffic from Edge; forwards allowlisted routes to Internal |
| Zone 3: Internal | `10.10.1.0/24` | `cg-api-01`, `cg-api-02` (Ubuntu Server 24.04 LTS, 2 vCPU / 4 GB) | Private application tier; controlled egress to SMS/OTP gateway |
| Zone 4: Data | `10.10.2.0/24` | `cg-db-01` (Managed PostgreSQL 16), Redis token store | No public access; TCP 5432 and TCP 6379 only from API tier; nightly encrypted snapshots (30-day retention, KZ target) |

Sentry error tracking is marked as planned and remains disconnected until PII masking passes synthetic-event testing.

## DevSecOps Gates Status

| Gate | Requirement | Status | Owner |
| :--- | :--- | :--- | :--- |
| G1 | Require pull request and 1 independent approval before merging into `main` | Active in this documentation testbed (not yet enforced on application code) | N. Kenzhiyeva |
| G2 | Secret scanning blocks committed credentials | Planned (not yet configured) | D. Kushekov |
| G3 | Critical dependency vulnerability check blocks release | Planned (not yet configured) | N. Kenzhiyeva |

## Team

- Nazerke Kenzhiyeva: Backend (API, PostgreSQL, Redis, backups, control I1)
- Kazhymukhan Kalauov: Project Management / Product Owner (backlog, offboarding, incident lead)
- Batyrkhan Kosherbay: Business Analysis (requirements, guest rules, compliance, R4)
- Diyar Kushekov: QA / Security (scanner security, network checks, control C1)
- Ainara Askhatova: Frontend (student, scanner, and admin interfaces, R1)
Test PR for G1 gate verification.

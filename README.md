# Restful Booker Platform

A microservices-based Bed and Breakfast booking platform built for exploring and testing web service architectures, API integration, and test automation strategies.

[![Dependabot Governance](https://github.com/jsoehner/restful-booker-platform-trunk/actions/workflows/dependabot-governance.yml/badge.svg)](https://github.com/jsoehner/restful-booker-platform-trunk/actions/workflows/dependabot-governance.yml)
[![SBOM & CBOM](https://github.com/jsoehner/restful-booker-platform-trunk/actions/workflows/sbom-cbom.yml/badge.svg)](https://github.com/jsoehner/restful-booker-platform-trunk/actions/workflows/sbom-cbom.yml)
[![Security Testing](https://github.com/jsoehner/restful-booker-platform-trunk/actions/workflows/security-testing.yml/badge.svg)](https://github.com/jsoehner/restful-booker-platform-trunk/actions/workflows/security-testing.yml)

---

## How It Works

![How Restful Booker Platform Works](docs/assets/how-it-works.jpg)

```mermaid
flowchart LR
    Client["Browser / E2E Tests / API Clients"] -->|HTTP| Assets["Assets Frontend & API Proxy<br/>(Next.js 16 + React 19 :80 / :8080)"]

    Assets -->|/auth| Auth["Auth Service (:3004)<br/>Spring Boot + H2"]
    Assets -->|/booking| Booking["Booking Service (:3000)<br/>Spring Boot + H2"]
    Assets -->|/room| Room["Room Service (:3001)<br/>Spring Boot + H2"]
    Assets -->|/report| Report["Report Service (:3005)<br/>Spring Boot + H2"]
    Assets -->|/branding| Branding["Branding Service (:3002)<br/>Spring Boot + H2"]
    Assets -->|/message| Message["Message Service (:3006)<br/>Spring Boot + H2"]

    subgraph Gov["Automated Repo Governance & CI"]
        direction TB
        G1["Dependabot Governance<br/>(jsi-depend-manager: 7d cooldown, alert gate, auto-merge)"]
        G2["SBOM / CBOM & PQC Audit<br/>(jsi-bom-actions)"]
        G3["Security Scanning<br/>(Semgrep, Gitleaks, Trivy, SHA-pinned Actions)"]
    end
```

### Service Architecture

| Service | Directory | Port | Stack | Responsibility |
| :--- | :--- | :---: | :--- | :--- |
| **Assets UI & Proxy** | [`assets/`](assets/) | `80` (`3003` dev / `8080` local) | Next.js 16, React 19, TypeScript | Guest & admin web UI and reverse proxy to backend APIs |
| **Auth** | [`auth/`](auth/) | `3004` | Java 21, Spring Boot, H2 | Admin authentication and session token validation |
| **Booking** | [`booking/`](booking/) | `3000` | Java 21, Spring Boot, H2 | Room reservation CRUD and availability checks |
| **Room** | [`room/`](room/) | `3001` | Java 21, Spring Boot, H2 | Room inventory, pricing, and amenities |
| **Branding** | [`branding/`](branding/) | `3002` | Java 21, Spring Boot, H2 | Hotel name, contact details, map coordinates, and theme |
| **Report** | [`report/`](report/) | `3005` | Java 21, Spring Boot, H2 | Aggregated booking calendar and occupancy reports |
| **Message** | [`message/`](message/) | `3006` | Java 21, Spring Boot, H2 | Guest contact inquiries and admin inbox |

---

## Requirements

- **JDK** 21.0.5 or higher (tested with JDK 21)
- **Maven** 3.6.3+
- **Node.js** 22.14.0+ and **npm** 10.9.2+

## Building Locally

1. Clone the repository and navigate to the root folder:
   ```bash
   git clone https://github.com/jsoehner/restful-booker-platform-trunk.git
   cd restful-booker-platform-trunk
   ```
2. Build and start all services (the first run downloads Maven and npm dependencies):
   - **macOS / Linux:** `bash build_locally.sh`
   - **Windows:** `build_locally.cmd`
3. Open `http://localhost:8080` in your browser.

## Running Locally

Once built at least once, you can start the platform without rebuilding:

- **macOS / Linux:**
  - Without end-to-end checks: `bash run_locally.sh`
  - With end-to-end checks: `bash run_locally.sh -e true`
- **Windows:**
  - Without end-to-end checks: `run_locally.cmd`
  - With end-to-end checks: `run_locally.cmd true`

### Default Admin Credentials

- **Username:** `admin`
- **Password:** `password`

## Development & Testing

Each service folder contains its own README with service-specific build and API details.

- **Run a single Maven service's tests:**
  ```bash
  cd booking && mvn test -Drevision=0
  ```
- **Run frontend unit tests:**
  ```bash
  cd assets && npm test -- --watchAll=false
  ```

---

## Security, Dependency & Supply Chain Governance

All GitHub Actions workflows in [`.github/workflows/`](.github/workflows/) are pinned to immutable 40-character commit SHAs and enforce multi-layer security scanning (Gitleaks, Semgrep SAST, and Trivy) via [`.github/workflows/security-testing.yml`](.github/workflows/security-testing.yml).

### Dependabot Governance (`jsi-depend-manager`)

This repository integrates [`jsoehner/jsi-depend-manager`](https://github.com/jsoehner/jsi-depend-manager) ([`.github/workflows/dependabot-governance.yml`](.github/workflows/dependabot-governance.yml)) to validate [`.github/dependabot.yml`](.github/dependabot.yml) with 7-day supply-chain cooldowns (Semgrep CWE-829) across all 5 ecosystems (`github-actions`, `docker`, `docker-compose`, `maven`, `npm`), report severity-tiered Dependabot security alerts (`alert-gate`), and auto-merge passing `minor`/`patch` updates (`auto-merge`).

- **Learn More:** [jsoehner/jsi-depend-manager](https://github.com/jsoehner/jsi-depend-manager)

### SBOM, CBOM & PQC Governance (`jsi-bom-actions`)

This repository integrates [`jsoehner/jsi-bom-actions`](https://github.com/jsoehner/jsi-bom-actions) ([`.github/workflows/sbom-cbom.yml`](.github/workflows/sbom-cbom.yml)) for automated Software Bill of Materials (SBOM), Cryptographic Bill of Materials (CBOM), and Post-Quantum Cryptography (PQC) readiness auditing.

- **Latest Audit Report:** [`docs/security/CRYPTOGRAPHIC_AUDIT.md`](docs/security/CRYPTOGRAPHIC_AUDIT.md)
- **Learn More:** [jsoehner/jsi-bom-actions](https://github.com/jsoehner/jsi-bom-actions)

---

## Architectural Decision Records (ADRs)

Key architectural decisions governing this repository's security, supply chain, and cryptography strategy are documented under [`docs/adr/`](docs/adr/):

- [**ADR-0001: Automated SBOM and CBOM Supply Chain Governance Pipeline**](docs/adr/0001-automated-sbom-cbom-supply-chain-governance.md) — Context, alternatives considered, decision rationale, and downstream consequences for adopting automated dual-engine SBOM/CBOM scanning, AST call-site analysis, and CI gate verification.

*Last reviewed: 2026-12-06*

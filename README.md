# ARVE
### Adaptive Remediation & Verification Engine

<p align="center">
  <img src="https://github.com/user-attachments/assets/2b42e2ed-106f-4df2-99ba-a4edd69546f9" alt="ARVE application preview" width="100%" />
</p>

<p align="center">
  <strong>Application security analysis and code intelligence for modern software repositories.</strong>
  <br />
  Bring dependency risks, leaked secrets, static-analysis findings, code context, and remediation guidance into one workflow.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white" alt="Python 3.12+" />
  <img src="https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19" />
  <img src="https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/PostgreSQL-Neon-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-isolated%20scanners-2496ED?logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Celery-Redis-37814A?logo=celery&logoColor=white" alt="Celery and Redis" />
</p>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#capabilities">Capabilities</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="docs/HOW_TO_RUN.md">Setup guide</a>
</p>

---

## Overview

Security tools often produce fragmented outputs: dependency advisories in one place, secret findings in another, and static-analysis alerts in separate formats. That makes it harder to understand the overall risk of a repository and decide what to fix first.

**ARVE (Adaptive Remediation & Verification Engine)** brings these signals into a unified application-security workflow. It ingests a repository snapshot, runs isolated security-analysis engines, normalizes their findings, connects alerts to source-code context, and generates an executive-oriented assessment with remediation guidance.

The project is designed to make security findings easier to inspect and act on—not to replace developer review or guarantee that a codebase is vulnerability-free.

## Platform preview

### Executive security assessment

The reporting workflow summarizes findings into a security posture view, highlights risk distribution and remediation priorities, and supports PDF and Markdown export. A deterministic fallback can produce an assessment when an external AI provider is unavailable.

<p align="center">
  <img src="https://github.com/user-attachments/assets/7ef5bb18-6fb4-48ec-b32f-982215e0e4e5" alt="ARVE executive security assessment" width="92%" />
</p>

### Repository ingestion

Repository ingestion captures commit metadata, analyzes source files, detects languages and frameworks, and computes content fingerprints for the ingested snapshot.

<p align="center">
  <img src="https://github.com/user-attachments/assets/908f08fc-4557-45d9-949a-7918b50cc9fd" alt="ARVE repository ingestion overview" width="92%" />
</p>

### Security findings

Findings from supported scanners are normalized into a common view with affected locations, package or rule context, remediation information where available, and access to underlying evidence.

<p align="center">
  <img src="docs/screenshots/security-findings.png" alt="ARVE security findings interface" width="92%" />
</p>

## Capabilities

### Multi-engine security analysis

| Engine | Focus | Role in ARVE |
|---|---|---|
| [OSV-Scanner](https://github.com/google/osv-scanner) | Software composition analysis | Identifies known vulnerabilities in supported dependency manifests and lockfiles |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Secret detection | Detects credentials and other secret-like material; ARVE redacts detected secret values during processing |
| [Semgrep](https://github.com/semgrep/semgrep) | Static application security testing | Applies configured rules for security-relevant code patterns |
| [CodeQL](https://codeql.github.com/) | Deep static analysis | Runs the configured CodeQL analysis and consumes SARIF results |

Scanner execution is containerized. The repository documents isolation controls including read-only source mounts, disabled network access for scanner containers, non-root execution, resource limits, and execution timeouts.

### Code intelligence

ARVE includes an in-house, multi-language parsing and code-intelligence subsystem. It extracts source-level symbols and relationships to provide more context around security findings.

- Parses Python, JavaScript, TypeScript, Java, PHP, and Go.
- Extracts functions, methods, classes, and imports.
- Detects supported framework routes and intra-project calls.
- Resolves selected cross-file references conservatively.
- Associates findings with enclosing code symbols when a reliable match is available.

### Unified findings

Scanner outputs are mapped into a canonical finding model so results from different tools can be presented and queried consistently.

- Common finding representation across engines.
- Deterministic SHA-256 fingerprints for stable finding identity.
- Evidence and source-location context.
- Partial-scan handling so a failed scanner does not discard successful engine results.

### Assessment and remediation workflow

- AI-assisted executive assessment using configured Groq and Google Gemini integrations.
- Deterministic rule-based report fallback when an external provider is unavailable.
- Risk summaries and remediation priorities.
- PDF and Markdown report exports.

AI-generated content is an aid to triage and communication. Validate remediation advice and security conclusions against source code and scanner evidence.

## Architecture

At a high level, ARVE follows this pipeline:

```mermaid
flowchart TB
    A[Repository source] --> B[Ingestion and snapshot]
    B --> C[Isolated security scanners]
    B --> D[Code intelligence engine]
    C --> E[Finding normalization]
    D --> F[Symbol and code context]
    E --> G[(PostgreSQL)]
    F --> G
    G --> H[Assessment and report generation]
    H --> I[React dashboard]
    I --> J[PDF / Markdown export]
```

### Main components

| Component | Responsibility |
|---|---|
| React + TypeScript frontend | Repository views, scan workflow, findings, code intelligence, and reports |
| FastAPI backend | API endpoints and application services |
| Ingestion subsystem | Repository retrieval, source filtering, and snapshot metadata |
| Scanner runner | Containerized execution and scanner artifact collection |
| AST engine | Multi-language parsing and source-context extraction |
| Normalization layer | Maps scanner output into the canonical finding model |
| PostgreSQL | Persists projects, analysis runs, and findings |
| Celery + Redis | Executes analysis jobs outside the HTTP request lifecycle |
| Report services | AI-assisted synthesis and deterministic fallback |

## Technology stack

| Area | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite |
| Backend | Python 3.12+, FastAPI |
| Data layer | PostgreSQL, SQLAlchemy, Alembic |
| Background jobs | Celery, Redis |
| Security analysis | OSV-Scanner, Gitleaks, Semgrep, CodeQL |
| Isolation | Docker |
| AI integrations | Groq, Google Gemini |
| Artifact storage | Backblaze B2 / S3-compatible storage |

## Getting started

For the complete setup—including Docker configuration, environment variables, worker startup, and troubleshooting—see **[docs/HOW_TO_RUN.md](docs/HOW_TO_RUN.md)**.

### Prerequisites

- Python 3.12 or newer
- Node.js 20 or newer and npm
- Docker Engine (for containerized scanner execution)
- Redis 7.x
- PostgreSQL database
- API credentials for any external services you enable

### 1. Clone the repository

```bash
git clone https://github.com/IshanG2111/ARVE.git
cd ARVE
```

### 2. Configure environment

Create the backend environment file from the provided example:

```bash
cp backend/.env.example backend/.env
```

Configure the values required by your environment, including the database connection, application secret, Redis connection, and optional AI and object-storage credentials.

Create the frontend environment file:

```bash
cat > frontend/.env <<'EOF'
VITE_API_URL=http://127.0.0.1:8000
EOF
```

Do not commit real credentials. Keep local environment files out of version control.

### 3. Start the application

The repository includes a unified development launcher:

```bash
python run.py
```

For manual service startup and the exact worker/backend/frontend commands, follow [docs/HOW_TO_RUN.md](docs/HOW_TO_RUN.md).

### 4. Open the frontend

The documented local frontend URL is:

```text
http://localhost:5173
```

## Testing

The repository includes backend tests for core services, scanner mappings, AST functionality, and report generation.

Run the backend test suite:

```bash
pytest backend/tests/ -v
```

Run the frontend production build:

```bash
cd frontend
npm install
npm run build
```

Use the setup guide for environment-specific test prerequisites.

## Security and privacy considerations

ARVE handles source code and security-sensitive scan output. When operating it:

- Use dedicated credentials with the minimum permissions required.
- Keep API keys and database credentials in environment variables or a secret manager.
- Review repository access and data-retention settings before scanning private code.
- Treat scanner output and AI-generated recommendations as inputs for human review.
- Keep scanner images and dependencies updated.
- Do not expose scan artifacts or reports publicly unless intended.

The scanner execution configuration includes isolation measures, and Gitleaks findings are redacted during processing. These controls reduce exposure but should not be interpreted as a guarantee of complete security.

## Project documentation

Further engineering detail lives in the repository:

| Document | What it covers |
|---|---|
| [Local setup and operations](docs/HOW_TO_RUN.md) | Running services and troubleshooting |
| [System design](docs/ARVE_DESIGN.md) | High-level design and subsystem boundaries |
| [Architecture decisions](docs/decisions.md) | Recorded architectural decisions |
| [Security engine](docs/SECURITY_ENGINE.md) | Scanner and finding pipeline details |
| [Development plan](docs/ARVE_DEVELOPMENT_PLAN.md) | Development phases and planned work |
| [AST handoff](docs/AST_HANDOFF.md) | Code-intelligence subsystem notes |

## Scope and limitations

ARVE aggregates the output of configured security engines and adds source-code context. Its coverage depends on the repository contents, enabled scanners, scanner rules and versions, language support, and runtime configuration.

- A clean scan does not prove that a repository is secure.
- Static-analysis results can include false positives and false negatives.
- Code-context resolution is conservative; some relationships may remain unresolved.
- AI-generated summaries and remediation suggestions require human verification.
- Some integrations require external services and valid credentials.

## License

Check the repository's [LICENSE](LICENSE) file for the terms that apply to this project.

---

<p align="center">
  <sub>ARVE — turning fragmented security signals into a clearer remediation workflow.</sub>
</p>

---
layout: home

hero:
  name: "BPMN Architect"
  text: "Collaborative BPMN 2.0 Process Modeler & Gateway"
  tagline: "Decoupled client-side static web modeler with headless Python persistence, cooperative soft-locking, and Kroki-style SVG rendering."
  image:
    src: /logo.svg
    alt: BPMN Architect Logo
  actions:
    - theme: brand
      text: Getting Started
      link: /getting-started
    - theme: alt
      text: System Architecture
      link: /architecture
    - theme: alt
      text: Explore REST API
      link: /developer-guide

features:
  - title: Zero-Backend Static UI
    details: Fully decoupled client web platform. Runs on any static file server (IIS, Nginx, GitHub Pages) without server-side execution runtimes.
  - title: Dual-Save Persistence
    details: Atomically writes both validated BPMN 2.0 XML and pre-rendered vector SVG to disk, enabling high-availability static rendering.
  - title: Kroki-Style SVG Rendering
    details: Direct SVG image endpoint (GET /api/diagram/{id}/svg) for seamless embedding into wikis, Confluence, and Jira.
  - title: Cooperative Soft-Locking & Final Governance
    details: Real-time collaborator presence, heartbeats, public/private visibility, and "Marked as Final" edit protection with audit trails.
  - title: Hybrid IIS + LDAPS & SQL Indexing
    details: Seamless Windows SSO identity resolution against Active Directory groups, backed by SQLite or SQL Server indexing and virtual folders.
  - title: Presentation & Annotation Mode
    details: Fullscreen /embed/ mode with laser pointer, pan/zoom-synced freehand drawing, gridlines, and live validation checks.
---

## How BPMN Architect Works

BPMN Architect separates the static browser client from the headless Python API service, combining high-availability file storage with SQL indexing and enterprise directory authentication:

```mermaid
flowchart TD
    User["Staff Browser"] -->|"Static UI (/, /view/, /edit/, /embed/)"| Client["bpmn-architect-ui<br/>(Zero-Backend Static App)"]
    Client -->|"REST, Soft-Locks & Dual-Save"| Service["bpmn-architect-service<br/>(Headless FastAPI Service)"]
    Client -.->|"Offline Static Fallback"| Storage[("Diagram Filestore<br/>{id}.bpmn & {id}.svg")]
    Service -->|"Atomic Disk Writes"| Storage
    Service -->|"Index, Folders & Audit Logs"| DB[("SQL Database<br/>SQLite / SQL Server")]
    Service -->|"LDAPS Group & Profile Lookup"| AD["Active Directory / LDAPS"]
    ThirdParty["External Systems<br/>(Wikis, Jira, SharePoint)"] -->|"GET /api/diagram/{id}/svg"| Service
```

- **[bpmn-architect-ui](https://github.com/unfoundry/bpmn-architect-ui)**: Responsive static web application featuring Bootswatch Lumen styling, virtual folder navigation (`/#/folder`), searchable blocks & layouts, branching conditions, and `/embed/` presentation & annotation mode.
- **[bpmn-architect-service](https://github.com/unfoundry/bpmn-architect-service)**: Headless FastAPI microservice handling XXE/XSS sanitization, atomic dual-save persistence, SQLite/SQL Server indexing, soft-locks, hybrid IIS + LDAPS identity, and `/admin` governance.
- **[bpmn-architect-docs](https://github.com/unfoundry/bpmn-architect-docs)**: Interactive, searchable VitePress documentation portal.


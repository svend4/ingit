# InGit: Integrated Git Platform

**Offline-First Platform Unifying Version Control, Project Management, Documentation, and Finance**

[![License: AGPL v3](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](LICENSE)
[![Status: Planning/Development](https://img.shields.io/badge/Status-Planning%20Phase-orange.svg)]()
[![Tech Stack: Python 3.11+, React, TypeScript](https://img.shields.io/badge/Tech-Python%20%7C%20React%20%7C%20TypeScript-blue.svg)]()

---

## 📖 Table of Contents

- [Project Overview](#-project-overview)
- [Core Problem & Solution](#-core-problem--solution)
- [Key Features](#-key-features)
- [Quick Start](#-quick-start)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Design Philosophy](#-design-philosophy)
- [Installation & Development](#-installation--development)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [FAQ & Troubleshooting](#-faq--troubleshooting)
- [Comparisons with Alternatives](#-comparisons-with-alternatives)

---

## 🎯 Project Overview

**InGit** (Integrated Git) is an ambitious, comprehensive platform designed to consolidate the fragmented tools typically used in software development and team management:

- 🔄 **Version Control**: Git-based source code management
- 📋 **Project Management**: Kanban boards, Gantt charts, task tracking
- 📚 **Documentation**: Integrated wiki, knowledge base, decision logs
- 💰 **Financial Accounting**: Project budgets, time tracking, cost allocation
- 🔐 **Data Security**: End-to-end encryption, local-first storage, zero-knowledge architecture

### The Core Differentiator: Offline-First Architecture

Unlike GitHub, GitLab, Jira, Confluence, and other cloud-dependent solutions, **InGit runs completely autonomously** on:

- 💻 Personal computers (Windows, macOS, Linux)
- 🏠 Home NAS (network-attached storage)
- 🏢 Corporate servers (on-premises)
- ☁️ Optional cloud with encrypted sync

**No internet required. All data stored locally. No vendor lock-in.**

### Why Now?

The current tools ecosystem forces teams to:
1. Use GitHub/GitLab for code
2. Use Jira/Linear for tasks
3. Use Confluence/Notion for documentation
4. Use Asana/Monday.com for project planning
5. Use Toggl/Harvest for time tracking
6. Use spreadsheets or QuickBooks for finance

**InGit consolidates all five into one coherent system**, with Git as the foundational layer.

---

## 🔄 Core Problem & Solution

### The Problem: Tool Fragmentation

| Need | Tool | Cloud-Dependent | Cost/Month | Integration | Data Silos |
|------|------|-----------------|-----------|-------------|-----------|
| Code | GitHub/GitLab | Yes ☁️ | $0–21 | Good | Separated from tasks |
| Tasks | Jira/Linear | Yes ☁️ | $5–25 | Fair | Separated from docs |
| Docs | Confluence/Notion | Yes ☁️ | $0–10 | Poor | Separated from code |
| Planning | Asana/Monday | Yes ☁️ | $10–30 | Poor | Separated from tasks |
| Time | Toggl/Harvest | Yes ☁️ | $5–20 | None | Siloed |
| Finance | QuickBooks/Xero | Yes ☁️ | $15–40 | None | Completely separate |
| **Total** | **~6 subscriptions** | **100% dependent** | **$35–146** | **Fragmented** | **Critical** |

### The Solution: Unified Local-First Platform

InGit consolidates everything into **one platform**:

```
┌─────────────────────────────────────────────────┐
│          InGit Platform (Offline-First)          │
├─────────────────────────────────────────────────┤
│                                                  │
│  ┌────────────────────────────────────────┐    │
│  │ Git Monorepo                           │    │
│  │ (source code + metadata in YAML)       │    │
│  └────────────────────────────────────────┘    │
│                      ↓                           │
│  ┌────────────────────────────────────────┐    │
│  │ Metadata Layer (YAML in Git)           │    │
│  │ • Tasks (70_tasks/)                    │    │
│  │ • Docs (80_wiki/)                      │    │
│  │ • Finance (40_finance/)                │    │
│  │ • Timeline (20_timeline/)              │    │
│  └────────────────────────────────────────┘    │
│                      ↓                           │
│  ┌────────────────────────────────────────┐    │
│  │ Smart Indexing (SQLite)                │    │
│  │ • Full-text search                     │    │
│  │ • Relational queries                   │    │
│  │ • Real-time sync with Git              │    │
│  └────────────────────────────────────────┘    │
│                      ↓                           │
│  ┌────────────────────────────────────────┐    │
│  │ User Interface Layer                   │    │
│  │ • Desktop App (Electron + React)       │    │
│  │ • Web App (React SPA)                  │    │
│  │ • CLI Tools                            │    │
│  └────────────────────────────────────────┘    │
│                                                  │
└─────────────────────────────────────────────────┘

Optional:
  └─ Encrypted Cloud Sync (v2+)
  └─ Multi-device Synchronization
  └─ Team Collaboration Features
```

---

## ✨ Key Features

### 1. Metadata-as-Code Architecture

All structured data lives in **YAML files inside the Git repository**:

```yaml
# 70_tasks/task-042.yaml
type: task
id: TASK-042
title: "Implement OAuth2 authentication"
description: "Add OAuth2 support for Google and GitHub"
status: in_progress
priority: high
assignee: alice.smith
estimate_hours: 24
actual_hours: 18.5
labels: [backend, security, auth]
due_date: 2026-12-15
dependencies: [TASK-038, TASK-041]
acceptance_criteria:
  - "OAuth2 endpoints return valid tokens"
  - "User session persists across page reloads"
  - "Logout clears all tokens"
budget_minutes: 1440
spent_minutes: 1110
```

**Advantages**:
- ✅ Full Git history (who changed what, when, why)
- ✅ Mergeable across branches
- ✅ Reviewable in pull requests
- ✅ Queryable via SQLite index
- ✅ No proprietary database format

### 2. Dual-Storage Model

**Git**: Canonical version control (long-term storage, history)
**SQLite**: Fast queries, real-time indexes (search, relations)

```
Write:
  YAML file → Git commit → SQLite index

Read:
  SQLite query → Real-time results (with Git history links)

Sync:
  On pull/push → SQLite updated from Git
  On commit → Git canonical, SQLite secondary
```

### 3. Smart Folder Structure

```
project-name/
├── 00_inbox/              # Temporary files, quick notes
├── 10_profile/            # Project/team information, metadata
├── 20_timeline/           # Events log, audit trail, milestones
├── 30_documents/          # Official documents, specifications
├── 40_finance/            # Budget, invoices (encrypted)
├── 50_projects/           # Actual source code
├── 60_configs/            # Configuration files
├── 70_tasks/              # Task files (YAML)
├── 80_wiki/               # Knowledge base, decisions, runbooks
├── 90_exports/            # Exports from external systems
└── .ingit/                # System metadata, indexes, configs
```

Each folder has semantic meaning and storage strategy:
- `40_finance/` → Always encrypted
- `50_projects/` → Gitignored binaries, compiled code
- `70_tasks/` → Queryable in real-time
- `80_wiki/` → Searchable knowledge base

### 4. Git Hooks with Intelligence

Automatic validation and processing:

```bash
# Pre-commit hooks
✅ Validate YAML syntax in 70_tasks/ and 80_wiki/
✅ Enforce required fields (title, assignee, estimate_hours)
✅ Prevent large files (> 100 MB) in 50_projects/
✅ Sign commits (GPG)
✅ Encrypt sensitive files in 40_finance/

# Post-commit hooks
✅ Update SQLite indexes
✅ Generate reports (burndown, budget overruns)
✅ Send notifications (task assigned, deadline near)
✅ Sync with time tracking systems (optional)

# Post-merge hooks
✅ Resolve YAML conflicts (task reassignments, status changes)
✅ Regenerate project graphs (dependencies, burndown)
✅ Check for broken cross-references
```

### 5. Deployment Options

| Deployment | Use Case | Privacy | Collaboration | Cost |
|-----------|----------|---------|--------------|------|
| **Standalone Desktop** | Solo developer, freelancer | 🔒 Perfect | None | Free (open-source) |
| **Home NAS** | Small team, family business | 🔒 Perfect | Local network | Free + NAS hardware |
| **On-Premises Server** | Medium company (10-100 people) | 🔒 Excellent | LAN/VPN | Free + server |
| **Hybrid (Local + Cloud Backup)** | Mobile teams with sync needs | 🔒 Good | Cloud + local | Free + cloud storage |
| **Full Multi-Device** | Distributed teams, cloud-first | 🔐 Medium | Full | Free (self-hosted) |

### 6. Rich Query Language

SQLite FTS5 (Full-Text Search) for advanced queries:

```sql
-- Find high-priority tasks assigned to alice in December
SELECT id, title, status, estimate_hours
  FROM tasks
 WHERE priority = 'high'
   AND assignee = 'alice.smith'
   AND due_date BETWEEN '2026-12-01' AND '2026-12-31'
   AND status IN ('open', 'in_progress');

-- Find all documentation mentioning "OAuth" updated in past 30 days
SELECT title, path, updated_at
  FROM wiki
 WHERE content MATCH 'OAuth*'
   AND type = 'decision'
   AND updated_at > datetime('now', '-30 days');

-- Budget analysis: spending vs. estimate by project
SELECT project_id,
       SUM(estimate_hours) as estimated,
       SUM(actual_hours) as spent,
       ROUND(100.0 * SUM(actual_hours) / SUM(estimate_hours), 1) as pct_complete
  FROM tasks
 WHERE status != 'cancelled'
 GROUP BY project_id;
```

---

## 🚀 Quick Start

### For Evaluators / Researchers

1. **Read the Design Documents**:
   ```bash
   docs/METHODOLOGY.md         # Philosophy & architecture
   docs/DATABASE_SPEC.md       # Data model & schema
   docs/IMPLEMENTATION_PLAN.md # Roadmap & milestones
   docs/IDEAS_AND_PROPOSALS.md # Innovation ideas
   ```

2. **Understand the Folder Structure**:
   ```bash
   cat QUICKSTART.md            # Visual guide to 10 folders
   ls -la examples/             # Sample project structure
   ```

3. **Review Architecture Decisions**:
   - Why Git + SQLite (hybrid)?
   - Why YAML instead of JSON?
   - Why offline-first?
   - See: `docs/METHODOLOGY.md` (Architecture section)

### For Developers (Phase 1 MVP Setup)

```bash
# 1. Clone
git clone https://github.com/svend4/ingit.git
cd ingit

# 2. Install (Phase 1: basic setup)
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt

# 3. Run tests
python -m pytest tests/ -v

# 4. Start basic backend
python backend/main.py --port 8000
# Server listens on http://localhost:8000

# 5. Create a sample project
curl -X POST http://localhost:8000/api/projects \
  -H "Content-Type: application/json" \
  -d '{"name": "my-project", "type": "software"}'
```

### Common Commands (Phase 1)

```bash
# Project initialization
python -m ingit init my-project          # Create new project structure

# Validation
python -m ingit validate my-project      # Check YAML syntax, broken links

# Indexing
python -m ingit index my-project         # Build SQLite index

# Queries
python -m ingit query "my-project" \
  --type task \
  --status open \
  --assignee alice

# Export
python -m ingit export my-project --format json
python -m ingit export my-project --format csv --table tasks
```

---

## 🏗️ Architecture

### Technology Stack (Planned)

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Backend** | Python 3.11+ (FastAPI) | Async, type-safe, easy deployment |
| **Git Integration** | pygit2 (libgit2 C bindings) | Performant, lightweight Git operations |
| **Metadata Storage** | SQLite 3 | Zero-dependency, embedded, queryable |
| **Desktop UI** | Electron + React + TypeScript | Cross-platform, modern UX, offline support |
| **Web UI** | React SPA + TypeScript | Same codebase for web and desktop |
| **Encryption** | age or SQLCipher | Secure, auditable, standardized |
| **Testing** | pytest, Jest | Python + JavaScript coverage |

### Data Flow Diagram

```
┌──────────────────────────────────────────────────────────┐
│                   Desktop/Web UI (React)                 │
│        (Electron for desktop, SPA for browser)           │
└─────────────────────────┬──────────────────────────────┘
                           │
                    HTTP API (FastAPI)
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
   ┌────▼────┐        ┌────▼────┐       ┌────▼────┐
   │ Git Ops │        │ SQLite  │       │ File I/O│
   │(pygit2) │        │ Index   │       │(encrypt)│
   └────┬────┘        └────┬────┘       └────┬────┘
        │                  │                  │
        └──────────────────┼──────────────────┘
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
   ┌────▼─────┐      ┌────▼─────┐    ┌────▼─────┐
   │Local Dir │      │Git Repo  │    │Encrypted │
   │(50_...)  │      │(.git/)   │    │Files(40)*│
   └──────────┘      └──────────┘    └──────────┘

Legend:
- UI: User-facing layer
- API: REST endpoints
- Core: Business logic
- Storage: Persistent data (Git + SQLite + encrypted files)
```

### Component Architecture

```
backend/
├── core/
│   ├── git_operations.py      # Git manipulation (pygit2)
│   ├── yaml_validator.py      # YAML schema validation
│   ├── metadata_index.py      # SQLite indexing
│   └── encryption.py          # age/SQLCipher operations
├── api/
│   ├── projects.py            # Project management endpoints
│   ├── tasks.py               # Task CRUD + queries
│   ├── wiki.py                # Documentation endpoints
│   ├── finance.py             # Budget & expense endpoints
│   └── search.py              # Full-text search
├── models/
│   ├── task.py                # Task schema & validation
│   ├── document.py            # Document schema
│   └── transaction.py         # Financial transaction schema
└── utils/
    ├── git_hooks.py           # Pre/post-commit hooks
    ├── conflict_resolver.py    # Smart YAML merge
    └── report_generator.py     # Burndown, budget reports

frontend/
├── components/
│   ├── TaskBoard.tsx          # Kanban view
│   ├── Gantt.tsx              # Timeline view
│   ├── WikiEditor.tsx         # Markdown editor
│   └── FinanceTable.tsx       # Budget table
├── pages/
│   ├── Dashboard.tsx
│   ├── Projects.tsx
│   ├── Tasks.tsx
│   └── Wiki.tsx
└── utils/
    ├── git_client.ts          # Frontend Git integration
    └── api_client.ts          # API communication
```

---

## 📂 Project Structure

```
ingit/
├── backend/                       # FastAPI server
│   ├── app.py                     # FastAPI app setup
│   ├── main.py                    # Entry point
│   ├── requirements.txt           # Python dependencies
│   │
│   ├── core/                      # Business logic
│   │   ├── git_operations.py      # pygit2 wrapper
│   │   ├── metadata_index.py      # SQLite operations
│   │   ├── yaml_validator.py      # YAML schema
│   │   └── encryption.py          # Crypto (age/SQLCipher)
│   │
│   ├── api/                       # FastAPI endpoints
│   │   ├── projects.py            # /api/projects/*
│   │   ├── tasks.py               # /api/tasks/* (Q1–Q4 queries)
│   │   ├── wiki.py                # /api/wiki/* (docs)
│   │   ├── finance.py             # /api/finance/* (budget)
│   │   ├── search.py              # /api/search (FTS5)
│   │   └── sync.py                # /api/sync/* (optional cloud)
│   │
│   ├── models/                    # Pydantic schemas
│   │   ├── task.py                # TaskSchema, TaskQuery
│   │   ├── document.py            # DocumentSchema
│   │   └── transaction.py         # FinancialTransaction
│   │
│   ├── utils/                     # Helpers
│   │   ├── git_hooks.py           # Hook templates
│   │   ├── conflict_resolver.py    # YAML merge strategies
│   │   └── report_generator.py     # Burndown, budget reports
│   │
│   └── migrations/                # Alembic (if using async SQL)
│       └── versions/              # Migration files
│
├── frontend/                      # React + TypeScript (Electron + Web)
│   ├── src/
│   │   ├── App.tsx                # Main component
│   │   │
│   │   ├── components/            # Reusable components
│   │   │   ├── TaskBoard.tsx      # Kanban board
│   │   │   ├── Gantt.tsx          # Timeline view
│   │   │   ├── WikiEditor.tsx     # Markdown editor
│   │   │   ├── FinanceTable.tsx   # Budget view
│   │   │   └── SearchBar.tsx      # Full-text search
│   │   │
│   │   ├── pages/                 # Page components
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Projects.tsx
│   │   │   ├── Tasks.tsx
│   │   │   └── Wiki.tsx
│   │   │
│   │   ├── utils/
│   │   │   ├── api_client.ts      # API communication
│   │   │   ├── git_client.ts      # Git operations (isomorphic-git)
│   │   │   └── storage.ts         # LocalStorage util
│   │   │
│   │   └── index.tsx              # React entry point
│   │
│   ├── public/
│   │   └── index.html             # HTML template
│   │
│   ├── package.json
│   ├── tsconfig.json
│   └── webpack.config.js
│
├── electron/                      # Electron main process (Phase 2)
│   ├── main.ts
│   ├── preload.ts
│   └── package.json
│
├── docs/                          # Documentation
│   ├── METHODOLOGY.md             # Design philosophy
│   ├── DATABASE_SPEC.md           # Data model
│   ├── IMPLEMENTATION_PLAN.md     # Roadmap & milestones
│   └── IDEAS_AND_PROPOSALS.md     # Innovation ideas
│
├── examples/                      # Sample projects
│   ├── example-startup/           # Startup project template
│   ├── example-oss/               # Open-source project
│   └── example-agency/            # Agency/freelance template
│
├── scripts/                       # Utility scripts
│   ├── init_project.py            # Create new project
│   ├── validate.py                # Check project health
│   └── migrate.py                 # Data migrations
│
├── tests/                         # Test suite
│   ├── test_git_ops.py            # Test Git operations
│   ├── test_metadata_index.py     # Test SQLite indexing
│   ├── test_yaml_validator.py     # Test schema validation
│   └── test_api/                  # API endpoint tests
│       ├── test_projects.py
│       ├── test_tasks.py
│       └── test_search.py
│
├── .github/                       # GitHub workflows
│   ├── workflows/
│   │   ├── test.yml               # Run tests on push
│   │   └── deploy.yml             # Build & package releases
│   └── CONTRIBUTING.md            # Contribution guidelines
│
├── Makefile                       # Build automation
├── docker-compose.yml             # Local dev environment
├── docker-compose.monitoring.yml  # Optional Prometheus/Grafana
│
├── QUICKSTART.md                  # Visual quick start guide
├── CHANGELOG.md                   # Version history
├── CONTRIBUTING.md                # How to contribute
├── LICENSE                        # AGPL v3
├── README.md                      # You are here (project root)
└── package.json                   # Node.js metadata
```

---

## 🎨 Design Philosophy

### Principle 1: Local-First, Cloud-Optional

**Local storage is primary.** Cloud is optional secondary.

```
Local InGit (Phase 1) → Can stand alone
                ↓
Local + Optional Cloud Backup (Phase 2) → Choose when to sync
                ↓
Multi-Device Sync (Phase 3+) → If and when needed
```

**Benefits**:
- Zero dependency on external services
- Full privacy by default
- Works offline indefinitely
- Can be air-gapped (no internet ever)
- Optional cloud for disaster recovery

### Principle 2: Metadata-as-Code

YAML in Git is *the canonical source* for all metadata.

```
✅ Queryable: SQLite indexes for fast search
✅ Versionable: Full history in Git
✅ Mergeable: Git handles conflicts naturally
✅ Auditable: Every change attributed (commit log)
✅ Reviewable: Pull request previews
✅ Portable: Export to any other system
```

### Principle 3: Minimal Dependencies

**Core InGit runs with only the Python standard library** (Phase 1):
- No ORM (use raw SQL)
- No external task queue (use subprocess)
- No proprietary protocols (use Git + HTTP)

Optional dependencies (Phase 2+):
- Encryption (age or SQLCipher)
- Cloud sync (AWS SDK, etc.)
- UI framework (Electron, React)

### Principle 4: One Command, Full Validation

```bash
python -m ingit validate project/
```

Checks everything in one pass:
- ✅ YAML syntax (all 70_tasks/, 80_wiki/, 40_finance/)
- ✅ Required fields (title, assignee, estimate_hours)
- ✅ Cross-references (task dependencies, wiki links)
- ✅ Git history integrity
- ✅ SQLite index consistency
- ✅ Encryption key availability (40_finance/)
- ✅ No orphaned files

---

## 💻 Installation & Development

### System Requirements

**Phase 1 (MVP)**:
- Python 3.11+
- Git 2.30+
- 100 MB disk space

**Phase 2 (Alpha)**:
- Node.js 18+
- Electron build tools

**Phase 3+ (Production)**:
- PostgreSQL 13+ (optional, for teams)
- Kubernetes (optional, for large deployments)

### Development Setup

```bash
# Clone repository
git clone https://github.com/svend4/ingit.git
cd ingit

# Backend setup
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
pip install -r requirements-dev.txt  # For testing

# Frontend setup (Phase 2+)
cd frontend
npm install

# Run tests
pytest backend/tests/ -v
npm test  # (after Phase 2)

# Start dev server
python backend/main.py --debug
npm run dev  # (after Phase 2)
```

### Docker Development Environment

```bash
# Full stack with database
docker-compose up

# API available at http://localhost:8000
# Web UI available at http://localhost:3000
# PostgreSQL on port 5432
```

---

## 🗺️ Roadmap

### Phase 1: MVP (3-6 months)
- ✅ Core Git + SQLite integration
- ✅ YAML schema validation
- ✅ Smart Git hooks
- ✅ REST API (Python FastAPI)
- ✅ CLI tools (project init, validate, query, export)
- 🔶 Simple read-only web UI

**Deliverable**: Teams can track code + tasks + docs locally

### Phase 2: Alpha (2-3 months)
- 📋 Full CRUD for tasks (Kanban board)
- 📊 Gantt timeline view
- 🔍 Full-text search (FTS5)
- 💻 Desktop app (Electron)
- 🔐 Encryption for 40_finance/

**Deliverable**: MVP fully usable for small teams

### Phase 3: Beta (3-4 months)
- 🌐 Web UI parity with desktop
- 🔄 Optional cloud sync (encrypted)
- 👥 Multi-user collaboration (conflict resolution)
- 📈 Project reports (burndown, budget)
- 🏗️ NAS server deployment guide

**Deliverable**: Ready for production small teams (5-20 people)

### Phase 4: v1.0 (2-3 months)
- 📦 Packaging for all platforms (Windows, macOS, Linux, NAS)
- 📚 Complete documentation
- 🎯 Performance optimization
- 🔐 Security audit
- 🧪 Stress testing (100+ tasks, 1000+ docs)

**Deliverable**: Stable production release

**Total Estimated Duration**: 10-16 months to v1.0

---

## 🤝 Contributing

### Getting Started

1. Read [docs/METHODOLOGY.md](docs/METHODOLOGY.md)
2. Review current [issues](https://github.com/svend4/ingit/issues)
3. Fork and create a feature branch:
   ```bash
   git checkout -b feature/metadata-validation
   ```

### Code Style

**Python**:
- PEP 8 (use `black` formatter)
- Type hints on all functions
- Docstrings for public APIs

**TypeScript**:
- ESLint + Prettier
- Strict mode enabled
- Comment complex logic

### Pull Request Process

1. Add tests for new functionality
2. Run linting: `make lint`
3. Run tests: `make test`
4. Create PR with description of changes
5. Wait for review + CI passing

---

## ❓ FAQ & Troubleshooting

### "Why not just use GitHub + Jira?"

A: GitHub is excellent for code, Jira for tasks — but they're separate. InGit unifies them:

- ✅ **Single repository**: Code + tasks + docs in one Git repo
- ✅ **Full history**: Every task change is a Git commit (audit trail)
- ✅ **Offline work**: Make progress without internet
- ✅ **Local privacy**: Data never leaves your machine
- ✅ **Lower cost**: Free open-source (no subscriptions)

### "What about team collaboration?"

A: **Phase 1–2** are single-device or LAN. **Phase 3+** adds:
- Encrypted cloud sync
- Conflict resolution (Git merges YAML automatically)
- Multi-device sync
- Optional GitHub/GitLab bridge

### "How is this different from Gitea + Mattermost?"

A: Gitea focuses on Git hosting; InGit integrates tasks + finance + docs + Git natively. It's more like "GitHub + Jira + Confluence + QuickBooks in one."

### "Can I export data to other tools?"

A: Yes! All data is YAML in Git:
```bash
python -m ingit export project --format json
python -m ingit export project --format csv --table tasks
```

Then import into YNAB, Jira, Notion, etc.

### "Is SQLite enough for large projects?"

A: **For 1-100 people, yes.** SQLite handles millions of rows. For 1000+ people, Phase 3 adds PostgreSQL support.

---

## 🔄 Comparisons with Alternatives

| Feature | GitHub + Jira + Notion | GitLab + Linear | InGit | Taiga | Plane |
|---------|------------------------|-----------------|-------|-------|-------|
| **Offline** | ❌ | ❌ | ✅ | ❌ | ❌ |
| **Privacy** | ☁️ Cloud | ☁️ Cloud | 🏠 Local | ⚠️ Limited | ☁️ Cloud |
| **Cost** | $50+/month | $20+/month | Free | Free | Free/paid |
| **Git-native** | Partial | Yes | Yes | Partial | No |
| **Finance tracking** | ❌ | ❌ | ✅ | ❌ | ❌ |
| **Local deployment** | ❌ | Yes (CE) | ✅ | ✅ | ✅ |
| **Encryption** | ❌ | ❌ | ✅ | ❌ | ❌ |
| **Learning curve** | Steep | Medium | Low (Phase 1) | Medium | Low |

---

## 📚 Documentation

| Document | Audience | Status |
|----------|----------|--------|
| [QUICKSTART.md](QUICKSTART.md) | Everyone | ✅ Done |
| [docs/METHODOLOGY.md](docs/METHODOLOGY.md) | Architects | ✅ Draft |
| [docs/DATABASE_SPEC.md](docs/DATABASE_SPEC.md) | Developers | ✅ Draft |
| [docs/IMPLEMENTATION_PLAN.md](docs/IMPLEMENTATION_PLAN.md) | Product managers | ✅ Draft |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Contributors | ✅ Done |

---

## 📄 License

**GNU Affero General Public License v3 (AGPL-3.0)**

If you deploy InGit as a service, you must release your modifications under AGPL.

---

## 🔗 Resources

- **GitHub**: https://github.com/svend4/ingit
- **Issue Tracker**: https://github.com/svend4/ingit/issues
- **Discussions**: https://github.com/svend4/ingit/discussions
- **Email**: svend4 at GitHub

---

**Last Updated**: December 2024  
**Status**: Planning/Development Phase (Pre-MVP)  
**Maintainer**: svend4 and community

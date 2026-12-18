<div align="center">

# 🤖 Mini-Devin

### Autonomous GitHub Issue → Pull Request Multi-Agent System

*Reads an issue, plans a fix, writes the code, verifies it in an isolated sandbox, and opens a documented pull request, with a human approving the plan before any file is touched.*

<br/>

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![License](https://img.shields.io/github/license/sanju234-san/mini-devin-new?style=for-the-badge)

<br/>

[**Features**](#-features) •
[**Architecture**](#-architecture) •
[**Quick Start**](#-quick-start) •
[**Usage**](#-usage) •
[**Evaluation**](#-evaluation) •
[**Contributing**](#-contributing)

</div>

---

## 📖 Overview

**Mini-Devin** is a multi-agent system that turns GitHub issues into reviewed pull requests. A LangGraph-orchestrated team of **8 specialised sub-agents** analyses the issue, proposes a plan, implements the fix, and validates it live in a sandbox.

> 🛡️ **Human-in-the-loop by design:** no file is modified until you approve the plan.

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 🧠 | **Multi-agent orchestration** | LangGraph workflow coordinating 8 specialised sub-agents |
| ✅ | **Plan approval gate** | Review and approve the plan before any code changes happen |
| 🧪 | **Sandboxed verification** | Fixes are run and tested in an isolated environment |
| 📊 | **React dashboard** | Live Console, Plan approval, Diff viewer, Tests & Preview, Artifacts |
| 📡 | **Live streaming console** | Watch an agent run in real time via Chainlit |
| 🔀 | **Automated PRs** | Opens a fully documented pull request on GitHub |
| 📈 | **Built-in benchmarks** | Fix accuracy, test-pass rate, SWE-bench Lite mini-eval |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A[📝 GitHub Issue] --> B[🔍 Analyse Issue]
    B --> C[🗺️ Plan Fix]
    C --> D{👤 Human Approval}
    D -- Rejected --> C
    D -- Approved --> E[💻 Write Code]
    E --> F[🧪 Verify in Sandbox]
    F -- Fails --> E
    F -- Passes --> G[🔀 Open Pull Request]
```

### System Components

```mermaid
flowchart TB
    UI[⚛️ React Dashboard :5173] --> API[⚡ FastAPI Backend :8000]
    CL[📡 Chainlit Console :8001] --> API
    API --> AG[🧠 LangGraph Orchestrator<br/>8 Sub-Agents]
    AG --> SB[(🧪 Isolated Sandbox)]
    AG --> GH[🐙 GitHub API]
```

---

## 📁 Project Structure

<details>
<summary><b>Click to expand</b></summary>

```
mini-devin-new/
├── backend/            # FastAPI REST layer + LangGraph orchestration (8 sub-agents)
├── frontend/           # React dashboard
├── chainlit_console/   # Live streaming console
├── evaluation/         # Benchmark harness
├── docs/               # Synopsis, activity diagram, UI design prompts
├── infra/              # CI/CD + docker-compose.yml
├── playground/         # Experiments
├── chainlit_app.py     # Chainlit entry point
├── Modelfile           # Local model configuration
├── render.yaml         # Render deployment config
├── pytest.ini          # Test configuration
├── .env.example        # Environment template
└── LICENSE
```

</details>

---

## 🚀 Quick Start

### Prerequisites

- 🐳 [Docker](https://docs.docker.com/get-docker/) & Docker Compose
- 🔑 A GitHub personal access token
- 🔑 API key for your LLM provider

### Installation

```bash
# 1. Clone
git clone https://github.com/sanju234-san/mini-devin-new.git
cd mini-devin-new

# 2. Configure
cp .env.example .env      # then fill in your keys

# 3. Launch everything
docker compose -f infra/docker-compose.yml up
```

### Access the services

| Service | URL | Purpose |
|---|---|---|
| ⚡ Backend API | http://localhost:8000 | REST API + agent orchestration |
| ⚛️ Dashboard | http://localhost:5173 | Main web UI |
| 📡 Chainlit | http://localhost:8001 | Live agent streaming console |

<details>
<summary><b>⚙️ Configuration details</b></summary>

<br/>

Copy `.env.example` to `.env` and fill in the values listed there (GitHub token, LLM provider keys, etc.).

> ⚠️ Never commit your `.env` file. It is already listed in `.gitignore`.

</details>

<details>
<summary><b>🛠️ Running without Docker</b></summary>

<br/>

Each component can also be run individually. Check the README or config in `backend/`, `frontend/`, and `chainlit_console/` for service-specific commands.

</details>

---

## 🎯 Usage

1. **Open the dashboard** at http://localhost:5173
2. **Select a repository and issue** to work on
3. **Watch live** in the *Live Console* as agents analyse the issue
4. **Review the plan** and approve or reject it
5. **Inspect the Diff** and check *Tests & Preview*
6. **Browse Artifacts**, then receive your pull request on GitHub

### Dashboard Views

| View | What it shows |
|---|---|
| 🖥️ Live Console | Real-time agent activity |
| 📋 Plan | Proposed fix awaiting your approval |
| 🔍 Diff Viewer | Exact code changes |
| 🧪 Tests & Preview | Sandbox test results and live preview |
| 📦 Artifacts | Generated outputs and logs |

> 📸 *Add screenshots or a demo GIF here, e.g. `![Dashboard](docs/images/dashboard.png)`*

---

## 📈 Evaluation

The `evaluation/` harness benchmarks the system on:

- 🎯 **Fix accuracy**
- ✅ **Test-pass rate**
- 🏆 **SWE-bench Lite mini-eval**

```bash
# Run the test suite
pytest
```

---

## ☁️ Deployment

A [`render.yaml`](render.yaml) is included for one-click deployment on [Render](https://render.com). CI/CD pipelines live in [`infra/`](infra/).

---

## 📚 Documentation

- 📄 [`docs/`](docs/): project synopsis, activity diagram, UI design prompts
- 🔎 [`MINI_DEVIN_IMPLEMENTATION_VERIFICATION_AUDIT.md`](MINI_DEVIN_IMPLEMENTATION_VERIFICATION_AUDIT.md): implementation verification audit

---

## 🗺️ Roadmap

- [x] Multi-agent issue-to-PR pipeline
- [x] Human plan approval gate
- [x] React dashboard and live console
- [x] Evaluation harness
- [ ] Support for additional LLM providers
- [ ] Multi-repository support
- [ ] Expanded benchmark coverage

---

## 🤝 Contributing

Contributions are welcome!

1. 🍴 Fork the repository
2. 🌿 Create a branch: `git checkout -b feature/amazing-feature`
3. 💾 Commit: `git commit -m "Add amazing feature"`
4. 📤 Push: `git push origin feature/amazing-feature`
5. 🔀 Open a Pull Request

---

## 📄 License

Distributed under the license in [LICENSE](LICENSE).

---

<div align="center">

**Built by [@sanju234-san](https://github.com/sanju234-san)**

⭐ *If you find this project useful, please give it a star!* ⭐

</div>

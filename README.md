# Yashwanth Ponnam | DevOps & AI Systems Engineer

> Production-grade cloud infrastructure, automated Kubernetes orchestration, LLMOps pipelines, and autonomous AI systems.

[![DevOps & AI](https://img.shields.io/badge/Focus-DevOps%20%26%20AI%20Systems-2f5dff?style=for-the-badge&logo=kubernetes&logoColor=white)](https://github.com/Yash55-max)
[![GitHub](https://img.shields.io/badge/GitHub-Yash55--max-12234f?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Yash55-max)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Yashwanth%20Ponnam-0077b5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/yashwanth-ponnam)

---

## Executive Summary

A high-performance developer portfolio built with pure HTML5, CSS3, and ES6+ JavaScript. Designed for zero-latency presentation, the platform highlights production-grade infrastructure, MLOps platforms, enterprise financial copilots, and autonomous multi-agent networks with a focus on high reliability, automated observability, and clean UI engineering.

---

## Core Systems & Features

### 1. High-Signal Flagship Systems
- **llm-devops (Production LLM Infrastructure)**: Self-serve LLM inference platform on Kubernetes spanning local `kind` clusters to AWS EKS (`v1.35`, `ap-south-1a`/`1b`) with modular Terraform (`10.0.0.0/16`), Ollama (`qwen2.5:0.5b`) + FastAPI behind an AWS Classic Load Balancer, least-privilege OIDC IRSA (`ebs-csi-irsa`), GitHub Actions (`ruff`/`pytest`/GHCR), ArgoCD GitOps, and `kube-prometheus-stack` observability.
- **BugShot (v3.1.0 Manifest V3 Browser Extension)**: Published Microsoft Edge Add-on & Chrome extension to capture (viewport, full-page scroll-and-stitch, drag-select crop), annotate on canvas, and file bug reports directly to GitHub Issues with auto-attached user interactions, console errors, and `4xx`/`5xx` network failures.
- **thermals (v1.2.0 Linux Thermal Control Center)**: Native Linux GUI and headless `--json` CLI (`asus-thermals-control`) monitoring CPU/GPU/NVMe/fan/battery `hwmon` telemetry, running a closed-loop thermal limiter (`84.5°C` down to `68°C–71°C` at `92%` throughput), enforcing `50` PWM stall floors & `80.0°C` emergency auto-restore, and managing ACPI battery charge limits (`60%`/`80%`/`100%`).
- **ClearLedger (Enterprise AP Reconciliation Copilot)**: Institutional accounts payable auditing platform pairing a deterministic matching engine with AI executive commentary and automated variance classification using FastAPI, React 18, and the Gemini API.
- **rag-api (High-Throughput Vector Retrieval)**: Asynchronous FastAPI backend powered by ChromaDB vector store and local Ollama model serving for low-latency contextual retrieval and document embeddings.

### 2. Secondary Project Archive
An expandable repository containing 8 additional platforms, civic tech builds, simulation models, and web applications:
- **Career Strategist Terminal**: Command-line inspired agentic dashboard for milestone tracking.
- **Vote Saathi**: Context-aware election assistance platform deployed on Google Cloud Run with BigQuery telemetry.
- **PathDiverge**: Monte Carlo simulation platform modeling career divergence with 2,500+ vectorized NumPy trajectories.
- **BTC Regime Analysis**: Quantitative machine learning backtesting workflow with adaptive exposure scaling.
- **Last Signal**: Time-boxed 1:1 chat Progressive Web Application (PWA) built with React 19 and Firebase.
- **Media Muse**: Contextual music recommendation engine pairing Spotify metadata with the Gemini API.
- **Smart StockBot**: Automated inventory management workflow with voice-enabled controls.
- **Student Performance Tracker**: Academic analytics platform built on Flask and SQLite.

### 3. Verified Certifications & Credentials (28+ Total)
- **Verified Academy Badges (Credly & OpenBadge)**:
  - Cisco Networking Academy: Data Analytics Essentials, Introduction to Data Science, Introduction to Modern AI
  - IBM SkillsBuild: Journey to Cloud
  - ISC2: Cybersecurity Candidate
  - MongoDB University: Schema Design Patterns
  - AWS Academy: Machine Learning Foundations, Machine Learning for NLP, Generative AI Foundations
  - Altair RapidMiner: Machine Learning & Data Engineering Master
- **Professional Certifications & Job Simulations**:
  - Oracle: OCI Data Science Professional
  - Anthropic: Claude Code in Action
  - Google Cloud / Hack2skill: Gen AI Academy APAC (Cohort 1)
  - Google Developers Group [Cloud Kochi]: Code Vipassana Season 13 (Top 10 Developer) & Season 14 (Top 58 Developer)
  - NxtWave: Gen AI Buildathon
  - LetsUpgrade: Prompt Engineering
  - HP LIFE: AI for Beginners, Data Analytics & Science
  - Intel Corporation: AI Aware Certification (AI For All)
  - Forage: BCG GenAI Simulation, Tata Data Visualisation, Deloitte Data Analytics, Accenture Data Analytics & Visualisation

### 4. Technical UI Engineering & Accessibility
- **Inline SVG Icon System**: 100% vector-based, emoji-free iconography conforming to consistent 24x24 viewBox stroke standards.
- **Accessibility (WCAG 2.1 AA)**: Focus rings (`:focus-visible`), aria-label tags for screen readers, and structured semantic HTML landmarks.
- **Integrated Audio Widget**: Docked Spotify player widget with an animated 4-bar equalizer and dual-track playlist management.
- **Dynamic Terminal Telemetry**: Real-time typing loop displaying active infrastructure state and cluster operations.

---

## Technical Stack & Competencies

| Layer | Technologies |
| :--- | :--- |
| **Cloud & Infrastructure** | Kubernetes (EKS / kind), Terraform (IaC), Docker, AWS, Google Cloud Run, GitHub Actions CI/CD, Prometheus, Grafana, Alertmanager |
| **AI & MLOps** | FastAPI, Ollama, ChromaDB, PyTorch, Scikit-Learn, Fairlearn, SHAP, Google ADK, Gemini API, Pandas, NumPy |
| **Frontend & Systems** | HTML5, Vanilla CSS3, Modern ES6+, Canvas 2D API, Spotify Embed API, Formspree API |
| **Databases & Storage** | PostgreSQL, SQLite, ChromaDB, Firebase Firestore, BigQuery |

---

## Repository Structure

```text
Portfolio/
├── assets/
│   ├── apple-touch-icon.png                  # Web app / touch icon
│   ├── hero-avatar-duo.jpg                   # Alternating hero portrait (duo)
│   ├── hero-avatar-solo.jpg                  # Alternating hero portrait (solo)
│   ├── mixkit-sci-fi-click-900.wav           # Tactile UI click SFX
│   ├── mixkit-sci-fi-confirmation-914.wav    # Copy/submit confirmation SFX
│   ├── mixkit-sci-fi-interface-zoom-890.wav  # Panel/modal transition SFX
│   ├── og-image.jpg                          # OpenGraph social preview card
│   ├── portrait-headshot.jpg                 # Editorial bio headshot
│   └── yash_data.js                          # Structured credentials & timeline dataset
├── freelance.html                            # Technical consulting & engagements page
├── index.html                                # Core single-page portfolio (HTML, CSS, JS)
├── index.md                                  # Markdown profile summary for agents & readers
├── llms.txt                                  # Machine-readable portfolio summary
├── privacy.html                              # Privacy & analytics disclosure page
├── sitemap.xml                               # Search engine sitemap
└── README.md                                 # Technical documentation and project overview
```

---

## Local Development & Setup

To inspect or serve the application locally:

```bash
# Clone the repository
git clone https://github.com/Yash55-max/Portfolio.git

# Navigate to the workspace
cd Portfolio

# Launch a local static server
python3 -m http.server 8000
```

Open `http://localhost:8000` in any modern web browser.

---

## Contact & Professional Inquiries

- **Email**: [yashwanthponnam55@gmail.com](mailto:yashwanthponnam55@gmail.com)
- **Phone / WhatsApp**: [+91-9391223913](tel:+919391223913)
- **GitHub**: [github.com/Yash55-max](https://github.com/Yash55-max)
- **LinkedIn**: [linkedin.com/in/yashwanth-ponnam](https://www.linkedin.com/in/yashwanth-ponnam)
- **Instagram**: [@_.unfav_.yash](https://www.instagram.com/_.unfav_.yash/)

---

(c) 2026 Yashwanth Ponnam | DevOps & AI Systems Engineer
hi

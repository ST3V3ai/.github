# ST3V3ai - AI-Powered Development Organization

Welcome to **ST3V3ai**, an AI-focused organization dedicated to building innovative software solutions with heavy AI integration. Our projects leverage artificial intelligence, machine learning, and intelligent automation to solve real-world problems across various domains.

## 🤖 About Us

ST3V3ai is a collection of open-source projects that demonstrate the practical application of AI technologies in modern software development. From developer tools and AI assistants to infrastructure monitoring and social platforms, our projects showcase how AI can enhance user experiences and streamline complex workflows.

## 🚀 Active Projects

### AI Development Tools

#### [Agent Dispatcher](https://github.com/ST3V3ai/agent-dispatcher)
**Claude Code plugin that routes planning, architecture, and review workflows to configurable AI CLIs**

A sophisticated plugin system that enables routing of different development tasks to specialized AI providers (Codex, Gemini, Claude). Features include:
- Configurable role-based routing (planning, architecture, review, QA)
- Multi-provider support (Claude, Codex, Gemini)
- Flexible authentication options
- Project-specific configuration via `.claude/settings.json`
- Optional statusline showing active AI roles

**Tech Stack:** JavaScript  
**Use Case:** Optimizing AI-assisted development workflows by routing tasks to the most suitable AI model

#### [Prompt Assistant](https://github.com/ST3V3ai/prompt-assistant)
**Self-hostable web app that transforms rough prompts into polished, provider-specific prompts**

An intelligent prompt improvement tool that helps users craft better prompts for different LLM providers. Features include:
- Multi-provider support (OpenAI, Gemini, Copilot CLI, Claude Code)
- Learning mode with grades and actionable coaching
- Clarifications workflow for ambiguous requests
- Single-container Docker deployment
- Real-time prompt refinement

**Tech Stack:** JavaScript, Express, React, Vite  
**Use Case:** Improving prompt quality and effectiveness across different AI platforms

#### [Claude Code Marketplace](https://github.com/ST3V3ai/cc-marketplace)
**Marketplace catalog for Claude Code plugins**

A centralized catalog system for discovering and managing Claude Code plugins, making it easy to extend Claude Code functionality. Features include:
- Centralized plugin registry
- Easy plugin discovery and installation
- Plugin metadata and documentation
- Integration with Claude Code via `/plugin marketplace add`
- Community-driven plugin ecosystem

**Tech Stack:** Claude Code Plugin System  
**Use Case:** Plugin discovery and management for Claude Code ecosystem

### Infrastructure & Monitoring

#### [Server Monitoring (Pulse)](https://github.com/ST3V3ai/server-monitoring)
**Fast, visually rich, cross-platform monitoring and management platform for servers and homelabs**

A comprehensive monitoring solution that scales from single Raspberry Pi to enterprise clusters. Features include:
- Real-time metrics (CPU, memory, disk, network)
- Docker management with container lifecycle controls
- Smart threshold-based alerts
- AES-256-GCM encrypted credential vault
- TimescaleDB-powered historical data (30-day retention)
- Modern UI with dark mode

**Tech Stack:** Go, Flutter, PostgreSQL, TimescaleDB, Docker  
**Use Case:** Comprehensive server and homelab monitoring with secure credential management

#### [App Tracker](https://github.com/ST3V3ai/app-tracker)
**Linux server rapid prototyping and service tracker**

A full-stack application for discovering and inspecting applications, services, and ports on Linux servers. Features include:
- Port and process discovery with ownership tracking
- Service enumeration (systemd, processes, containers)
- Resource monitoring with time-series graphs
- Docker/Podman container detection
- Kubernetes pod identification
- Real-time log tailing

**Tech Stack:** Go, Node.js, React, TypeScript  
**Use Case:** Infrastructure visibility and rapid application discovery on Linux systems

### Social & Community Platforms

#### [Social App (Gather)](https://github.com/ST3V3ai/social-app)
**Modern event management platform - A replacement for Facebook Events**

A privacy-focused event management platform built with modern web technologies. Features include:
- Magic link passwordless authentication
- Event creation with capacity limits and waitlists
- RSVP management with plus-one support
- Community-hosted events
- ICS calendar export
- Real-time discussion posts

**Tech Stack:** Next.js 14, TypeScript, Prisma, PostgreSQL, Redis  
**Use Case:** Privacy-focused event management and community organization

## 🛠️ Technology Stack

Our projects leverage a diverse range of modern technologies:

- **Languages:** Go, JavaScript/TypeScript, Dart
- **Frontend:** React, Next.js, Flutter, Vite
- **Backend:** Node.js, Express, Go (Chi router)
- **Databases:** PostgreSQL, TimescaleDB, SQLite, Redis
- **AI/ML:** OpenAI API, Google Gemini, Claude, GitHub Copilot
- **Infrastructure:** Docker, Kubernetes (planned), systemd
- **Authentication:** JWT, OAuth, Magic Links

## 🎯 Project Categories

### By AI Integration Level
- **Heavy AI:** Agent Dispatcher, Prompt Assistant, Claude Code Marketplace
- **AI-Enhanced:** Server Monitoring (smart alerts), App Tracker (intelligent discovery)
- **AI-Ready:** Social App (potential for AI-powered recommendations)

### By Domain
- **Developer Tools:** Agent Dispatcher, Prompt Assistant, Claude Code Marketplace
- **Infrastructure:** Server Monitoring, App Tracker
- **Social/Community:** Gather (Social App)

## 📊 Organization Stats

- **Total Repositories:** 7 (6 active projects + 1 organization repository)
- **Primary Languages:** JavaScript, TypeScript, Go, Dart
- **Active Development:** All projects actively maintained
- **License:** MIT (most projects)

## 🤝 Contributing

We welcome contributions to any of our projects! Each repository has its own contributing guidelines and setup instructions. Please:

1. Fork the repository you're interested in
2. Create a feature branch
3. Follow the project's coding standards
4. Submit a pull request with clear descriptions

## 📫 Get Started

Visit any of our project repositories to:
- Explore the codebase
- Read detailed documentation
- Try out demos and quick starts
- Report issues or suggest features
- Contribute to development

## 🔗 Quick Links

- [Organization Profile](https://github.com/ST3V3ai)
- [View All Repositories](https://github.com/orgs/ST3V3ai/repositories)

---

*Building the future with AI, one project at a time.* 🚀

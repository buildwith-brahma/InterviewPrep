# FullStack & Senior Engineering Interview Prep Hub

A comprehensive, interactive preparation portal with 18 specialized guides, topic-by-topic checklists, interactive quizzes, architectural blueprints, and real-world case studies.

## 🚀 Trending Topics (2025–2026)

1. **[Agentic AI, Coding Assistants & Model Context Protocol (MCP)](Agentic-AI-MCP-Coding-Assistants-Guide.html)**
   * **AI Assistants Comparison:** GitHub Copilot, Claude Code CLI, Roo Code (Cline), Cursor AI (Composer & Chat), and Windsurf.
   * **Prompt Engineering for Agentic Loops:** BLUF principles, Action-space constraints, TDD prompting, and persistent rules files (`.cursorrules`, `.clinerules`, `CLAUDE.md`, `.github/copilot-instructions.md`).
   * **Commands Cheatsheet:** Shortcuts and slash commands for every tool.
   * **Model Context Protocol (MCP):** Architecture (Client, Host, Server, Tools, Resources, Prompts, Stdio vs SSE).
   * **Enterprise MCP Integrations with Examples:** GitHub MCP (PRs, issues, diffs), Atlassian Jira MCP (sprints, tickets), Confluence MCP (architecture docs), Figma MCP (design-to-code component generation), and PostgreSQL MCP.

2. **[GenAI & LLM Integration for .NET & Full-Stack Developers](GenAI-LLM-DotNet-FullStack-Guide.html)**
   * **Modern SDKs:** Official `OpenAI` and `Microsoft.Extensions.AI` (`IChatClient`, `IEmbeddingGenerator`) in .NET 8/9.
   * **Structured Outputs:** Strict JSON Schema output validation with C# records.
   * **Semantic Kernel (SK):** Kernel architecture, native plugins (`[KernelFunction]`), and automatic tool calling (`AutoInvokeKernelFunctions`).
   * **Production RAG Pipeline:** Ingestion, chunking, embeddings (`text-embedding-3-small`), and Vector Databases (`pgvector`, `Qdrant`, `Azure AI Search`, `Pinecone`).
   * **Local Models & Edge Inference:** Running Ollama and ONNX Runtime GenAI in C#.
   * **Full-Stack Streaming:** Server-Sent Events (SSE) and SignalR streaming to React 19 / Angular frontends.

3. **[Docker, Kubernetes & Cloud-Native Observability](Docker-Kubernetes-Observability-Guide.html)**
   * **Production Docker:** Multi-stage, non-root, chiseled container images for ASP.NET Core and React.
   * **Kubernetes (K8s):** Control plane, Worker nodes, Deployments, Services (ClusterIP, LoadBalancer), Ingress with TLS, ConfigMaps, Secrets, Probes (Liveness, Readiness, Startup), and Resource Limits (OOMKilled vs Throttling).
   * **Helm & CI/CD:** Helm package management and GitOps pipelines.
   * **Observability:** OpenTelemetry (OTel) instrumentation in C# .NET 8/9, Prometheus scraping, and Grafana dashboards for distributed tracing.

---

## 📚 Core .NET, Web & Platform Guides

* **C# Concepts Guide:** Value vs Reference types, OOP, Generics, LINQ, async/await, Memory, GC, Span.
* **ASP.NET Core Concepts Guide:** Kestrel, Program.cs, Middleware pipeline, DI lifetimes, Filters.
* **ASP.NET Core Web API Guide:** REST, JWT/OAuth2/OIDC, Swagger/OpenAPI, NSwag, End-to-end project.
* **SQL Server & DB Design Guide:** T-SQL, Joins, Normalization, Indexes, Execution plans, Isolation levels.
* **Design Patterns Guide:** All 23 GoF patterns with C# code, Enterprise (CQRS, Repository, Outbox, Saga), Cloud patterns.
* **AngularJS 1.x Guide:** Directives, Scope, Digest cycle, Dependency Injection, Routing, Migration.
* **React Guide:** Hooks, Reconciliation, Virtual DOM, Context, Redux, TanStack Query, React 19.
* **Networking & HTTP Guide:** TCP/IP, OSI, DNS, TLS, HTTP/1.1/2/3, Caching, CORS, WebSockets.
* **Cloud Fundamentals Guide:** Azure & AWS side by side (Compute, Storage, Networking, IAM, Cost).
* **Delivery & Agile Guide:** Scrum, Kanban, Jira workflows, Estimation (PERT), CI/CD, Behavioral STAR.
* **Leadership & Communication Guide:** Feedback (SBI), Conflict, Mentoring, Escalations.
* **CaseFlow Agile Case Study:** Realistic enterprise project from requirements to deployment and incident response.

---

## 🖥️ Running the Hub
Open [`index.html`](index.html) in any modern web browser.
* Press `1`-`9`, `0`, `-`, `=`, `[`, `]`, `;`, `'`, `,`, `.` to switch guides instantly.
* Press `Esc` or `H` to return to the Hub home.
* Press `/` inside any guide to search topics in real-time.

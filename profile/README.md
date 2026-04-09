<p align="center">
  <img src="https://www.talkops.ai/img/talkops-logo-dark.png" alt="TalkOps Logo" width="280" />
</p>

<h3 align="center">Talk to Your Infrastructure.</h3>

<p align="center">
  The industry's first open-source, multi-agent framework for DevOps automation.<br/>
  Specialized AI agents that plan, provision, deploy, and monitor — on your command.
</p>

<p align="center">
  <a href="https://www.talkops.ai/docs"><img src="https://img.shields.io/badge/Docs-talkops.ai-818cf8?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Documentation" /></a>&nbsp;
  <a href="https://www.talkops.ai/blog"><img src="https://img.shields.io/badge/Blog-latest-10b981?style=for-the-badge&logo=hashnode&logoColor=white" alt="Blog" /></a>&nbsp;
  <a href="https://github.com/talkops-ai"><img src="https://img.shields.io/badge/GitHub-talkops--ai-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
  <a href="https://linkedin.com/company/talkops"><img src="https://img.shields.io/badge/LinkedIn-TalkOps-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</p>

---

## The Problem

Modern infrastructure is brutally complex. Engineers juggle Terraform states, dense Kubernetes manifests, CI/CD pipelines, multi-cloud networking, and incident response — often simultaneously. The result?

- **Knowledge silos** — Junior engineers need years before they can safely touch production.
- **Expert bottlenecks** — Senior architects fight fires instead of doing strategic work.
- **Documentation rot** — Static runbooks can't adapt to the weird edge-case your system is experiencing *right now*.

**TalkOps changes this.** We turn your DevOps expertise into autonomous, specialized AI agents. You describe what you need in plain English — the agents negotiate, plan, and execute the work for you.

---

## How It Works

TalkOps is **not** a chatbot hooked up to a bash terminal. It's a structured, enterprise-grade orchestration framework powered by [LangGraph](https://github.com/langchain-ai/langgraph).

```
┌─────────────────────────────────────────────────────────────────────┐
│                          YOU (Natural Language)                      │
│                 "Deploy the checkout service to AWS                  │
│                  and set up Prometheus monitoring"                   │
└───────────────────────────────┬─────────────────────────────────────┘
                                │
                                ▼
                   ┌────────────────────────┐
                   │    Supervisor Agent     │
                   │  (Intent → Task Graph)  │
                   └─────┬──────────┬───────┘
                         │          │
              ┌──────────▼──┐  ┌───▼──────────┐
              │ Infra Agent  │  │  Monitoring  │
              │  (Terraform) │  │    Agent     │
              └──────┬───────┘  └──────┬───────┘
                     │                 │
              ┌──────▼─────────────────▼──────┐
              │     Human Approval Gate       │
              │  (GitOps · Dry-run · RBAC)    │
              └──────────────┬────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │  Apply & Report  │
                    └─────────────────┘
```

The **Supervisor Agent** interprets your intent, decomposes it into a DAG of tasks, routes each task to the right specialist, and aggregates results. Nothing touches production without a **Human Approval Checkpoint**. Everything is GitOps-native — agents generate the changes, commit to Git, open a PR, and wait.

---

## Agents

TalkOps ships with domain-expert agent swarms — each obsessively focused on a single operational domain:

| Agent | What It Does |
|-------|-------------|
| ☁️ **Infrastructure Agent** | Provisions cloud resources across AWS, Azure, and GCP. Generates production-grade Terraform with built-in security compliance, version pinning, and automated validation loops. |
| 🚀 **Application Agent** | Manages CI/CD pipelines, orchestrates rolling / blue-green / canary deployments, and automates container lifecycle on Kubernetes. |
| 📊 **Monitoring Agent** | Configures Prometheus metrics, builds Grafana dashboards, and sets up alerting — all from a single sentence. |
| 🛡️ **SRE Agent** | 24/7 on-call responder. Tracks SLOs/SLIs, monitors cluster health, and executes safe auto-remediation before you get paged. |

### Spotlight: AWS Orchestrator Agent

Our flagship agent uses a **Deep Agent architecture** with a multi-stage pipeline:

```
User Request → Supervisor → TF Planner (3 sub-agents) → TF Generator → TF Validator → GitHub Agent
                                                              ↑              │
                                                              └──── retry ───┘
```

It generates complete, production-ready Terraform modules (`main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `README.md`) — validated in a sandbox with `terraform validate` before delivery. Security best practices (least-privilege IAM, SSE with KMS, VPC flow logs) are enforced at the prompt level, not bolted on.

> 📖 **[AWS Orchestrator Docs →](https://www.talkops.ai/docs/agents/infrastructure/aws-orchestrator/overview)**

---

## MCP Servers

AI agents are only as useful as the tools they can safely access. We use the **[Model Context Protocol (MCP)](https://modelcontextprotocol.io)** — an open standard — to connect agents to your infrastructure through secure, task-scoped tool interfaces.

| MCP Server | Purpose |
|-----------|---------|
| 🎡 **[Helm MCP](https://www.talkops.ai/docs/integrations/helm-mcp-server/overview)** | Install, upgrade, and rollback Helm charts on live clusters |
| ☁️ **[Terraform MCP](https://www.talkops.ai/docs/integrations/terraform-mcp-server/overview)** | Generate plans, detect drift, and apply state across AWS/Azure/GCP |
| 🚀 **[ArgoCD MCP](https://www.talkops.ai/docs/integrations/argocd-mcp-server/overview)** | Create projects, sync applications, and monitor GitOps delivery |
| 🔀 **[Traefik MCP](https://www.talkops.ai/docs/integrations/traefik-mcp-server/overview)** | Manage edge routing, canary weights, middleware, and NGINX migrations |
| 🔄 **[Argo Rollouts MCP](https://www.talkops.ai/docs/integrations/argo-rollout-mcp-server/overview)** | Orchestrate progressive delivery — canary, blue-green, analysis, and promotion |

**Security model:** Agents never hold long-lived credentials. MCP servers issue ephemeral, task-scoped tokens that expire within 30 minutes and are restricted to the exact resources authorized for the active task.

> 🔧 **Build your own:** MCP is an open standard. Write a custom server for your internal tools and TalkOps agents will discover and use them automatically.

---

## Architecture at a Glance

TalkOps is built on a **three-layer protocol stack**:

| Layer | Protocol | Role |
|-------|----------|------|
| **Agent ↔ Agent** | [A2A](https://www.talkops.ai/docs/reference/a2a-protocol) (JSON-RPC 2.0) | Deterministic, validated inter-agent communication |
| **Orchestration** | [LangGraph](https://github.com/langchain-ai/langgraph) | Stateful DAG execution with parallel task support |
| **Agent ↔ User** | [A2UI](https://www.talkops.ai/docs/reference/a2ui-protocol) | Progressive streaming of rich UI components (buttons, forms, charts) |

### Safety & Governance

Trust is non-negotiable when AI touches infrastructure:

- **Multi-layered guardrails** — Technical limits, policy enforcement, behavioral constraints, and LLM content safety
- **Confidence-based routing** — Low-risk ops auto-approve; high-risk ops halt for human review; destructive ops require multi-admin sign-off
- **Immutable audit trails** — Every action produces a cryptographically traceable log (who requested, who approved, which policies evaluated) for SOC 2 / HIPAA / ISO 27001 compliance

---

## Quick Start

```bash
# Clone the orchestrator
git clone https://github.com/talkops-ai/aws-orchestrator-agent.git
cd aws-orchestrator-agent

# Configure environment
cp .env.example .env
# Set GOOGLE_API_KEY, GITHUB_PERSONAL_ACCESS_TOKEN, TERRAFORM_WORKSPACE

# Launch
docker compose up -d

# Open TalkOps UI
open http://localhost:8080
```

Then just type what you need:

```
"Create an S3 bucket with versioning and customer-managed KMS encryption"
```

The agent will plan → generate → validate → deliver production-ready Terraform, and wait for your approval before pushing to Git.

---

## Project Repositories

| Repository | Description |
|-----------|-------------|
| [`talkops-agents-docs`](https://github.com/talkops-ai/talkops-agents-docs) | 📖 Documentation site (you're reading content from here) |
| [`aws-orchestrator-agent`](https://github.com/talkops-ai/aws-orchestrator-agent) | ☁️ AWS Infrastructure Orchestrator with Deep Agent pipeline |
| [`helm-mcp-server`](https://github.com/talkops-ai/helm-mcp-server) | 🎡 MCP server for Kubernetes & Helm operations |
| [`terraform-mcp-server`](https://github.com/talkops-ai/terraform-mcp-server) | ☁️ MCP server for Terraform plan/apply/validate |
| [`argocd-mcp-server`](https://github.com/talkops-ai/argocd-mcp-server) | 🚀 MCP server for ArgoCD GitOps management |
| [`traefik-mcp-server`](https://github.com/talkops-ai/traefik-mcp-server) | 🔀 MCP server for Traefik edge routing & traffic management |
| [`argo-rollout-mcp-server`](https://github.com/talkops-ai/argo-rollout-mcp-server) | 🔄 MCP server for Argo Rollouts progressive delivery |

---

## Tech Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />&nbsp;
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph" />&nbsp;
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" />&nbsp;
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />&nbsp;
  <img src="https://img.shields.io/badge/Google_AI-4285F4?style=flat-square&logo=googlecloud&logoColor=white" alt="Google AI" />&nbsp;
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white" alt="Terraform" />&nbsp;
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" alt="Kubernetes" />&nbsp;
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />&nbsp;
  <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat-square&logo=argo&logoColor=white" alt="ArgoCD" />&nbsp;
  <img src="https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white" alt="Prometheus" />&nbsp;
  <img src="https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white" alt="Grafana" />
</p>

---

## Contributing

We're building this in public and we want you to be a part of it. Whether it's fixing a typo, adding a new MCP server, or proposing an entirely new agent swarm — contributions are welcome.

1. Fork the relevant repository
2. Create a feature branch (`git checkout -b feat/my-feature`)
3. Commit your changes (`git commit -m 'feat: add my feature'`)
4. Push and open a Pull Request

---

## Get In Touch

Building something with TalkOps? Need help integrating AI agents into your DevOps workflow? We'd love to hear from you.

<p>
  <a href="https://www.talkops.ai/services">🌐 talkops.ai/services</a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://github.com/talkops-ai">💻 GitHub</a>&nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://linkedin.com/company/talkops">💼 LinkedIn</a>
</p>

---

<p align="center">
  <sub>Built with ❤️ by the TalkOps team · Open source under the MIT License</sub>
</p>


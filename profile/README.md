<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://talkops.ai/img/framework/talkops-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://talkops.ai/img/framework/talkops-logo-light.svg">
    <img alt="TalkOps.ai" src="https://talkops.ai/img/framework/talkops-logo-light.svg" width="320">
  </picture>
</p>

<h2 align="center">Talk to your infrastructure.</h2>

<p align="center">
  Open-source AI tools for the work DevOps, SRE, and cloud engineers actually do every day.<br/>
  Apache 2.0 &nbsp;·&nbsp; Local-first &nbsp;·&nbsp; Built to keep humans in control of production.
</p>

<p align="center">
  <a href="https://talkops.ai"><img src="https://img.shields.io/badge/Website-talkops.ai-4F46E5?style=flat-square" alt="Website" /></a>&nbsp;
  <a href="https://talkops.ai/docs"><img src="https://img.shields.io/badge/Docs-Quickstart-0EA5E9?style=flat-square" alt="Documentation" /></a>&nbsp;
  <a href="https://talkops.ai/blog"><img src="https://img.shields.io/badge/Blog-Engineering_Notes-10B981?style=flat-square" alt="Blog" /></a>&nbsp;
  <a href="https://github.com/talkops-ai/talkops"><img src="https://img.shields.io/github/stars/talkops-ai/talkops?style=flat-square&logo=github&label=Star%20talkops&color=181717" alt="Star talkops" /></a>&nbsp;
  <a href="https://talkops.ai/slack"><img src="https://img.shields.io/badge/Slack-Join_Community-4A154B?style=flat-square&logo=slack" alt="Slack" /></a>
</p>

<br/>

<p align="center">
  <a href="https://talkops.ai">
    <img src="https://talkops.ai/img/framework/talkops-welcome-banner.png" alt="TalkOps running in the terminal" width="88%" />
  </a>
</p>

---

## Why we're building TalkOps

Day-to-day infrastructure work usually means bouncing between ten browser tabs, three terminals, a pile of Terraform and Kubernetes YAML, and a noisy Slack channel. AI coding tools have gotten great at writing application code, yet most ops teams still don't trust them near a real AWS account or a production cluster. Honestly, we didn't either.

We started TalkOps to fix that without asking you to hand over the keys to your cloud:

- **Your credentials stay on your machine.** TalkOps works directly with the CLIs you already have configured (`aws`, `kubectl`, `terraform`, `helm`, `az`, `gcloud`) and supports local models like Ollama alongside Anthropic, OpenAI, Gemini, and Bedrock.
- **Safe by default.** Read-only checks run right away so you aren't clicking "approve" on every `kubectl get pods`. Anything that changes state pauses for your sign-off or goes through a normal pull request.
- **One workflow from laptop to team.** Start in your terminal, run the same checks on pull requests in GitHub Actions, or run a shared server that investigates PagerDuty and Alertmanager pages and posts clear root-cause threads in Slack, Teams, or Discord.

<p align="center">
  <img src="https://talkops.ai/img/framework/webhooks-slack-incident-card.png" alt="TalkOps posting a clean root-cause summary card in Slack" width="88%" />
</p>

---

## Where everything lives

If you're visiting our GitHub for the first time, almost everything we ship lives in three open-source repositories:

### 1. [`talkops-ai/talkops`](https://github.com/talkops-ai/talkops) — The main platform
Our core CLI and terminal UI (`talkops` / `ops`), GitHub Action for pull-request checks, shared team server (`talkops serve`), and Slack/Teams/Discord ChatOps.  
👉 *If you want to try TalkOps or bookmark it for later, head over to **[`talkops-ai/talkops`](https://github.com/talkops-ai/talkops)** and drop a ⭐.*

### 2. [`talkops-ai/devops-plugins`](https://github.com/talkops-ai/devops-plugins) — Cloud & Kubernetes plugin marketplace
A collection of ready-to-use specialist agents, runbooks, and safety hooks for AWS, Kubernetes, Terraform, security audits, and FinOps ([marketplace docs](https://talkops.ai/docs/plugins-marketplace/overview)). They work natively inside TalkOps and also plug straight into **Claude Code**, **OpenAI Codex**, **Cursor**, and other coding agents.

### 3. [`talkops-ai/talkops-mcp`](https://github.com/talkops-ai/talkops-mcp) — Open-source DevOps MCP servers
Ten standalone, read-only-by-default [Model Context Protocol](https://talkops.ai/docs/integrations/mcp-overview) servers published on PyPI and Docker Hub for **Helm**, **Argo CD**, **Argo Rollouts**, **Kargo**, **Prometheus**, **Alertmanager**, **Grafana Loki**, **Grafana Tempo**, **OpenTelemetry**, and **Traefik**. Use them with TalkOps or any MCP client.

*(You'll also see our earlier standalone projects here—[`opscode`](https://github.com/talkops-ai/opscode), [`k8s-autopilot`](https://github.com/talkops-ai/k8s-autopilot), and [`ci-copilot`](https://github.com/talkops-ai/ci-copilot)—which grew into the unified `talkops` platform.)*

---

## Try it in a minute

Install TalkOps on macOS, Linux, or WSL2:

```bash
curl -LsSf https://raw.githubusercontent.com/talkops-ai/talkops/main/scripts/install.sh | bash
```

*(Prefer Python tooling? `uv tool install --python 3.12 talkops-ai` or `pipx install talkops-ai` works too, and Windows PowerShell instructions are in the [Quickstart](https://talkops.ai/docs/framework/quickstart).)*

Then connect a local Ollama model or your favorite LLM provider and jump in:

```bash
talkops auth login --sso
talkops -M ollama:qwen3:8b    # or: talkops auth set anthropic / openai / google_genai
talkops doctor                # checks your local cloud CLIs
talkops --smart
```

---

## Come build with us

We're a small engineering team building in public under the **Apache 2.0** license. Bug reports, rough edges, new plugins, and honest feedback from real production setups help us more than anything.

- 🌐 **Website & Interactive Tour:** [talkops.ai](https://talkops.ai)
- 📖 **Documentation & Guides:** [talkops.ai/docs](https://talkops.ai/docs)
- ✍️ **Engineering Blog:** [talkops.ai/blog](https://talkops.ai/blog)
- 💬 **Community Slack:** [talkops.ai/slack](https://talkops.ai/slack) &nbsp;·&nbsp; **LinkedIn:** [TalkOps](https://www.linkedin.com/company/talkops)

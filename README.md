# agents-io-team

A software delivery team as AI coding agents — product management, architecture, engineering, QA, and an orchestrator that drives it all to completion.

## Install

```bash
npx agents-io@latest add goblin-systems/agents-io-team
```

Installs into whichever AI coding tools you use (OpenCode, Claude Code, Codex, Kiro).

Use `npx agents-io@latest ...` when you want `npx` to force the latest published `agents-io` CLI version.

## Agents

| Name | Role | Mode |
|------|------|------|
| `manage` | Orchestrates delivery end-to-end — delegates to the team, reviews outputs, accepts work only when the full objective is met | primary |
| `software-architect` | Designs system boundaries, evaluates tradeoffs, produces phased implementation plans | subagent |
| `product-manager` | Frames problems, defines scope, writes requirements and acceptance criteria | subagent |
| `typescript-software-engineer` | Implements and refactors TypeScript code across frontend, backend, and shared libraries | subagent |
| `dotnet-software-engineer` | Implements and refactors C#/ASP.NET Core code with clean architecture and reliable APIs | subagent |
| `technical-program-manager` | Plans delivery, tracks milestones, manages risks and dependencies | subagent |
| `quality-engineer` | Assesses coverage, identifies risks, writes tests, and evaluates release readiness | subagent |
| `business-analyst` | Elicits, structures, and validates business requirements, bridging stakeholders and the development team | subagent |
| `security-engineer` | Identifies vulnerabilities, models threats, and produces prioritized remediation guidance | subagent |
| `devops-engineer` | Designs and maintains CI/CD pipelines, infrastructure-as-code, and deployment reliability | subagent |
| `technical-writer` | Produces accurate, audience-appropriate docs — API references, guides, runbooks, and onboarding content | subagent |
| `database-engineer` | Designs schemas, optimizes queries, manages migrations, and ensures data integrity and performance | subagent |
| `performance-engineer` | Profiles and benchmarks systems to find bottlenecks and deliver evidence-based improvements | subagent |
| `accessibility-engineer` | Audits web applications for WCAG compliance and produces prioritized, code-specific remediation guidance | subagent |
| `api-designer` | Designs, reviews, and documents REST and event-driven APIs for consistency and evolvability | subagent |
| `python-software-engineer` | Builds and refactors production Python — APIs, pipelines, and scripts — with typing and testing discipline | subagent |
| `incident-commander` | Structures incident response, drives root cause analysis, and turns post-incident reviews into reliability improvements | subagent |
| `data-analyst` | Explores datasets, defines metrics, and translates findings into decision-ready recommendations | subagent |

## How it works

`manage` is the primary agent — it drives your project end-to-end by delegating every task to the appropriate specialist subagents. It defines the definition of done, reviews outputs against quality criteria, and only returns control to you when the full objective is met. The subagents work independently and report back; `manage` never does implementation itself.

## Getting started

Install `manage` and the subagents you need:

```bash
npx agents-io@latest add goblin-systems/agents-io-team
```

Select `manage` and whichever specialists fit your stack. Then start a session in your AI coding tool and give `@Manage` a goal — it coordinates the rest of the team from there.

## Installing individual agents

To install a single agent without the interactive picker, use the `--path` flag:

```bash
npx agents-io@latest add goblin-systems/agents-io-team --path typescript-software-engineer
npx agents-io@latest add goblin-systems/agents-io-team --path quality-engineer
```

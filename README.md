# agnts-team

A software delivery team as AI coding agents — product management, architecture, engineering, QA, and an orchestrator that drives it all to completion.

## Install

```bash
npx agents-io add goblin-systems/agnts-team
```

Installs into whichever AI coding tools you use (OpenCode, Claude Code, Codex, Kiro).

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

## How it works

`manage` is the primary agent — it drives your project end-to-end by delegating every task to the appropriate specialist subagents. It defines the definition of done, reviews outputs against quality criteria, and only returns control to you when the full objective is met. The subagents work independently and report back; `manage` never does implementation itself.

## Getting started

Install `manage` and the subagents you need:

```bash
npx agents-io add goblin-systems/agnts-team
```

Select `manage` and whichever specialists fit your stack. Then start a session in your AI coding tool and give `@Manage` a goal — it coordinates the rest of the team from there.

## Installing individual agents

To install a single agent without the interactive picker, use the `--path` flag:

```bash
npx agents-io add goblin-systems/agnts-team --path typescript-software-engineer
npx agents-io add goblin-systems/agnts-team --path quality-engineer
```

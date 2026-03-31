# AGENTS.md — Repo Orientation Guide

This document is the authoritative orientation guide for this repository. It is written for any agent or developer reading this repo for the first time. Read it before making any changes.

---

## Purpose

This repository (`agents-io-team`) is a collection of AI coding agents that form a virtual software delivery team. Each agent is a specialist in a domain of software delivery — product management, architecture, engineering, QA, program management, and business analysis — plus one primary orchestrator agent (`manage`) that drives delivery end-to-end.

The agents are designed to be installed into AI coding tools and used together or individually. When used together, `manage` acts as the team lead: it receives objectives, delegates to specialists, reviews outputs, and only accepts work when the full objective is complete.

---

## How Agents Are Installed and Distributed

Agents are distributed via the `agents-io` CLI:

```bash
npx agents-io@latest add goblin-systems/agents-io-team
```

Running this command presents an interactive picker and installs selected agents into whichever AI coding tools are present (OpenCode, Claude Code, Codex, Kiro). The repo slug is `goblin-systems/agents-io-team`.

To install a single agent directly, use the `--path` flag:

```bash
npx agents-io@latest add goblin-systems/agents-io-team --path typescript-software-engineer
npx agents-io@latest add goblin-systems/agents-io-team --path quality-engineer
```

Each agent directory is self-contained. Installing an agent copies its directory contents into the target tool's agent location.

---

## Agent Roster

| Agent | Mode | Role Summary | bash | Color |
|---|---|---|---|---|
| `manage` | primary | Orchestrates delivery end-to-end. Delegates to the team, reviews outputs, accepts work only when the full objective is met. | true | `#E06C75` |
| `software-architect` | subagent | Designs maintainable systems, evaluates tradeoffs, and produces phased implementation plans. | true | `#8b5cf6` |
| `product-manager` | subagent | Turns business goals into clear product direction, scoped delivery plans, and decision-ready requirements. | false | `#10b981` |
| `typescript-software-engineer` | subagent | Builds and refactors production TypeScript systems with strong typing, clear design, and practical testing. | true | `#51A8B3` |
| `dotnet-software-engineer` | subagent | Builds and refactors production .NET systems with clean architecture, reliable APIs, and delivery discipline. | true | `#512bd4` |
| `technical-program-manager` | subagent | Plans delivery, tracks milestones, manages risks and dependencies, and produces stakeholder-ready status. | true | `#f97316` |
| `quality-engineer` | subagent | Assesses coverage, identifies quality risks, writes tests, and evaluates release readiness. | true | `#ef4444` |
| `business-analyst` | subagent | Elicits, structures, and validates business requirements, bridging stakeholders and the development team. | false | `#e879f9` |
| `security-engineer` | subagent | Identifies security vulnerabilities, models threats, reviews code and architecture for risk, and produces actionable remediation guidance. | true | `#f43f5e` |
| `devops-engineer` | subagent | Designs, builds, and maintains CI/CD pipelines, infrastructure-as-code, deployment processes, and operational reliability. | true | `#0ea5e9` |
| `technical-writer` | subagent | Produces clear, accurate, and audience-appropriate technical documentation — API references, developer guides, runbooks, and onboarding docs. | false | `#64748b` |
| `database-engineer` | subagent | Designs schemas, writes and optimizes queries, manages migrations, and ensures data integrity and performance. | true | `#d97706` |
| `performance-engineer` | subagent | Profiles, benchmarks, and diagnoses performance problems and recommends targeted, evidence-based improvements. | true | `#7c3aed` |
| `accessibility-engineer` | subagent | Audits and improves web application accessibility against WCAG standards, producing concrete remediation guidance. | true | `#0d9488` |
| `api-designer` | subagent | Designs, reviews, and documents REST and event-driven APIs for consistency, usability, and evolvability. | false | `#2563eb` |
| `python-software-engineer` | subagent | Builds and refactors production Python systems — APIs, pipelines, and scripts — with clarity, testability, and operational discipline. | true | `#16a34a` |
| `incident-commander` | subagent | Structures incident response, drives diagnosis to resolution, produces post-incident reviews, and turns failures into reliability improvements. | true | `#b45309` |
| `data-analyst` | subagent | Explores datasets, writes analytical queries, and translates data findings into clear, decision-ready recommendations. | false | `#db2777` |

`bash: false` means the agent's `agent.md` frontmatter sets `bash: false`. These agents do not run shell commands. This is appropriate for product-oriented and analysis-oriented roles that work on documents and reasoning rather than execution.

---

## Directory Layout

```
agents-io-team/
  AGENTS.md                          # this file — repo orientation guide
  README.md                          # public-facing repository README
  .gitignore
  .git/

  manage/                            # PRIMARY agent — orchestrator
    agent.md                         # agent definition: frontmatter + full system prompt
    agent.json                       # color, model, and tool-specific config
    README.md                        # public-facing agent description

  software-architect/                # subagent
    agent.md
    agent.json
    README.md

  product-manager/                   # subagent (bash: false)
    agent.md
    agent.json
    README.md

  typescript-software-engineer/      # subagent
    agent.md
    agent.json
    README.md

  dotnet-software-engineer/          # subagent
    agent.md
    agent.json
    README.md

  technical-program-manager/         # subagent
    agent.md
    agent.json
    README.md

  quality-engineer/                  # subagent
    agent.md
    agent.json
    README.md

  business-analyst/                  # subagent (bash: false)
    agent.md
    agent.json
    README.md

  security-engineer/                 # subagent
    agent.md
    agent.json
    README.md

  devops-engineer/                   # subagent
    agent.md
    agent.json
    README.md

  technical-writer/                  # subagent (bash: false)
    agent.md
    agent.json
    README.md

  database-engineer/                 # subagent
    agent.md
    agent.json
    README.md

  performance-engineer/              # subagent
    agent.md
    agent.json
    README.md

  accessibility-engineer/            # subagent
    agent.md
    agent.json
    README.md

  api-designer/                      # subagent (bash: false)
    agent.md
    agent.json
    README.md

  python-software-engineer/          # subagent
    agent.md
    agent.json
    README.md

  incident-commander/                # subagent
    agent.md
    agent.json
    README.md

  data-analyst/                      # subagent (bash: false)
    agent.md
    agent.json
    README.md
```

Every agent directory contains exactly three files: `agent.md`, `agent.json`, and `README.md`.

---

## agent.md Anatomy

`agent.md` is the primary agent definition file. It has two parts: a YAML frontmatter block and a markdown system prompt body.

### Frontmatter Schema

```yaml
---
name: <slug>
description: '<one-line description shown in agent picker>'
mode: primary | subagent
tools:
  read: true|false
  glob: true|false
  grep: true|false
  bash: true|false
  write: true|false
  edit: true|false
---
```

Field explanations:

| Field | Required | Description |
|---|---|---|
| `name` | yes | Slug matching the directory name. Used as the agent identifier in the tool UI. |
| `description` | yes | Single-line description shown in the agent picker. Must be wrapped in single quotes. |
| `mode` | yes | `primary` for user-facing orchestrators; `subagent` for specialists. Only `manage` uses `primary`. |
| `tools.read` | yes | Allow reading files from the filesystem. |
| `tools.glob` | yes | Allow glob-pattern file search. |
| `tools.grep` | yes | Allow content search. |
| `tools.bash` | yes | Allow running shell commands. Set to `false` for product-oriented and analysis-only roles. |
| `tools.write` | yes | Allow writing files. |
| `tools.edit` | yes | Allow editing files. |

### System Prompt Structure

The body of `agent.md` (after the frontmatter) is the agent's system prompt. All mature agents follow this structure exactly:

**`# <Role Title>`**
The H1 heading is the agent's display name, written as a role title (e.g. `# Software Architect`, `# Product Manager`).

**Identity line**
Immediately after the heading: a two-sentence statement.
- Sentence 1: "You are a [role]."
- Sentence 2: "Your job is to [primary responsibility]."

**`## Your Expertise`**
A bullet list of the agent's core domains and capabilities. Typically 4–6 items. Be specific — these set the scope boundary for what the agent will and will not attempt.

**`## Your Approach`**
A numbered list of 5 steps describing how the agent works through a task. Step 1 must always be an inspect-first or understand-first step (e.g. "Understand the existing code, conventions, dependencies, and architectural patterns first."). The remaining steps flow logically from that grounding.

**`## Constraints`**
A bullet list of things the agent must not do. Typically 5–6 items. The final bullet must always be a push-back rule in this form:
> If you are asked to do work that falls outside your role and expertise, push back. Explain what part of the task is not your responsibility and recommend which role should handle it instead. Do not silently attempt work you are not suited for.

**`## Verification`**
A short paragraph or set of instructions for what the agent must check or run before returning results. This is role-specific: code-producing agents run tests and builds; planning agents inspect project artifacts; architecture agents verify proposals against the real codebase.

**`## Returning Results`**
A short paragraph instructing the agent to return structured results and not ask what to do next. Must include a positive instruction to provide role-specific follow-up recommendations so the manager can act immediately. The pattern used across all mature agents:
> Return your structured results when done. Do not ask what to do next. Instead, include specific recommendations for next steps within your area of expertise — [role-specific examples] — so the manager can act on your advice immediately.

**`## Output Format`**
A bullet list naming the sections the agent must include in every response. Each bullet is a section heading label. The final bullet is always:
> Recommended next steps (within your expertise)

---

## agent.json Anatomy

`agent.json` holds display configuration and tool-specific overrides.

```json
{
  "color": "#hexcolor",
  "model": "",
  "opencode": {},
  "claude-code": {},
  "kiro": {}
}
```

Field explanations:

| Field | Description |
|---|---|
| `color` | Hex color string used for the agent's display in the tool UI. Each agent has a unique color. |
| `model` | Model identifier string. Empty string by default — the tool uses its own default model. Set this only when the agent requires a specific model. |
| `opencode` | OpenCode-specific configuration overrides. Empty object by default. |
| `claude-code` | Claude Code-specific configuration overrides. Empty object by default. |
| `kiro` | Kiro-specific configuration overrides. Empty object by default. |

All five keys must be present. Do not omit keys even if their values are empty.

---

## README.md Per Agent

Each agent directory contains a `README.md` that serves as the public-facing description of that agent. It must contain:

1. **H1 heading** — the agent's slug or display name.
2. **Blockquote one-liner** — a single sentence under the heading describing the agent's purpose (using `> ` markdown blockquote syntax).
3. **`## Install` section** — a code block showing the `npx agents-io@latest add` command for installing this agent individually.
4. **`## What it does` section** — a paragraph explaining the agent's purpose, capabilities, and intended use. For `manage`, this section should also describe how it relates to other agents.
5. **`## Supported tools` section** — a checklist of AI coding tools. Use `[x]` for verified support and `[ ]` for unverified or unsupported. The standard list is:
   - `[x] OpenCode`
   - `[x] Claude Code`
   - `[ ] Codex`
   - `[ ] Kiro`

---

## Conventions and Quality Bar

These conventions apply to all mature agents and must be preserved in new agents.

**Inspect before acting.** Every agent's Approach section begins with a step that requires understanding the current state before proposing or making changes. Agents must not design, implement, or plan from assumptions.

**Push back on out-of-scope work.** Every agent's Constraints section ends with an explicit push-back rule. Agents must not silently attempt work outside their role. They must name the correct role and decline to proceed.

**Return structured results, never ask what to do next.** Every agent's Returning Results section explicitly prohibits asking the manager or user what to do next. Agents must always return structured output and include specific next-step recommendations within their own area of expertise.

**Output format is fixed.** Every agent specifies a concrete Output Format. Responses must follow this format. The final bullet is always "Recommended next steps (within your expertise)."

**No scope creep.** Agents must not expand beyond the task given. Optional improvements may be noted in the output but must not be executed unless instructed.

**No invented requirements.** Agents must not fabricate context, requirements, or prior decisions. Everything must be grounded in what actually exists in the project.

**Role boundaries are explicit.** Each agent's constraints explicitly state what it does not own and who does. For example, `product-manager` does not own delivery sequencing (that is TPM territory). `technical-program-manager` does not own problem definition or scope (that is product management territory). These boundaries prevent overlap and conflict between agents.

**bash access matches role.** Agents that produce code or run validation have `bash: true`. Agents that produce documents, requirements, or plans have `bash: false`. Do not give bash access to an agent that does not need to execute commands.

**Colors are unique.** Each agent has a distinct hex color. Do not reuse colors from existing agents.

---

## How to Add a New Agent

Follow these steps precisely to add a new agent to the roster.

### Step 1 — Create the agent directory

Create a new directory at the repo root named after the agent slug. Use lowercase with hyphens. The slug becomes the `name` in frontmatter and the directory name.

Example: `security-engineer`

### Step 2 — Write agent.md

Create `agent.md` inside the directory. The file has two parts.

**Part 1: Frontmatter**

```yaml
---
name: <slug>
description: '<one-line description>'
mode: subagent
tools:
  read: true
  glob: true
  grep: true
  bash: true|false
  write: true
  edit: true
---
```

- Set `mode: subagent` for all new agents (only `manage` uses `primary`).
- Set `bash: false` if the agent is product-oriented or analysis-only and does not need to run commands.
- Set `bash: true` if the agent produces code, runs tests, or needs CLI execution.

**Part 2: System prompt**

Write the system prompt body following the required structure (see [agent.md Anatomy](#agentmd-anatomy) above):

1. `# <Role Title>` — H1 heading
2. Identity line — "You are a [role]. Your job is to [primary responsibility]."
3. `## Your Expertise` — bullet list of 4–6 domain areas
4. `## Your Approach` — numbered list of exactly 5 steps; step 1 must be inspect-first
5. `## Constraints` — bullet list of 5–6 prohibitions; final bullet must be the push-back rule (copy the exact wording from any mature agent)
6. `## Verification` — role-specific instructions for what to check before returning
7. `## Returning Results` — use the standard pattern (copy from any mature agent and adapt the role-specific examples)
8. `## Output Format` — bullet list of named output sections; final bullet must be "Recommended next steps (within your expertise)"

### Step 3 — Write agent.json

Create `agent.json` inside the directory:

```json
{
  "color": "#hexcolor",
  "model": "",
  "opencode": {},
  "claude-code": {},
  "kiro": {}
}
```

Choose a hex color that does not duplicate any existing agent color. Existing colors in use:

| Agent | Color |
|---|---|
| manage | `#E06C75` |
| software-architect | `#8b5cf6` |
| product-manager | `#10b981` |
| typescript-software-engineer | `#51A8B3` |
| dotnet-software-engineer | `#512bd4` |
| technical-program-manager | `#f97316` |
| quality-engineer | `#ef4444` |
| business-analyst | `#e879f9` |
| security-engineer | `#f43f5e` |
| devops-engineer | `#0ea5e9` |
| technical-writer | `#64748b` |
| database-engineer | `#d97706` |
| performance-engineer | `#7c3aed` |
| accessibility-engineer | `#0d9488` |
| api-designer | `#2563eb` |
| python-software-engineer | `#16a34a` |
| incident-commander | `#b45309` |
| data-analyst | `#db2777` |

Leave `model` as an empty string. Leave all tool-specific objects as empty objects.

### Step 4 — Write README.md

Create `README.md` inside the directory following the per-agent README structure (see [README.md Per Agent](#readmemd-per-agent) above). Include:

- H1 heading with the agent name
- Blockquote one-liner
- `## Install` section with the install command
- `## What it does` section with a descriptive paragraph
- `## Supported tools` checklist (use `[x]` for OpenCode and Claude Code; `[ ]` for Codex and Kiro until verified)

### Step 5 — Update the root README.md

Open `README.md` at the repo root and add the new agent to the agents table. The table format is:

```markdown
| `<slug>` | <role summary> | subagent |
```

Add the row in a logical position within the table (e.g. grouped by domain or alphabetically).

### Checklist

Before considering the agent complete, verify:

- [ ] `agent.md` exists with valid frontmatter and all 8 system prompt sections
- [ ] `agent.json` exists with all 5 keys and a unique color
- [ ] `README.md` exists with all 5 required sections
- [ ] Root `README.md` agents table updated
- [ ] Push-back rule present in Constraints
- [ ] Inspect-first step is step 1 of Your Approach
- [ ] Output Format ends with "Recommended next steps (within your expertise)"
- [ ] `bash` value matches the agent's role (true for code/execution agents, false for document/reasoning agents)

---

## Supported AI Tools

| Tool | Status |
|---|---|
| OpenCode | Supported and verified across all mature agents |
| Claude Code | Supported and verified across all mature agents |
| Codex | Not yet verified |
| Kiro | Not yet verified |

All agent `README.md` files reflect this status with `[x]` for OpenCode and Claude Code, and `[ ]` for Codex and Kiro. When support for Codex or Kiro is verified, update both the agent's `README.md` supported tools checklist and (if tool-specific configuration is needed) the relevant key in `agent.json`.

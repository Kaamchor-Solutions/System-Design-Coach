# System Design Coach

A provider-neutral Agent Skill that helps an AI coding agent turn a software idea or existing repository into an understandable, evidence-led system design—before the builder commits to an implementation. It produces a right-sized document pack (PRD, HLD, DFD, LLD, ADRs, risks, and validation plan), explains trade-offs in plain language, and checks whether each recommendation fits the actual needs.

> **Core rule:** design for stated requirements and evidence, not fashion. Kafka, microservices, Kubernetes, caches, and horizontal scaling are options—not defaults.

## Install

Pick one route. Each one installs only the skill's own files (no tests, no CI), in a folder named `system-design-coach`.

### Option 1: download the release zip

Each [release](https://github.com/Kaamchor-Solutions/System-Design-Coach/releases) has `system-design-coach.zip`. It holds one folder, `system-design-coach/`, with `SKILL.md`, `references/`, `templates/` and the licence. Unzip it into your agent's skills folder from the table below, or upload it where your assistant accepts a skill zip.

```sh
# Claude Code, personal scope
unzip system-design-coach.zip -d ~/.claude/skills/
```

To build the same zip from a checkout: `python scripts/build_archive.py` (it writes `dist/system-design-coach.zip`).

### Option 2: Claude Code plugin marketplace

```text
/plugin marketplace add Kaamchor-Solutions/agent-skills
/plugin install system-design-coach@kaamchor
```

The marketplace lives in [Kaamchor-Solutions/agent-skills](https://github.com/Kaamchor-Solutions/agent-skills), the index of every Kaamchor skill. It becomes available when that repository is public.

### Where the folder goes

| Harness | Personal folder | Project folder |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/system-design-coach/` | `.claude/skills/system-design-coach/` |
| OpenCode | `~/.config/opencode/skills/system-design-coach/` (also reads `~/.claude/skills/` and `~/.agents/skills/`) | `.opencode/skills/system-design-coach/` |
| Kilo Code | `~/.kilo/skills/system-design-coach/` (also reads `~/.agents/skills/`) | `.kilo/skills/system-design-coach/` |
| Codex CLI | `~/.agents/skills/system-design-coach/` | `.agents/skills/system-design-coach/` |
| Gemini CLI | `~/.gemini/skills/system-design-coach/` or `~/.agents/skills/system-design-coach/` | `.gemini/skills/system-design-coach/` |

Then start the harness and type `/system-design-coach` (Claude Code) or ask for "the system-design-coach skill" by name.

### Agents without skills support

Give the agent `SKILL.md` and the linked `references/` and `templates/` files as project instructions. Pointing it at this repository's URL does not guarantee it can read every file.

## Use it

Once it is installed, ask, for example:

> Use the System Design Coach skill to inspect this repository read-only. First describe what the software actually does and its current architecture. Then make a right-sized PRD and architecture pack in a separate `docs/system-design/` folder. Distinguish observed facts from assumptions and proposed changes. Explain the important trade-offs for a first-time builder. Do not edit application code or deploy anything.

The skill works for new products, major features, and existing-system architecture reviews. It is designed to be useful to coding agents that can read a repository and create files; the host's actual repository, shell, and file permissions still apply.

## What the output looks like

The [pilot](pilot/) ran the skill read-only on the public [Power BI-Style Analysis Helper](https://github.com/Kaamchor-Solutions/PowerBI-Simulator-Skills) repository. It produced a six-part pack: [requirements](pilot/powerbi-simulator/01-prd.md), [high-level design](pilot/powerbi-simulator/02-hld.md), [data flow](pilot/powerbi-simulator/03-dfd.md), [low-level design](pilot/powerbi-simulator/04-lld.md), [decision records](pilot/powerbi-simulator/05-adrs.md), and [operations, risk and validation](pilot/powerbi-simulator/06-operations-risk-validation.md). One of its decision records, unedited:

> **ADR-03: No database, queue, or service for the current repository**
>
> - **Status:** Proposed recommendation based on observed scope; no new component added.
> - **Context:** Inspected entrypoints are local CLIs and instruction files; no hosted service, persistent user state, asynchronous product job, multi-consumer stream, or tenant scale requirement was found.
> - **Decision:** Do not add a service, DB, queue, Kafka, or orchestration platform for the current package.
> - **Alternatives:** A hosted API with database and background tasks could enable central execution, but adds authentication, tenancy, privacy, retention, monitoring, operations, reliability, and cost obligations.
> - **Consequences:** The current local workflow remains simpler and host/user-controlled; it will not offer centralized execution or service-level guarantees.
> - **Reversibility / exit:** This choice remains easy to revisit while no hosted user state exists. Adding persistent state later would create migration, retention, and deletion obligations; validate an approved hosted need before accumulating that commitment.
> - **Revisit trigger:** Approved hosted-product requirements with data boundaries, demand, workload, SLO, staffing, budget, and compliance clarified.

The record says what was observed, what is only proposed, what the alternative would cost, and what evidence would change the answer. The pilot also turned up one real finding in the reviewed repository, a documentation mismatch about decimal rounding, and recorded it without changing that repository ([pilot result](pilot/PILOT-RESULT.md)).

## What's included

- [`skills/system-design-coach/SKILL.md`](skills/system-design-coach/SKILL.md) — the provider-neutral workflow and trigger metadata.
- [`skills/system-design-coach/references/`](skills/system-design-coach/references/) — detailed workflow, architecture-pattern guidance, and quality gates.
- [`skills/system-design-coach/templates/architecture-pack/`](skills/system-design-coach/templates/architecture-pack/) — includes a plain-language [quick-start note](skills/system-design-coach/templates/architecture-pack/quick-start.md) and [fictional worked example](skills/system-design-coach/templates/architecture-pack/quick-start-example.md), plus full templates for requirements, HLD, DFD, LLD, decisions, and risk/validation.
- [`pilot/powerbi-simulator/`](pilot/powerbi-simulator/) — a read-only trial on the public Power BI Simulator Skills repository. It is an example design output, not a modification or endorsement of that project.
- [`tests/`](tests/) and [`.github/workflows/tests.yml`](.github/workflows/tests.yml) — portable package checks and a Python-version CI matrix.
- [`scripts/build_archive.py`](scripts/build_archive.py) and [`skill-manifest.txt`](skill-manifest.txt) — build the release zip that holds only the skill files; [`.github/workflows/release.yml`](.github/workflows/release.yml) attaches it to each tagged release.

## Design principles

1. **Evidence before diagrams:** inspect code, tests, CI, deployment/configuration, and documented limits; state what was and was not available.
2. **Trade-offs over tech lists:** compare reasonable options, including doing less, and identify the point at which a design should change.
3. **No invented certainty:** unknown demand, budget, compliance, availability, and performance remain open questions until evidenced.
4. **Teach the why:** explain the purpose, downside, and operational cost of each major component in everyday language.
5. **A design is not a deployment:** do not edit code, provision cloud resources, publish, or deploy unless the user asked for that scope and any important unresolved choice has been settled.

## Release

Changes are listed in the [changelog](CHANGELOG.md).


This initial public release is available at [Kaamchor-Solutions/System-Design-Coach](https://github.com/Kaamchor-Solutions/System-Design-Coach) under the [MIT License](LICENSE). Copyright © 2026 Kaamchor Solutions.

The pilot is a first evidence-based design-document exercise, not a live coding-agent/provider benchmark, production/security audit, or universal validation of every host. See the [pilot result](pilot/PILOT-RESULT.md) and [full evaluation](pilot/pilot-evaluation.md) for scope, limitations, and recorded follow-ups.

## More Kaamchor skills

[Kaamchor-Solutions/agent-skills](https://github.com/Kaamchor-Solutions/agent-skills) is the index of every Kaamchor skill: smaller skills for meeting notes, briefs, workflows and presentations, plus the [SPSS Simulator](https://github.com/Kaamchor-Solutions/SPSS-Simulator-Skills) and [Power BI-Style Analysis Helper](https://github.com/Kaamchor-Solutions/PowerBI-Simulator-Skills).

## Who builds this

Built by [Kaamchor](https://bekaamchor.com/?utm_source=github&utm_medium=readme&utm_campaign=System-Design-Coach),
a small team that connects the tools a business already uses to AI, with a person keeping the
final say. If this looks like a problem you have,
[book a free 30-minute call](https://bekaamchor.com/contact?utm_source=github&utm_medium=readme&utm_campaign=System-Design-Coach)
or write to [hello@bekaamchor.com](mailto:hello@bekaamchor.com).
More: [demos](https://github.com/Kaamchor-Solutions/demos) ·
[all Kaamchor repos](https://github.com/Kaamchor-Solutions).

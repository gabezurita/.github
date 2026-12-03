# Documentation Directory (`docs/`)

Repository documentation organized by half-life into four durable buckets plus an ephemeral scratch tier.

## Workflow

Use only the artifacts the work needs.

```mermaid
flowchart TD
  P["Problem / Idea"]
  DG["Design Doc (docs/designs/)"]
  ADR["ADR (docs/adr/)"]
  I["Build (plan in issue comment)"]
  ARCH["Living Architecture & Runbooks (docs/architecture/, docs/*.md)"]
  SOL["Solution (docs/solutions/)"]

  P -->|"tradeoffs, spikes, or complex design"| DG
  P -->|"clear architecture call"| ADR
  P -->|"obvious path"| I
  DG -.->|"durable commitment"| ADR
  DG --> I
  ADR --> I
  I -.->|"structure changed"| ARCH
  I -.->|"recurring gotcha"| SOL
```

The problem is the only required starting point. Dashed arrows are optional create-when paths.

| Bucket | Home | Question | Lifecycle | Skip when |
| --- | --- | --- | --- | --- |
| **Living System & Ops** | `docs/architecture/` + top-level `docs/*.md` | How does this system work today, and how do I operate it? | Evergreen — updated in the same PRs that change system structure or runbooks | No structural or operational behavior changed |
| **Decisions (ADR)** | `docs/adr/` | What did we commit to, and why? | Immutable — supersede with a new ADR rather than editing an accepted one | No durable architectural commitment, or easily reversible local choice |
| **Designs** | `docs/designs/` | What problem, options/evidence, and design did we evaluate? | Frozen once decided or shipped; record lasting commitments in an ADR | Path is obvious, or a short ADR/issue suffices |
| **Solutions** | `docs/solutions/` | How did we fix this recurring bug or gotcha? | Durable until prevented in code, types, lint rules, or CI | One-off fix, not yet shipped, or already enforced automatically |
| **Ephemeral** | GitHub issue / Jira comments + gitignored `docs/temp/` | How will we sequence this task, and what scratch notes do we need while working? | Ephemeral — closes with the issue or deleted when done; never committed | A short ticket checklist is enough |

### Why there is no `docs/plans/` folder

Implementation plans belong in **GitHub issue or Jira comments**, not in git. Step-by-step plans go stale as soon as the PR merges, bloat the repo, pollute code search, and mislead AI coding agents. If you need a local file while drafting, use `docs/temp/` (gitignored) and paste the final plan into the tracker comment. Anything that still matters after merge belongs in `docs/adr/` (why), `docs/designs/` (options/evidence/contract), or `docs/architecture/` (current state).

## Directory Structure

| Directory | Purpose | Retention |
| --- | --- | --- |
| `docs/architecture/` | Living, current-state system architecture models, component blueprints, data flows, and topology diagrams. | Evergreen (git-tracked) |
| `docs/adr/` | Architecture Decision Records (ADRs) recording point-in-time technical choices. | Immutable (git-tracked) |
| `docs/designs/` | Pre-build design docs, trade studies, spikes, and benchmark reports. | Frozen on close (git-tracked) |
| `docs/solutions/` | Documented solutions to recurring bugs and tooling gotchas. | Durable (git-tracked) |
| `docs/temp/` | Temporary scratch notes, draft plans, carry-forwards, and working notes. | Ephemeral (gitignored) |

## Authoring Guidelines

- **Architecture:** Keep updated in PRs that modify system structure, interfaces, or operational flows.
- **ADRs:** Use `adr-template.md` for durable decisions. Supersede rather than editing accepted records.
- **Designs:** Use `design-doc-template.md` for design proposals, spikes, and benchmarks. Freeze once decided or shipped.
- **Solutions:** Use `solution-template.md` with YAML frontmatter for recurring gotchas that cannot yet be enforced in code or CI.
- **Naming:** ADRs keep the repo's sequential numbering, because superseding depends on order. Design docs use `YYYY-MM-DD-kebab-slug.md`. Living docs and solutions use a plain `kebab-slug.md`. Do not use `EVAL-NNN` or `RFC-NNN` prefixes; none remain.
- **Plans:** Post implementation plans in the GitHub issue or Jira ticket comment (draft in `docs/temp/` if needed); never commit plans to git.
- **Executable AI/LLM Evals:** Automated eval harnesses and datasets live in top-level `evals/` alongside `tests/`, not in `docs/`.

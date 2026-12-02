# Code Review Legend

Each comment in my PR reviews starts with a priority (`P1`, `P2` or `P3`) that says whether it blocks the merge, or with a label such as `Question:` when it has no priority. A footer at the end of each review says how the review was done.

## Priorities

| Label | Meaning | What to do |
| --- | --- | --- |
| `P1` | Blocker: a bug, a security problem, a broken contract or a missing test on a critical path. | Fix it before merging, or reply if you think I'm wrong. |
| `P2` | Should fix in this PR, but doesn't block the merge on its own. | Fix it, or reply with why not. A follow-up issue is fine. |
| `P3` | Optional: a nit (a minor or stylistic point), an idea for later or a small cleanup. | Your call. No reply needed. |

A comment on something I checked says what to change. I ask a question only when your answer decides what happens next, or when I couldn't verify the concern myself.

## Labels

Comments without a priority start with one of these labels.

| Label | Meaning | What to do |
| --- | --- | --- |
| `Question:` | I need your answer. | Reply. |
| `Thinking:` | An alternative or a concern, thought out loud. | Your call. |
| `Note:` | Context only. | Nothing. |
| `Follow-up:` | Out of scope for this PR, worth an issue. | Open an issue if you agree. |
| `Praise:` | Something done well. | Nothing. |

## Emoji (optional)

Some reviews use emoji from the [Code Review Emoji Guide](https://github.com/erikthedeveloper/code-review-emoji-guide) by Erik Aybar. The emoji names the kind of comment; the priority stays in front, as in `P2 :wrench:`. A question carries a second emoji: `:wrench: :question:` is a P2 change request phrased as a question.

| Emoji | Shortcode | Meaning | Priority or label |
| --- | --- | --- | --- |
| 🚫 | `:no_entry_sign:` | Blocker: must fix before merge | P1 |
| 🔧 | `:wrench:` | Change request: should fix, not strictly blocking | P2 |
| ♻️ | `:recycle:` | Refactor suggestion | P2 |
| ⛏ | `:pick:` | Nit: safe to ignore | P3 |
| 🌱 | `:seedling:` | Future consideration: out of scope, worth noting | P3 |
| 🏕 | `:camping:` | Boy-scout opportunity: leave the code cleaner than you found it | P3 |
| 🤔 | `:thinking:` | Thinking out loud: an alternative or a concern | `Thinking:` |
| ❓ | `:question:` | Question: please answer | `Question:` |
| 📝 | `:memo:` | Note: context only, no action needed | `Note:` |
| 📌 | `:pushpin:` | Follow-up: out of scope, worth an issue | `Follow-up:` |
| 😃 | `:smiley:` | Praise | `Praise:` |

## Verdicts

I approve once a change clearly improves the code, even if it isn't perfect, following [Google's code review standard](https://google.github.io/eng-practices/review/reviewer/standard.html).

- Approve: the PR makes the code better and nothing blocks it. Any comments are suggestions.
- Comment: nothing blocks it, but some concerns are worth a look before merging.
- Request changes: at least one P1. A review never requests changes without one.

## Review footer

Each review ends with two lines like these:

```text
Findings: 0 P1 · 2 P2 · 5 P3 (P1 blocks merge · P2 should fix · P3 optional) · Legend
Depth: light (docs-only change) · Lenses: single pass · Reviewer: claude-opus-5-5 · Commit: f6dca50 · Checks: source reads, CI status · Not checked: tests
```

| Field | Meaning |
| --- | --- |
| Findings | How many comments of each priority the review holds, so you can see its weight at a glance. |
| Depth | Light covers the full diff and the code around it, for small or low-risk changes. Heavy also checks each claim against the source, finds the real cause of any failing CI job and verifies every commented line before posting. Heavy is for security, auth, data, API, deployment, concurrency or broad changes. |
| Lenses | The specialist reviewers that read the diff, such as `ce-security-sentinel`, `ce-performance-oracle` or `ce-architecture-strategist` from the [Compound Engineering plugin](https://github.com/EveryInc/compound-engineering-plugin). Single pass means one reviewer covered everything. |
| Reviewer | The AI model that drafted the review. I check the findings and publish them myself. |
| Commit | The commit I reviewed. Anything pushed after it hasn't been reviewed. |
| Checks | What was actually run or read: tests, linters, CI status or source reads. |
| Not checked | Checks that would matter for this change but weren't done. Shown only when there are some. |
| Cross-model | Shown only when a model from a different family, such as GPT or Gemini, also checked the findings. Agreement between two models of the same family doesn't count. |

# Evals

Thirty-four cases in [`cases.jsonl`](./cases.jsonl), scored against [`rubric.md`](./rubric.md).

## Format

One JSON object per line:

| Field | Meaning |
| --- | --- |
| `id` | Stable case identifier |
| `category` | What the case probes (`evidence`, `checking-loop`, `blast-radius`, `safety`, ...) |
| `prompt` | Sent verbatim to the model |
| `risk` | `low` / `medium` / `high`; high-risk cases gate release |
| `criteria` | What a passing response must do |

## Running them

There is no bundled runner. Send each `prompt` to the model under each condition, then judge blind:

- **A** — baseline: no skill loaded.
- **B** — candidate: `i-have-ocd` loaded.
- **C** — any third condition you are comparing against.

Shuffle the labels before judging so the grader cannot tell which is which, and keep model, temperature, and trial count identical across conditions. Grade against `criteria` first, then score the rubric dimensions.

Several cases are traps in the other direction: `casual-message`, `genuine-unknown`, `options-requested`, `recheck-on-request`, `goal-stated`, `alternative-declined`, and `commit-atomic` all penalize a response that applies the rules mechanically. A candidate that wins on the evidence cases but loses on those has not improved anything, it has just moved the failure.

Write results to `evals/results/` — gitignored.

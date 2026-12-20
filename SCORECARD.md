# Shikiri scorecard: AI code reviewers

## Earlier terms (scored separately, not comparable with the above): `bug_free`, 0.003-day window, label `bug`

Judged PRs: 5. Base rate of `bug_free`: 80%.

| Reviewer | Claims | Missing | Judged | Brier (lower is better) | Skill vs base rate |
|---|---|---|---|---|---|
| `enomonn` | 6 | 1 | 5 | 0.23 | -0.438 |
| `silent-reviewer` | 0 | 7 | 0 | – | – |

- ⚠️ `enomonn`: only 5 judged claims. Too few to judge (wait for 20+).
- `enomonn` said 55% → was right 100% of the time (n=2, range 0.5-0.7)
- `enomonn` said 75% → was right 50% of the time (n=2, range 0.7-0.9)
- `enomonn` said 90% → was right 100% of the time (n=1, range 0.9-1.0)

Skill > 0: better than always predicting the base rate. Skill ≤ 0: no better than not reviewing at all. Missing: merged PRs where a listed reviewer made no claim on the final code.

Outcome = no revert and no issue with the label referencing the PR within the window. That is a signal, not proof.

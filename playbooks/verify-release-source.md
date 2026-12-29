# Verify the release source

Use this when an operator has several checkouts and the familiar folder is no longer on the approved branch. The release owner identifies the destination. The verifier checks the revision independently.

## Inspect without changing the checkout

```sh
git rev-parse --show-toplevel
git branch --show-current
git worktree list --porcelain
git --no-optional-locks status --short --branch
git rev-parse --verify refs/heads/main
```

Use the approved branch name if it differs from `main`. Compare the full revision with the approval record. Confirm the destination separately. Redact local directories and credentials from the review.

## Decide what can proceed

| Observation | Response |
| --- | --- |
| The current checkout is on a holding branch | Leave it untouched. Locate the approved revision in the worktree list. |
| The approved branch has advanced since review | Identify the new commits and confirm which revision is in scope. |
| A required input exists only in a working directory | Ask its owner for a reproducible handoff. |
| The destination or its visibility is unexpected | Stop before transfer. Report the mismatch. |

Record the reviewed revision, observed destination revision and whether an update would be a fast-forward. Any publication requires separate authorization. Confirm the resulting remote revision before reporting success.

## Example

A documentation editor keeps an unfinished translation in one checkout. A second checkout contains the reviewed English edition. The verifier reads the approved revision directly and leaves the translation in place. A later change to the English edition triggers a fresh comparison.

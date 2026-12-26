# Parallel change review

Use this when two contributors need to work on the same feature without sharing a checkout.

| Role | Owns | Delivers |
| --- | --- | --- |
| Coordinator | Acceptance criteria and integration branch | A baseline revision and a decision log |
| Implementer | Feature branch and agreed files | A commit and a concise explanation |
| Verifier | Synthetic fixtures and isolated test output | A reproducible result tied to the commit |
| Reviewer | Scope and acceptance decision | Approval, rejection or a specific next test |

## Sequence

1. Agree on one observable invariant. For example, importing the same bookmark twice keeps one entry and retains its ID.
2. Record the branch and baseline. Each contributor checks their own working directory, branch and local changes before editing.
3. If two assignments require the same file, name one writer. Send the other change as a proposal. Never stash or reset someone else's checkout.
4. Publish a handoff with the implementation commit and all uncommitted dependencies. Use a disposable input copy for testing.
5. The verifier repeats the test from the named revision and reports data differences as well as process status.
6. The reviewer records the decision and the scope it covers. The coordinator integrates only the approved revision. Rerun affected tests if integration changes the candidate.

## When to stop

Pause the affected task if the baseline is missing, a checkout is owned by another writer or a test could modify live state. Other independent tasks can continue. Record the specific blocker and the smallest safe next step.

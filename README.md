# Agent Workflows

How to divide a change between contributors, pass evidence to a reviewer and keep unrelated work intact.

## Run a review

1. [Assign the work](playbooks/parallel-review.md) with one owner per writable area.
2. Copy the [handoff form](templates/handoff.md) and record the exact revision and test conditions.
3. Compare the evidence with the [worked example](examples/bookmark-import.md). Distinguish technical results from the reviewer's decision.

The example follows a fictional bookmark importer from a duplicate report to a reviewable change. Reproduce the failure in [AI Lab](https://github.com/Tif-Yang/AI-Lab) and evaluate a reviewer's reasoning in [AI Evals](https://github.com/Tif-Yang/AI-Evals).

## Before release

[Verify the release source](playbooks/verify-release-source.md) when a familiar checkout points to a different branch.

## Maintenance

Each playbook needs a trigger, an owner, a stopping condition and an example. Use the [agent guide](AGENTS.md) when editing the process.

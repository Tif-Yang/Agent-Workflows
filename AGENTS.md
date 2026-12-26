# Agent-Workflows maintenance

## Scope

Keep procedures in `playbooks/`, blank forms in `templates/` and fictional walkthroughs in `examples/`. Check each step for an owner, evidence and a stopping condition. Try the handoff with a second reader who has no prior context. Distinguish review, merge and release permissions.

## Review and delivery

- Check the branch, working tree and staged changes before editing. Leave unrelated files alone.
- Use English for public documentation, examples and commit subjects. Keep third-party notices intact.
- Use a short branch for each change. Prefix the commit subject with the affected area.
- Summarize the change, checks, limitations and rollback path in the review. Publish only the scope approved by the owner.
- Keep credentials, private code, proprietary data, local paths, raw traces and model transcripts out of public commits. Use synthetic examples.
- Tag a release only when the interface or instructions are ready for others to reuse.

## Related collections

[AI-Skills](https://github.com/Tif-Yang/AI-Skills) · [AI-Lab](https://github.com/Tif-Yang/AI-Lab) · [AI-Evals](https://github.com/Tif-Yang/AI-Evals) · [Knowledge-Base](https://github.com/Tif-Yang/Knowledge-Base)

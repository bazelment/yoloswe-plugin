---
name: review-and-fix
description: Summarize current branch work, run code review, apply feedback.
argument-hint: "<codex|cursor> [goal description]"
disable-model-invocation: true
---

# Code Review Workflow

## Step 1: Summarize the Work

Use git commands to understand the current state of work, then write a concise summary covering:
- **Goal**: What this branch is trying to accomplish compared to the baseline it diverged from (infer from commits and diff, or use `$ARGUMENTS`)
- **Key changes**: Main files changed and what each change does
- **Status**: Any uncommitted or unstaged work

## Step 2: Run Code Review

Parse `$ARGUMENTS` to determine the review tool. The first word selects the tool:
- `codex` → `codex exec "<review_prompt>"`
- `cursor` → `cursor-agent -p "<review_prompt>"`
- If neither is specified, default to `cursor-agent`

The remaining words are the goal description for Step 1.

Fill the summary from Step 1 into `<summary>` and run:

```
You are an experienced software engineer reviewing changes on this branch.
<summary>

Review for:
- Correctness — any gaps or bugs
- Maintainability — code duplication
- Maintainability - are we introducing the right API abstraction
- clarity
- Test coverage for touched code paths
- Performance
- Security

For each issue, cite the file and line range. Prioritize severe issues over nits.
End with a verdict ("patch is correct" or "patch is incorrect"), justification, and confidence score (0–1).
```

Show the full review output to the user.

## Step 3: Apply Feedback

1. For each valid, actionable finding: verify the cited location and apply the fix. You shouldn't skip an issue just because it's an preexisting condition or too big scope, when unsure ask user to get their input.
2. Skip nits, false positives, and findings with incorrect citations
3. Summarize what was fixed and what was skipped (with clear rationale)

## Step 4: Post check

Run the repo's build/test/lint commands. Fix any failures and re-run until everything passes.

# Subagent-driven Linear issue implementation pattern

Use this reference when implementing a Linear-tracked issue with subagents and delivering a PR.

## Controller responsibilities

1. Load the implementation plan/spec and create a task list with one in-progress item at a time.
2. Start from a clean, up-to-date base branch and create an issue-keyed branch, e.g. `feat/dev-120-short-description`.
3. Split work into independent implementation tasks by surface area, usually:
   - backend/API + backend tests
   - frontend UI/types + build validation
   - e2e/app-visible regression
   - final integration review and PR
4. For each implementation subagent, pass a self-contained spec with exact files, non-goals, required tests, and validation commands.
5. After each implementation subagent returns, the controller must inspect `git diff`/status and run or verify at least the focused validation before moving on.
6. Use separate review subagents after each major task:
   - spec-compliance review: does the diff satisfy the plan exactly?
   - quality review: bugs, maintainability, test isolation, typing, performance, scope creep.
7. If a review finds a gap, send a focused fixer subagent with only that gap, then rerun the relevant review.
8. Before committing, run a final integration review subagent over all changed files and perform controller-owned validation.
9. Commit once the full slice is coherent, with the issue key in the commit message.
10. Push, create a PR with summary and validation, then comment back on Linear when possible.

## Prompting pattern for implementation subagents

Include:
- repository path and current branch
- issue key and concise problem statement
- exact files expected to change
- source-of-truth behavior and non-goals
- validation commands to run
- instruction to keep changes minimal
- instruction to report files changed and validation results

## Prompting pattern for review subagents

Use two reviews per major task when possible:

- Spec compliance review:
  - provide the exact acceptance criteria
  - ask for `PASS` or exact gaps with paths/lines
  - forbid file modification

- Quality review:
  - ask for Critical Issues, Important Issues, Minor Issues, and Verdict
  - focus on bugs, typing, async/DB issues, test isolation, performance, UI copy, and scope creep
  - forbid file modification

The controller should treat subagent summaries as self-reports: inspect diffs and rerun focused validation for important claims.

## Validation notes

- Prefer narrow focused commands while iterating, then broader commands before PR.
- If a full/live e2e command needs servers that are not running, still run dry-run/typecheck and document the live-run blocker in the PR body.
- If lint fails due known pre-existing unrelated findings, include the failed command and exact unrelated files/rules in the PR body rather than hiding the failure.

## Post-review polish loop

When a PR review (Claude Code, subagent reviewer, or human) returns non-blocking suggestions after the PR is opened:

1. Make a visible short todo plan before editing, especially if the user asks to think/plan step-by-step.
2. Re-read the relevant changed files and the review findings; do not rely only on the summary.
3. Apply only safe, localized polish that reduces future bugs without changing product scope.
   - Good examples: make an optional context argument required so future call sites fail loudly; replace hardcoded fixture dates with deterministic dynamic helpers; clean readability nits that do not change behavior.
   - Defer scope-expanding UX/semantics changes that require new queries, broader data-model decisions, or altered acceptance criteria unless the user explicitly chooses them.
4. Re-run focused validation for the touched surfaces.
5. Commit/push a follow-up with a small `chore:` or `fix:` message and update the PR/Linear issue with what changed and what was intentionally left alone.

## PR/Linear handoff

The final PR body should include:
- Summary bullets by surface area.
- Validation commands with pass/fail status.
- Known unrelated/pre-existing failures.
- The issue key in title/body for linking.

When Linear MCP is unavailable but credentials are configured, a GraphQL fallback comment is acceptable; never preserve credential values in notes or summaries.
# Multi-phase implementation gate pattern

Use this reference when executing a large implementation plan with several subagent phases and repository-wide quality gates.

## Pattern

1. Split the plan into dependency-safe phases, not necessarily one subagent per tiny task when the plan is large.
   - Example grouping: repository primitives/results, services, runtime/wiring/bootstrap, final integration.
   - Do not run parallel implementers against overlapping files.

2. After each implementer subagent, run a spec/quality reviewer subagent before moving on.
   - Treat reviewer `REQUEST_CHANGES` as blocking, even if focused tests pass.
   - Common reviewer findings include formatting/import/type-check failures that focused pytest does not expose.

3. Use a controller-owned revision gate after reviewer feedback.
   - Apply narrow fixes only for the blocker.
   - Rerun the exact failed command plus the focused regression tests.
   - If a fix touches code after a review verdict, invalidate stale quality assumptions and re-check the affected surface.

4. Before committing, run the full repository gate from the project instructions, not just the focused subagent commands.
   - Full gates often catch formatting or test mypy errors outside the narrowed implementer context.
   - Only commit after the working tree is cleanly verified by the controller.

5. Keep commits issue-linked when the branch represents tracker work.
   - Include the issue key in the final implementation commit, not only in the docs/planning commit.

## Useful final checklist

- Focused phase tests passed.
- Spec/quality reviewer returned no blocking findings.
- Stale preview/legacy terms were searched and cleaned where the plan requires it.
- Full test suite passed.
- Lint, formatting, import sort, app mypy, and test mypy passed.
- Working tree contains only intended files before commit.

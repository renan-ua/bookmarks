---
description: Coordinate the project agents from a feature request through an integration review.
argument-hint: "<feature request or current spec path>"
---

Coordinate the feature described by $ARGUMENTS using the agents below.
If the request is empty, ask for the feature. When given an existing
spec path, resume from its verified files, results, and approvals for
this feature. Recheck any approval if its spec or merge candidate changes.

1. Ask `repo-explorer` to create or update `REPO_MAP.md` for the affected
   modules if the map is missing or stale. Ask `pm` for the feature spec
   under `specs/`. Present the spec and open questions to the user, then
   wait for their explicit approval of the resolved spec.
2. Delegate the approved spec to `architect`. Verify that the contract,
   shared types, and task files exist where the spec requires them and
   each implementation task has an owner and acceptance criteria.
3. Dispatch each task to its owner (`backend-dev` or `frontend-dev`) in
   dependency order. Use the current feature branch or the integration
   branch specified by the user. Stop on unresolved blockers and report
   the affected task and decision needed. Verify that all applicable
   changes are available together before requesting acceptance tests.
4. Ask `coverage-auditor` to map existing tests to the affected modules.
   Ask `tester` to cover missing acceptance criteria, using that map and
   current tests. Ask `coverage-auditor` to verify the new assertions and
   update `TEST_COVERAGE_MAP.md`. Route implementation failures to the
   developer who owns the code and missing acceptance tests to `tester`.
5. Ask `reviewer` to review the combined changes and report the results
   of both `npm test` and `npm run test:e2e` and any blockers. Report
   the spec, tests run, remaining coverage gaps,
   and review findings. If either suite failed or could not run, required
   coverage is unverified, or blockers remain, stop before the merge
   gate. For UI changes, ask the user to confirm the manual walkthrough.
   Wait for explicit approval before any merge to the base branch.

Read each agent's output and verify its artifacts before handing off
to the next agent. If delegation is unavailable, report the blocked
stage and the handoff needed. Keep the spec, task paths, and test
results in each checkpoint summary so the user can resume with its
spec path if the session ends.

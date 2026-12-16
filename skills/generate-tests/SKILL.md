---
name: generate-tests
description: >
  Add or update automated tests in an existing project. Use when asked to
  cover a change or feature, reproduce a bug with a regression test, or
  close a gap in behavioral coverage.
compatibility: Requires access to the project files. Running tests requires the project's runtime, test runner, and dependencies.
license: MIT
metadata:
  author: Enterwell
  version: "1.0.0"
---

# Generate tests

## Find the behavior worth protecting

- Read the request, applicable repository instructions, and relevant diff or
  reproduction steps. Trace the affected entry point and its callers. Establish
  the expected outcome from the requirements, documented contract, or examples.
  If they conflict, clarify the disputed behavior before encoding it in a test.
- Inspect the affected package's manifests, runner configuration, task scripts,
  and CI. Identify the test framework, working directory, prerequisites, and
  commands for focused and broader runs. Read nearby tests for naming,
  discovery rules, fixtures, assertions, and cleanup.
- Compare existing assertions with the behavior at risk. Pick cases that would
  catch a plausible mistake, prioritizing the reported failure, costly side
  effects, and boundaries where outcomes change. Extend an existing case when
  it covers the same scenario. If coverage is already sufficient, explain why.

## Write the smallest test that exposes the problem

- Choose the narrowest level that exercises the real behavior. Test a rule
  directly, use an integration test for a boundary between components, or
  exercise a user journey when the failure depends on the full flow.
- Name the scenario and expected result. Use minimal inputs and assert observable
  outputs, errors, or state changes independently of the implementation. For
  example, submit an order whose second item is unavailable. Check that the
  order is rejected and the first item's stock is unchanged. A single-item
  order would miss a partial update.
- Reuse local fixtures and isolate external dependencies with fakes or disposable
  resources. Control time and randomness where relevant, restore shared state,
  and clean up even on failure. Inspect setup and teardown before running tests.
  If a command could use live credentials or mutate shared data, use an
  isolated alternative or report the blocked check.
- Preserve existing guarantees. Change an expectation or snapshot only after
  confirming the intended contract changed and reviewing the difference.
  Leave production code unchanged for tests-only requests.

## Verify the result

1. When practical, run the regression test before the fix. For an existing fix,
   try the same test against the earlier code in a disposable copy without
   disturbing local edits. Confirm it fails for the expected behavioral reason.
   If it passes unexpectedly, check test discovery, inputs, and assertions.
   A setup error does not reproduce the bug.
2. Rerun the focused test against the current code, confirm the runner actually
   executed it, then run the relevant surrounding suite. If the task covers
   tests only and the bug remains, report the failing case and observed result.
3. Investigate flaky results with a few controlled reruns. Compare isolated
   and suite runs, repeating in the same process when shared state is suspect.
   Fix leaks introduced by the test. Confirm suspected pre-existing failures
   on an unchanged baseline under the same conditions or report them as
   unconfirmed. Never hide failures with skips, weaker assertions, or retries.

If the runner is missing, follow documented setup when safe and in scope.
Where conventions are clear, still write the test and mark it unverified.
If the project has no test setup, propose the smallest compatible option before
introducing a framework or dependencies.

Summarize the behavior covered, files changed, commands and working directories,
results, and any remaining gaps. Say when a pre-fix run or broader check was
skipped and why.

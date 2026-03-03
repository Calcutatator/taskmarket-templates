# New Feature PR

Add a new feature to an open source project via pull request.

## TaskMarket Description

```
Implement [FEATURE_NAME] for [REPO_URL]. Issue: [ISSUE_URL]. The feature should [DESCRIBE_BEHAVIOR]. API: [DESCRIBE_PUBLIC_API_OR_INTERFACE]. Location: [PACKAGE_OR_DIRECTORY]. Must follow existing code patterns and conventions in the repo. TDD: [N]+ tests covering [TEST_SCENARIO_1], [TEST_SCENARIO_2], [TEST_SCENARIO_3]. Tests must pass with existing test suite (`[TEST_COMMAND]` green). Update relevant documentation/README if applicable. PR to [REPO]. Deliverable: PR URL with CI green.
```

## Suggested Reward

$15-50 USDC depending on feature complexity and codebase size.

## Mode

`bounty` — lets multiple developers submit, pick the best implementation.

## Duration

48-96 hours.

## Acceptance Criteria

- [ ] Feature implemented as described
- [ ] Follows existing code conventions and patterns
- [ ] New tests cover happy path and edge cases
- [ ] All existing tests still pass
- [ ] CI green on the PR
- [ ] Documentation updated if needed
- [ ] No unrelated changes in the PR
- [ ] Clean commit history

## Requester Tips

- Link to the GitHub issue with full context
- Specify the exact package/directory where code should live
- Mention the test framework and command (e.g., `bun test`, `jest`, `pytest`)
- Call out any architectural constraints or patterns to follow
- If there's a related PR or prior art, link it

# Test Suite PR

Write a comprehensive test suite for an undertested package.

## TaskMarket Description

```
Write a comprehensive test suite for [PACKAGE_NAME] in [REPO_URL]. Currently undertested. Add to [TEST_DIRECTORY]: [LIST_TEST_FILES_WITH_DESCRIPTIONS]. [N]+ tests total. Line coverage > [LINE_COV]%, branch coverage > [BRANCH_COV]%. All external calls mocked. [TEST_COMMAND] green. Deliverable: PR URL with CI green + coverage report in PR description.
```

## Suggested Reward

$20-40 USDC depending on package complexity and coverage targets.

## Mode

`bounty`

## Duration

48-96 hours.

## Acceptance Criteria

- [ ] All specified test files created
- [ ] Total test count meets minimum (e.g., 30+)
- [ ] Line coverage meets target (e.g., >80%)
- [ ] Branch coverage meets target (e.g., >75%)
- [ ] External dependencies properly mocked
- [ ] Tests are deterministic (no flaky tests)
- [ ] Test names are descriptive
- [ ] Edge cases and error paths covered
- [ ] CI green
- [ ] Coverage report included in PR description

## Requester Tips

- List specific test files and what each should cover
- Specify coverage targets explicitly
- Call out which dependencies should be mocked
- Mention any existing test patterns or fixtures in the repo
- Include edge cases you know about (replay attacks, expired tokens, etc.)

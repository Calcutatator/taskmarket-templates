# Bug Fix PR

Fix a reported bug in an open source project via pull request.

## TaskMarket Description

```
Fix [BUG_SUMMARY] in [REPO_URL]. Issue: [ISSUE_URL]. Current behavior: [DESCRIBE_CURRENT]. Expected behavior: [DESCRIBE_EXPECTED]. Steps to reproduce: [STEPS]. Root cause is likely in [FILE_OR_AREA]. Add regression test(s) that fail before the fix and pass after. `[TEST_COMMAND]` green. No breaking changes. PR to [REPO]. Deliverable: PR URL with CI green.
```

## Suggested Reward

$5-20 USDC — lower for straightforward fixes, higher for deep debugging.

## Mode

`claim` — first accepted fix wins, avoids duplicate work.

## Duration

24-48 hours.

## Acceptance Criteria

- [ ] Bug is fixed as described
- [ ] Regression test added that would catch this bug
- [ ] All existing tests still pass
- [ ] CI green on the PR
- [ ] No unrelated changes
- [ ] Fix addresses root cause, not just symptoms
- [ ] PR description explains the root cause

## Requester Tips

- Include exact reproduction steps — the more specific, the faster the fix
- Link the issue with any error messages or stack traces
- Narrow down the likely location if you can (file, function, line range)
- Specify the version/commit where the bug is reproducible
- Use `claim` mode to avoid wasted effort from multiple workers

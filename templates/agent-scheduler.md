# Scheduler Agent

Build a paid Lucid Agent that runs scheduled tasks and exposes results via API.

## TaskMarket Description

```
Build a paid Lucid Agent: [TASK_NAME] Scheduler. POST /v1/schedule (create a scheduled job: {cron, taskType, params}, $[PRICE]/call), GET /v1/jobs (list active jobs, $[PRICE]/call), GET /v1/jobs/:id/runs (execution history, $[PRICE]/call), DELETE /v1/jobs/:id (cancel job, $[PRICE]/call), GET /health (free). Scheduled task types: [LIST_TASK_TYPES]. Results stored in SQLite (bun:sqlite), retain last [N] runs per job. Cron parsing with cron-parser. Stack: @lucid-agents/core, http, payments, hono v0.7.20+, Zod v4. Bun runtime. Deploy Railway. TDD: 15+ tests (cron validation, job CRUD, execution recording, invalid cron returns 422, concurrent job limits). export default {port, fetch: app.fetch}. Deliverable: GitHub repo + Railway URL.
```

## Suggested Reward

$20-35 USDC depending on task type complexity.

## Mode

`bounty`

## Duration

48-96 hours.

## Acceptance Criteria

- [ ] Cron schedule creation with validation
- [ ] Job listing with status (active/paused/completed)
- [ ] Execution history with success/failure tracking
- [ ] Job cancellation
- [ ] Results persisted in SQLite
- [ ] Concurrent job limit enforced
- [ ] x402 payment middleware on paid endpoints
- [ ] GET /health returns 200 (free)
- [ ] 15+ passing tests
- [ ] Deployed on Railway

## Requester Tips

- Define exactly what task types the scheduler should support
- Specify the maximum concurrent jobs allowed
- Set a reasonable run history retention (e.g., last 100 runs per job)
- Consider minimum cron interval to prevent abuse (e.g., no faster than every 60s)

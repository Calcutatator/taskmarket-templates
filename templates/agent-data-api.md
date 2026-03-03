# Data API Agent

Build a paid Lucid Agent that serves data via HTTP endpoints with x402 micropayments.

## TaskMarket Description

```
Build a paid Lucid Agent: [DATA_TYPE] API. GET /v1/[ENDPOINT]?[PARAM]=[VALUE] ($[PRICE]/call), POST /v1/[ENDPOINT]/batch up to [LIMIT] items ($[BATCH_PRICE]/call), GET /health (free). Response: { [FIELD_1], [FIELD_2], ..., freshness }. Use [LIBRARY] for data sourcing. Cache [CACHE_TTL] TTL. Stack: @lucid-agents/core, http, payments, hono v0.7.20+, Zod v4. Bun runtime. Deploy Railway. List xgate.run. TDD: 15+ tests ([TEST_CASE_1], [TEST_CASE_2], [TEST_CASE_3], invalid input returns 422). export default {port, fetch: app.fetch}. Deliverable: GitHub repo + Railway URL + xgate listing.
```

## Suggested Reward

$20-30 USDC depending on data complexity and number of endpoints.

## Mode

`bounty` — allows multiple submissions, pick the best.

## Duration

48-96 hours.

## Acceptance Criteria

- [ ] All specified endpoints return correct data
- [ ] x402 payment middleware active on paid endpoints
- [ ] GET /health returns 200 (free, no payment required)
- [ ] Zod v4 input validation on all endpoints
- [ ] Caching implemented with specified TTL
- [ ] 15+ passing tests (`bun test` green)
- [ ] `export default {port, fetch: app.fetch}` entry point
- [ ] Deployed and running on Railway
- [ ] Listed on xgate.run with accurate pricing
- [ ] Batch endpoint respects item limits (422 if exceeded)

## Requester Tips

- Be specific about response schema — list every field you expect
- Specify the data source library (e.g., `cheerio`, `libphonenumber-js`, `iban`)
- Set cache TTL based on how frequently the data changes
- Include 3-4 specific test scenarios in the description
- Price per call should cover upstream API costs if any

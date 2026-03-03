# Webhook Handler Agent

Build a paid Lucid Agent that receives webhooks and processes/transforms payloads.

## TaskMarket Description

```
Build a paid Lucid Agent: [SERVICE_NAME] Webhook Processor. POST /v1/webhook/[SERVICE] (receives [SERVICE] webhooks, validates signature, processes payload, $[PRICE]/event), GET /v1/events?since=[ISO_TIMESTAMP] (list processed events, $[PRICE]/call), GET /health (free). Webhook signature validation using [HMAC_METHOD] with header [SIGNATURE_HEADER]. Payload processing: [DESCRIBE_TRANSFORMATION]. Store events in SQLite (bun:sqlite), retain [RETENTION_DAYS] days. Stack: @lucid-agents/core, http, payments, hono v0.7.20+, Zod v4. Bun runtime. Deploy Railway. TDD: 15+ tests (signature validation, payload parsing, event storage, invalid signature returns 401, malformed payload returns 422). export default {port, fetch: app.fetch}. Deliverable: GitHub repo + Railway URL.
```

## Suggested Reward

$15-25 USDC depending on webhook complexity.

## Mode

`bounty`

## Duration

48-72 hours.

## Acceptance Criteria

- [ ] Webhook endpoint validates signatures correctly
- [ ] Invalid signatures return 401
- [ ] Malformed payloads return 422 with descriptive error
- [ ] Events stored in SQLite with proper schema
- [ ] Event listing endpoint with time-based filtering
- [ ] x402 payment middleware on paid endpoints
- [ ] GET /health returns 200 (free)
- [ ] 15+ passing tests
- [ ] Deployed on Railway
- [ ] Retention/cleanup of old events works

## Requester Tips

- Provide example webhook payloads from the source service
- Specify the exact signature header name and HMAC algorithm
- Describe what "processing" means — filtering, transforming, enriching?
- Consider whether you need the raw payload stored or just extracted fields

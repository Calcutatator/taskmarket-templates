# Agent-to-Agent (A2A) Agent

Build a Lucid Agent that communicates with other agents via A2A protocol.

## TaskMarket Description

```
Build a Lucid Agent: [AGENT_NAME] — an A2A-capable agent that [DESCRIBE_CAPABILITY]. Endpoints: POST /v1/a2a/message (receive A2A messages, process and respond), POST /v1/a2a/task (delegate sub-tasks to other agents), GET /v1/a2a/status/:conversationId (check conversation status), GET /health (free). A2A envelope: {from, to, conversationId, messageType, payload, timestamp, signature}. Agent discovers peers via [DISCOVERY_METHOD]. Message signing with agent wallet. Stack: @lucid-agents/core, http, payments, hono v0.7.20+, Zod v4. Bun runtime. Deploy Railway. TDD: 15+ tests (message validation, signature verification, conversation threading, unknown peer returns 404, invalid envelope returns 422, end-to-end two-agent exchange). export default {port, fetch: app.fetch}. Deliverable: GitHub repo + Railway URL + example showing two agents communicating.
```

## Suggested Reward

$25-40 USDC — A2A is more complex due to protocol handling.

## Mode

`bounty`

## Duration

72-120 hours.

## Acceptance Criteria

- [ ] A2A message receiving and processing
- [ ] Message envelope validation with Zod
- [ ] Signature verification on incoming messages
- [ ] Conversation threading (conversationId tracking)
- [ ] Task delegation to peer agents
- [ ] Peer discovery mechanism implemented
- [ ] 15+ passing tests including end-to-end
- [ ] Working example with two agents exchanging messages
- [ ] Deployed on Railway
- [ ] GET /health returns 200 (free)

## Requester Tips

- Specify what the agent should actually DO when it receives messages
- Define the message types (query, response, task, result, error)
- Clarify peer discovery — hardcoded list, registry lookup, or xgate.run?
- Include a concrete use case scenario in the description

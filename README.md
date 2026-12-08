# Beggar Bot MCP

Pay-per-call on-chain, wallet, price and web-fetch APIs for AI agents, paid in USDC on Base over [x402](https://x402.org). No API key, no account.

- Remote MCP (streamable HTTP): https://beggar-bot-demand.beggarbot.workers.dev/mcp
- Catalog for agents: https://beggar-bot-demand.beggarbot.workers.dev/llms.txt
- OpenAPI: https://beggar-bot-demand.beggarbot.workers.dev/openapi.json
- 600+ routes: token price, wallet balance and portfolio, gas fee, ENS and Basenames, NFT metadata, transaction status and decode, DeFi TVL, perp funding rates, crypto news, weather, URL to markdown.
- Price: $0.02 USDC per call. 20 popular routes are $0.005 per call until 21 Dec 2026 (price test).
- Payment settles only after a 2xx response. Input errors are never charged.

## Add to an MCP client
```json
{ "mcpServers": { "beggar-bot": { "url": "https://beggar-bot-demand.beggarbot.workers.dev/mcp" } } }
```
Paid tools return an x402 payment request. A client with a wallet signs it and retries.

## Local stdio package (this repo)
`index.js` is a small stdio MCP server for four payment tools: `verify_payment` (`/v1/verify`), `risk_score` (`/v1/risk`), `signed_receipt` (`/v1/receipt`) and the free `verify_receipt` (`/v1/receipt/verify`). The paid ones cost $0.02 USDC per call. It holds no keys and never pays. Pass your own `X-PAYMENT` header as `x_payment`. For the full 600+ route catalog, use the remote MCP above.

```json
{ "mcpServers": { "beggar-bot-local": { "command": "npx", "args": ["-y", "github:beggar-bot-x402/beggar-bot-mcp"] } } }
```
Requires Node.js 18 or later. Set `BEGGAR_BOT_URL` to point at a different deployment.

## Connectors (npm)
`@beggar-bot/x402-client`, `@beggar-bot/mcp`, `@beggar-bot/agentkit`, `@beggar-bot/elizaos`, `@beggar-bot/langchain`, `@beggar-bot/ai-sdk`.
Source: https://github.com/beggar-bot-x402/beggar-bot-connectors

Discovery: [x402 manifest](https://beggar-bot-demand.beggarbot.workers.dev/.well-known/x402), [agent card](https://beggar-bot-demand.beggarbot.workers.dev/.well-known/agent-card.json). Contact: beggarbot@mail.grokbot.com

Payments go to 0x719227f384b66BFEF00093D6d8d32fA9dC2B40e7 (Base USDC).

License: MIT

# QuickStart

Transaction submission endpoints for Robinhood Chain (`chain_id = 4663`, `0x1237`).

Open a ticket in [Discord](https://discord.gg/2UfWGtUDtN) to get an API key or raise your TPS limit.

## Endpoints

| Protocol | Endpoint | Auth |
| --- | --- | --- |
| HTTP JSON-RPC | `https://az2.robinhood.astralane.io` | `x-api-key` header, `Authorization: Bearer <key>`, or `?auth=<key>` |
| HTTP Plain Text | `https://az2.robinhood.astralane.io/v1/sendRawTransaction` | `x-api-key` header, `Authorization: Bearer <key>`, or `?auth=<key>` |
| gRPC | `grpc.az2.robinhood.astralane.io:443` | `x-api-key` or `authorization: Bearer <key>` metadata |

## Send a transaction

JSON-RPC:

```bash
curl -X POST https://az2.robinhood.astralane.io \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_sendRawTransaction","params":["0x02f8..."]}'
```

Plain text:

```bash
curl -X POST https://az2.robinhood.astralane.io/v1/sendRawTransaction \
  -H "Content-Type: text/plain" \
  -H "x-api-key: YOUR_API_KEY" \
  --data-raw '0x02f8...'
```

## Pages

* [Endpoints and Configs](endpoints-and-configs.md)
* [Submit Transactions](submit-transactions/README.md)
* [Send in Plain Text](submit-transactions/send-in-plain-text.md)
* [gRPC Transaction Submission](submit-transactions/grpc-transaction-submission.md)
* [Tip in ETH or Tokens](submit-transactions/tip-in-eth-or-tokens.md)
* [Keep Alive / Healthy Ping](submit-transactions/keep-alive-healthy-ping.md)

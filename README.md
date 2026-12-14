# QuickStart

Low-latency transaction submission infrastructure for Robinhood Chain (`chain_id = 4663`, `0x1237`). Built for HFTs, market makers, and searchers who need sub-millisecond propagation to the Robinhood sequencer.

Every transaction you send routes through warm, pre-ranked execution lanes colocated in `us-east-2` (`az2`). High-tier API keys and transactions carrying a direct tip get access to reserved fastest lanes that standard traffic cannot occupy.

{% hint style="info" %}
Robinhood Chain API keys and custom TPS rate limits are issued through Discord only. Open a ticket in [our Discord](https://discord.gg/2UfWGtUDtN) to get your API key.
{% endhint %}

## Endpoints at a Glance

| Protocol | Endpoint | Auth |
| :--- | :--- | :--- |
| **HTTP JSON-RPC** | `https://az2.robinhood.astralane.io` | `x-api-key` header, `Authorization: Bearer <key>`, or `?auth=<key>` |
| **HTTP Plain Text** | `https://az2.robinhood.astralane.io/v1/sendRawTransaction` | `x-api-key` header, `Authorization: Bearer <key>`, or `?auth=<key>` |
| **gRPC Submission** | `grpc.az2.robinhood.astralane.io:443` | `x-api-key` or `authorization: Bearer <key>` metadata |

## Send Your First Transaction

Pass a `0x`-prefixed signed transaction (Legacy, EIP-2930, or EIP-1559) to `eth_sendRawTransaction` with your `x-api-key` header:

```bash
curl -X POST https://az2.robinhood.astralane.io \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_sendRawTransaction","params":["0x02f8..."]}'
```

Or skip JSON framing altogether and send the raw `0x` hex string in plain text:

```bash
curl -X POST https://az2.robinhood.astralane.io/v1/sendRawTransaction \
  -H "Content-Type: text/plain" \
  -H "x-api-key: YOUR_API_KEY" \
  --data-raw '0x02f8...'
```

## Guides

* [Endpoints and Configs](endpoints-and-configs.md): Endpoint URLs, authentication headers, chain parameters, and how to request rate limits.
* [Submit Transactions](submit-transactions/README.md): Single and batch JSON-RPC submission (`eth_sendRawTransaction` and `eth_sendBatch`), error codes, and code examples in Rust, TypeScript, and Go.
* [Send in Plain Text](submit-transactions/send-in-plain-text.md): Zero-JSON submission on `POST /v1/sendRawTransaction`.
* [gRPC Transaction Submission](submit-transactions/grpc-transaction-submission.md): HTTP/2 gRPC submission using `SubmissionService` (`SendRawTransaction` and `SendBatch`).
* [Tip in ETH or Tokens](submit-transactions/tip-in-eth-or-tokens.md): Direct tipping in native ETH, USDC, USDT, or USDG for priority lane access.
* [Keep Alive / Healthy Ping](submit-transactions/keep-alive-healthy-ping.md): Using `eth_chainId` to keep your TCP and TLS connection pool hot.

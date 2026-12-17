# Endpoints and Configs

## Endpoints

| Region | Protocol | Endpoint |
| --- | --- | --- |
| `us-east-2` (`az2`) | HTTP/1.1 JSON-RPC | `https://az2.robinhood.astralane.io` |
| `us-east-2` (`az2`) | HTTP/1.1 Plain Text | `https://az2.robinhood.astralane.io/v1/sendRawTransaction` |
| `us-east-2` (`az2`) | HTTP/2 gRPC (TLS 1.3) | `grpc.az2.robinhood.astralane.io:443` |

These endpoints only accept transaction submissions and `eth_chainId` keep-alives. Use a separate read RPC (such as `https://rpc.mainnet.chain.robinhood.com`) for nonces, gas queries, and receipts.

For lowest latency, run your sender in AWS `us-east-2` (`az2`) with persistent keep-alive connections and `TCP_NODELAY`.

## Authentication

Send your API key in one of three places on HTTP:

```http
x-api-key: YOUR_API_KEY
```

```http
Authorization: Bearer YOUR_API_KEY
```

```text
https://az2.robinhood.astralane.io/?auth=YOUR_API_KEY
```

On gRPC (`grpc.az2.robinhood.astralane.io:443`), pass `x-api-key` or `authorization: Bearer YOUR_API_KEY` in request metadata.

To request an API key or a higher TPS limit, open a ticket in [Discord](https://discord.gg/2UfWGtUDtN).

## Methods

* `eth_sendRawTransaction`: send one `0x`-prefixed signed transaction.
* `eth_sendBatch`: send 1 to 10 signed transactions in order, 5 ms apart.
* `eth_chainId`: returns `"0x1237"` (`4663`). Does not count against your rate limit.
* `POST /v1/sendRawTransaction`: send one `0x`-prefixed signed transaction as `text/plain`.
* `SubmissionService/SendRawTransaction` and `SubmissionService/SendBatch`: gRPC equivalents on `grpc.az2.robinhood.astralane.io:443`.

## Tip wallets

Official Astralane tip addresses on Robinhood Chain:

* `0x3F769d6C354F8f8252a07EbEB3f72E78001fe983`
* `0x58dA62379ee62596261A4886142f06bA01058f58`
* `0x4Bee9B75b0CdDD968af65c6Bd221AeEF9459615a`
* `0xC5847eb3A7770E4B72d56562fEf6fC74dE6eBA62`

Token contracts and examples are in [Tip in ETH or Tokens](submit-transactions/tip-in-eth-or-tokens.md).

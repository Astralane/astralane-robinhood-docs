# gRPC Transaction Submission

Submit single transactions and ordered batches over HTTP/2 gRPC.

If your trading engine already uses `tonic` or gRPC, you can send transactions directly to `grpc.az2.robinhood.astralane.io:443` using `evm.router.submission.v1.SubmissionService`.

{% hint style="info" %}
For the absolute lowest single-request wire latency, our HTTP/1.1 endpoints (`https://az2.robinhood.astralane.io` and `POST /v1/sendRawTransaction`) run on dedicated busy-polling cores that never sleep. Use the gRPC endpoint when you prefer typed protobuf calls over HTTP/2.
{% endhint %}

## Connection Details

| Setting | Value |
| :--- | :--- |
| **Endpoint** | `grpc.az2.robinhood.astralane.io:443` |
| **Transport** | TLS 1.3 with ALPN `h2` |
| **Package / Service** | `evm.router.submission.v1.SubmissionService` |
| **Auth Metadata** | `x-api-key: YOUR_API_KEY` or `authorization: Bearer YOUR_API_KEY` |

## Protobuf Definition (`submission.proto`)

Save this file as `submission.proto` in your project:

```protobuf
syntax = "proto3";
package evm.router.submission.v1;

// The API key travels in request metadata: `x-api-key`, or `authorization: Bearer <key>`.
service SubmissionService {
  rpc SendRawTransaction(SendRawTransactionRequest) returns (SendRawTransactionResponse);
  // 1 to 10 transactions, sent in order. Not atomic.
  rpc SendBatch(SendBatchRequest) returns (SendBatchResponse);
}

message SendRawTransactionRequest {
  // 0x-prefixed hex.
  string transaction = 1;
}

message SendRawTransactionResponse {
  string transaction_hash = 1;
}

message SendBatchRequest {
  repeated string transactions = 1;
}

message SendBatchResponse {
  // One per transaction, in request order.
  repeated SendBatchResult results = 1;
}

message SendBatchResult {
  oneof outcome {
    string transaction_hash = 1;
    SendError error = 2;
  }
}

message SendError {
  // The JSON-RPC error code for the same failure.
  int32 code = 1;
  string message = 2;
}
```

## Quick Test With `grpcurl`

### `SendRawTransaction`

```bash
grpcurl -H "x-api-key: YOUR_API_KEY" \
  -import-path . -proto submission.proto \
  -d '{"transaction":"0x02f873821237..."}' \
  grpc.az2.robinhood.astralane.io:443 \
  evm.router.submission.v1.SubmissionService/SendRawTransaction
```

Response:

```json
{
  "transactionHash": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a"
}
```

### `SendBatch`

```bash
grpcurl -H "x-api-key: YOUR_API_KEY" \
  -import-path . -proto submission.proto \
  -d '{"transactions":["0x02f873821237...tx0","0x02f873821237...tx1"]}' \
  grpc.az2.robinhood.astralane.io:443 \
  evm.router.submission.v1.SubmissionService/SendBatch
```

Response:

```json
{
  "results": [
    { "transactionHash": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a" },
    { "transactionHash": "0xb43e81755470b84e5bdd7d92e66042410994576e8050b0ae75f725d91d3e8f05" }
  ]
}
```

## Code Example (Rust with `tonic`)

```rust
use tonic::{
    Request,
    metadata::MetadataValue,
    transport::{Channel, ClientTlsConfig},
};

pub mod submission_pb {
    tonic::include_proto!("evm.router.submission.v1");
}

use submission_pb::{
    SendBatchRequest, SendRawTransactionRequest,
    submission_service_client::SubmissionServiceClient,
};

pub async fn connect_grpc_client() -> anyhow::Result<SubmissionServiceClient<Channel>> {
    let tls = ClientTlsConfig::new().domain_name("grpc.az2.robinhood.astralane.io");
    let channel = Channel::from_static("https://grpc.az2.robinhood.astralane.io:443")
        .tls_config(tls)?
        .tcp_nodelay(true)
        .connect()
        .await?;
    Ok(SubmissionServiceClient::new(channel))
}

pub async fn send_tx_grpc(
    client: &mut SubmissionServiceClient<Channel>,
    api_key: &str,
    signed_tx_hex: String,
) -> anyhow::Result<String> {
    let mut req = Request::new(SendRawTransactionRequest {
        transaction: signed_tx_hex,
    });
    req.metadata_mut()
        .insert("x-api-key", MetadataValue::try_from(api_key)?);

    let resp = client.send_raw_transaction(req).await?;
    Ok(resp.into_inner().transaction_hash)
}

pub async fn send_batch_grpc(
    client: &mut SubmissionServiceClient<Channel>,
    api_key: &str,
    signed_txs: Vec<String>,
) -> anyhow::Result<Vec<submission_pb::SendBatchResult>> {
    let mut req = Request::new(SendBatchRequest {
        transactions: signed_txs,
    });
    req.metadata_mut()
        .insert("x-api-key", MetadataValue::try_from(api_key)?);

    let resp = client.send_batch(req).await?;
    Ok(resp.into_inner().results)
}
```

## gRPC Status Code Mapping

| gRPC Status Code | Equivalent JSON-RPC Code | Cause |
| :--- | :--- | :--- |
| `UNAUTHENTICATED` | `-32001` | Missing, unknown, inactive, or expired API key in request metadata. |
| `RESOURCE_EXHAUSTED` | `-32005` | Your API key's submission rate limit was exceeded. |
| `INVALID_ARGUMENT` | `-32602` / `-32000` / `-32006` | Invalid transaction hex, wrong chain ID, gas fee below floor, missing required tip, or up-front batch rejection (the status message lists every failing transaction index, e.g. `batch rejected, no transaction was sent: transaction 1: wrong or missing chain ID`). |

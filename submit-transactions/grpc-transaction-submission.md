# gRPC Transaction Submission

Submit single transactions and batches over HTTP/2 gRPC at `grpc.az2.robinhood.astralane.io:443`.

| Setting | Value |
| --- | --- |
| Endpoint | `grpc.az2.robinhood.astralane.io:443` |
| Transport | TLS 1.3 (`h2`) |
| Service | `evm.router.submission.v1.SubmissionService` |
| Metadata | `x-api-key: YOUR_API_KEY` or `authorization: Bearer YOUR_API_KEY` |

## `submission.proto`

File in repo: [`proto/submission.proto`](../proto/submission.proto)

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

## `grpcurl`

Single transaction:

```bash
grpcurl -H "x-api-key: YOUR_API_KEY" \
  -import-path . -proto submission.proto \
  -d '{"transaction":"0x02f873821237..."}' \
  grpc.az2.robinhood.astralane.io:443 \
  evm.router.submission.v1.SubmissionService/SendRawTransaction
```

Batch:

```bash
grpcurl -H "x-api-key: YOUR_API_KEY" \
  -import-path . -proto submission.proto \
  -d '{"transactions":["0x02f873821237...tx0","0x02f873821237...tx1"]}' \
  grpc.az2.robinhood.astralane.io:443 \
  evm.router.submission.v1.SubmissionService/SendBatch
```

## Rust (`tonic`)

```rust
use tonic::{
    Request,
    metadata::MetadataValue,
    transport::{Channel, ClientTlsConfig},
};

pub mod pb {
    tonic::include_proto!("evm.router.submission.v1");
}

use pb::{
    SendBatchRequest, SendBatchResult, SendRawTransactionRequest,
    submission_service_client::SubmissionServiceClient,
};

pub async fn connect() -> anyhow::Result<SubmissionServiceClient<Channel>> {
    let tls = ClientTlsConfig::new().domain_name("grpc.az2.robinhood.astralane.io");
    let ch = Channel::from_static("https://grpc.az2.robinhood.astralane.io:443")
        .tls_config(tls)?
        .tcp_nodelay(true)
        .connect()
        .await?;
    Ok(SubmissionServiceClient::new(ch))
}

pub async fn send_tx(
    client: &mut SubmissionServiceClient<Channel>,
    api_key: &str,
    raw_tx: String,
) -> anyhow::Result<String> {
    let mut req = Request::new(SendRawTransactionRequest { transaction: raw_tx });
    req.metadata_mut().insert("x-api-key", MetadataValue::try_from(api_key)?);
    Ok(client.send_raw_transaction(req).await?.into_inner().transaction_hash)
}

pub async fn send_batch(
    client: &mut SubmissionServiceClient<Channel>,
    api_key: &str,
    raw_txs: Vec<String>,
) -> anyhow::Result<Vec<SendBatchResult>> {
    let mut req = Request::new(SendBatchRequest { transactions: raw_txs });
    req.metadata_mut().insert("x-api-key", MetadataValue::try_from(api_key)?);
    Ok(client.send_batch(req).await?.into_inner().results)
}
```

## Status codes

| gRPC Status | JSON-RPC Code | Cause |
| --- | --- | --- |
| `UNAUTHENTICATED` | `-32001` | Missing or invalid API key. |
| `RESOURCE_EXHAUSTED` | `-32005` | Rate limit exceeded. |
| `INVALID_ARGUMENT` | `-32602` / `-32000` / `-32006` | Invalid transaction, wrong chain ID, fee below floor, missing tip, or rejected batch. |

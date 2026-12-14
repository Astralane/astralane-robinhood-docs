# Submit Transactions

How to submit single and batch transactions over JSON-RPC.

Astralane's JSON-RPC gateway at `https://az2.robinhood.astralane.io` is a drop-in replacement for standard Ethereum transaction submission. Swap your submission URL, add your `x-api-key` header, and send signed transactions the same way you already do.

---

## `eth_sendRawTransaction`

{% hint style="info" %}
For the lowest payload overhead on single transactions, you can also use [Send in Plain Text](send-in-plain-text.md) (`POST /v1/sendRawTransaction`).
{% endhint %}

Submits one `0x`-prefixed signed transaction (Legacy, EIP-2930, or EIP-1559) through Astralane's latency-ranked sequencer lanes.

### Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `raw_hex` (`params[0]`) | `string` | Yes | A `0x`-prefixed hex-encoded signed transaction for `chain_id = 4663` (`0x1237`). |

### Example Request

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "eth_sendRawTransaction",
  "params": [
    "0x02f873821237..."
  ]
}
```

### Example Success Response

Returns the 32-byte `0x`-prefixed transaction hash:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a"
}
```

### Example Error Response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32005,
    "message": "API-key submission rate exceeded"
  }
}
```

### Code Examples

{% tabs %}
{% tab title="Rust" %}
```rust
use reqwest::{
    Client,
    header::{CONTENT_TYPE, HeaderMap, HeaderValue},
};
use serde_json::{Value, json};
use std::time::Duration;

pub fn build_client(api_key: &str) -> anyhow::Result<Client> {
    let mut headers = HeaderMap::new();
    headers.insert(CONTENT_TYPE, HeaderValue::from_static("application/json"));
    headers.insert("x-api-key", HeaderValue::from_str(api_key)?);

    Ok(Client::builder()
        .default_headers(headers)
        .tcp_nodelay(true)
        .pool_idle_timeout(Duration::from_secs(85))
        .pool_max_idle_per_host(8)
        .build()?)
}

pub async fn send_raw_transaction(
    client: &Client,
    signed_tx_hex: &str,
) -> anyhow::Result<String> {
    let body = json!({
        "jsonrpc": "2.0",
        "id": 1,
        "method": "eth_sendRawTransaction",
        "params": [signed_tx_hex]
    });

    let resp: Value = client
        .post("https://az2.robinhood.astralane.io")
        .json(&body)
        .send()
        .await?
        .json()
        .await?;

    if let Some(err) = resp.get("error") {
        anyhow::bail!("RPC error: {err}");
    }

    resp["result"]
        .as_str()
        .map(str::to_owned)
        .ok_or_else(|| anyhow::anyhow!("missing result field in response: {resp}"))
}
```
{% endtab %}

{% tab title="TypeScript" %}
```typescript
interface JsonRpcResponse<T> {
  jsonrpc: "2.0";
  id: number;
  result?: T;
  error?: { code: number; message: string; data?: unknown };
}

export async function sendRawTransaction(
  apiKey: string,
  signedTxHex: string
): Promise<string> {
  const response = await fetch("https://az2.robinhood.astralane.io", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": apiKey,
    },
    body: JSON.stringify({
      jsonrpc: "2.0",
      id: 1,
      method: "eth_sendRawTransaction",
      params: [signedTxHex],
    }),
  });

  const data: JsonRpcResponse<string> = await response.json();
  if (data.error) {
    throw new Error(`eth_sendRawTransaction failed (${data.error.code}): ${data.error.message}`);
  }
  return data.result!;
}
```
{% endtab %}

{% tab title="Go" %}
```go
package main

import (
	"bytes"
	"encoding/json"
	"fmt"
	"net/http"
	"time"
)

type rpcRequest struct {
	JSONRPC string   `json:"jsonrpc"`
	ID      int      `json:"id"`
	Method  string   `json:"method"`
	Params  []string `json:"params"`
}

type rpcError struct {
	Code    int    `json:"code"`
	Message string `json:"message"`
}

type rpcResponse struct {
	JSONRPC string    `json:"jsonrpc"`
	ID      int       `json:"id"`
	Result  string    `json:"result"`
	Error   *rpcError `json:"error,omitempty"`
}

func sendRawTransaction(client *http.Client, apiKey string, signedTxHex string) (string, error) {
	payload, err := json.Marshal(rpcRequest{
		JSONRPC: "2.0",
		ID:      1,
		Method:  "eth_sendRawTransaction",
		Params:  []string{signedTxHex},
	})
	if err != nil {
		return "", err
	}

	req, err := http.NewRequest("POST", "https://az2.robinhood.astralane.io", bytes.NewReader(payload))
	if err != nil {
		return "", err
	}
	req.Header.Set("Content-Type", "application/json")
	req.Header.Set("x-api-key", apiKey)

	resp, err := client.Do(req)
	if err != nil {
		return "", err
	}
	defer resp.Body.Close()

	var out rpcResponse
	if err := json.NewDecoder(resp.Body).Decode(&out); err != nil {
		return "", err
	}
	if out.Error != nil {
		return "", fmt.Errorf("rpc error %d: %s", out.Error.Code, out.Error.Message)
	}
	return out.Result, nil
}

func main() {
	client := &http.Client{Timeout: 5 * time.Second}
	hash, err := sendRawTransaction(client, "YOUR_API_KEY", "0x02f873821237...")
	if err != nil {
		panic(err)
	}
	fmt.Println("Submitted transaction hash:", hash)
}
```
{% endtab %}
{% endtabs %}

---

## `eth_sendBatch`

Submits an ordered list of **1 to 10** signed transactions in a single call.

Use `eth_sendBatch` when you are firing a sequence of ascending-nonce transactions from the same wallet (for example, an approval followed by a swap, or a multi-step rebalance) and need them delivered to the sequencer in order.

### How `eth_sendBatch` Works

1. **Up-front check before sending anything:** Every transaction in the array is decoded and checked against the chain ID (`4663`), size cap (`16,384` bytes), gas limit (`>= 21,000`), gas fee cap (`>= 0.03` gwei), signature bounds, and your API key's tip minimum before the first transaction is sent. If even one transaction fails those checks, **nothing in the batch is sent** and the response returns error `-32602` listing every failing index in `error.data`.
2. **Ordered 5 ms pacing:** Once the up-front checks pass, the gateway sends the transactions in order with a **5 ms gap** between consecutive sends so they reach the sequencer in the exact order you listed them. A full 10-transaction batch returns in about 45 ms.
3. **Rate limit and halt-on-failure:** Each transaction consumes 1 unit of your API key's rate limit at send time. If a transaction fails during sending (for example, if your rate limit runs out mid-batch or signature recovery fails), the gateway stops immediately and does not send the remaining transactions in the batch. Earlier transactions that were already sent stay sent: **batches are ordered, not atomic**.

### Parameters

| Parameter | Type | Required | Description |
| :--- | :--- | :--- | :--- |
| `transactions` (`params[0]`) | `string[]` | Yes | Array of **1 to 10** `0x`-prefixed signed transactions. |

### Example Request

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "eth_sendBatch",
  "params": [
    [
      "0x02f873821237...tx0",
      "0x02f873821237...tx1",
      "0x02f873821237...tx2"
    ]
  ]
}
```

### Example Response (All Sent)

Returns an array with one entry per transaction, in the same order:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    { "hash": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a" },
    { "hash": "0xb43e81755470b84e5bdd7d92e66042410994576e8050b0ae75f725d91d3e8f05" },
    { "hash": "0x6f007650bf90d30a4468f2fe20d1bd48c8e261d4160f79af6588e21f2f1bfe00" }
  ]
}
```

### Example Response (Mid-Batch Send Failure)

If transaction `0` and `1` succeed, and transaction `2` hits your API key rate limit, any transaction after `2` is not sent and returns `-32000` (`"not sent: an earlier transaction in the batch failed"`):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    { "hash": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a" },
    { "hash": "0xb43e81755470b84e5bdd7d92e66042410994576e8050b0ae75f725d91d3e8f05" },
    { "error": { "code": -32005, "message": "API-key submission rate exceeded" } },
    { "error": { "code": -32000, "message": "not sent: an earlier transaction in the batch failed" } }
  ]
}
```

### Example Response (Up-Front Batch Rejection)

If any transaction fails the pre-send validation check, no transaction is sent and the top-level JSON-RPC error lists every failing transaction index:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32602,
    "message": "batch rejected: no transaction was sent",
    "data": [
      {
        "index": 1,
        "code": -32602,
        "message": "wrong or missing chain ID"
      }
    ]
  }
}
```

### Code Examples

{% tabs %}
{% tab title="TypeScript" %}
```typescript
type BatchItemResult =
  | { hash: string; error?: never }
  | { hash?: never; error: { code: number; message: string } };

interface JsonRpcBatchResponse {
  jsonrpc: "2.0";
  id: number;
  result?: BatchItemResult[];
  error?: {
    code: number;
    message: string;
    data?: Array<{ index: number; code: number; message: string }>;
  };
}

export async function sendBatch(
  apiKey: string,
  signedTransactions: string[]
): Promise<BatchItemResult[]> {
  const response = await fetch("https://az2.robinhood.astralane.io", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": apiKey,
    },
    body: JSON.stringify({
      jsonrpc: "2.0",
      id: 1,
      method: "eth_sendBatch",
      params: [signedTransactions],
    }),
  });

  const data: JsonRpcBatchResponse = await response.json();
  if (data.error) {
    throw new Error(
      `eth_sendBatch rejected (${data.error.code}): ${data.error.message} ${
        data.error.data ? JSON.stringify(data.error.data) : ""
      }`
    );
  }
  return data.result!;
}
```
{% endtab %}

{% tab title="Rust" %}
```rust
use reqwest::Client;
use serde_json::{Value, json};

pub async fn send_batch(
    client: &Client,
    signed_txs: &[&str],
) -> anyhow::Result<Vec<Value>> {
    let body = json!({
        "jsonrpc": "2.0",
        "id": 1,
        "method": "eth_sendBatch",
        "params": [signed_txs]
    });

    let resp: Value = client
        .post("https://az2.robinhood.astralane.io")
        .json(&body)
        .send()
        .await?
        .json()
        .await?;

    if let Some(err) = resp.get("error") {
        anyhow::bail!("batch rejected: {err}");
    }

    resp["result"]
        .as_array()
        .cloned()
        .ok_or_else(|| anyhow::anyhow!("missing result array in response: {resp}"))
}
```
{% endtab %}
{% endtabs %}

---

## Error Reference

Every submission method uses the exact same error codes and messages:

| Code | Message | Cause and How to Fix |
| :--- | :--- | :--- |
| `-32001` | `unauthorized` | Missing, unknown, inactive, or expired API key. Verify your `x-api-key` header or contact us in Discord. |
| `-32005` | `API-key submission rate exceeded` | You exceeded your key's RPS or burst allowance. Open a Discord ticket to increase your rate limit. |
| `-32006` | `required direct tip missing or below API-key minimum` | Your API key policy requires an in-transaction tip transfer that is missing or below your configured minimum. See [Tip in ETH or Tokens](tip-in-eth-or-tokens.md). |
| `-32602` | `expected 0x-prefixed signed transaction` | The transaction string does not start with `0x`. |
| `-32602` | `transaction exceeds configured size limit` | The hex string has an odd number of characters or decodes to more than `16,384` bytes. |
| `-32602` | `invalid transaction hex` | The string after `0x` contains non-hexadecimal characters. |
| `-32602` | `supported transaction types: legacy, EIP-2930, EIP-1559` | Unsupported EIP-2718 transaction type byte. Use Legacy, EIP-2930 (`0x01`), or EIP-1559 (`0x02`). |
| `-32602` | `invalid signed transaction encoding` | Malformed RLP / EIP-2718 transaction payload. |
| `-32602` | `wrong or missing chain ID` | The signed transaction's chain ID is missing or is not `4663` (`0x1237`). |
| `-32602` | `invalid transaction signature` | Signature `r` or `s` is out of bounds (`s` must be low-S `<= secp256k1_n / 2`), or signer recovery failed. |
| `-32602` | `a batch holds 1 to 10 transactions` | `eth_sendBatch` was called with an empty array or more than 10 transactions. |
| `-32602` | `batch rejected: no transaction was sent` | One or more transactions in `eth_sendBatch` failed pre-send validation; see `error.data` for the failing indices. |
| `-32000` | `max priority fee per gas exceeds max fee per gas` | EIP-1559 `maxPriorityFeePerGas` is greater than `maxFeePerGas`. |
| `-32000` | `gas limit below minimum of 21000` | Transaction gas limit is less than `21,000`. |
| `-32000` | `transaction nonce would overflow` | Transaction nonce is `u64::MAX`. |
| `-32000` | `transaction fee cap below configured min_gas_price_wei` | `maxFeePerGas` (or `gasPrice`) is below `30,000,000` wei (`0.03` gwei). |
| `-32000` | `not sent: an earlier transaction in the batch failed` | Returned in `eth_sendBatch` for transactions that follow a mid-batch send failure. |
| `-32000` | `dispatch queue full` | Internal router queue is temporarily full under extreme burst load. |
| `-32000` | `router shutting down` | The gateway node is draining for maintenance. |

---

## Delivery Contract

A returned transaction hash means your transaction passed all checks and was handed off to our sequencer forwarding lanes (or written directly to our fastest pre-ranked sequencer sockets). It does **not** mean the transaction has been included in a block on-chain.

The gateway does not store a durable retry queue or automatically resubmit dropped transactions. Poll receipts on your read RPC and use your own nonce/resubmission logic.

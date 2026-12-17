# Submit Transactions

JSON-RPC submission at `https://az2.robinhood.astralane.io` (`chain_id = 4663`, `0x1237`).

## `eth_sendRawTransaction`

Send one `0x`-prefixed signed transaction. If you want to send raw hex without JSON framing, use [Send in Plain Text](send-in-plain-text.md).

```bash
curl -X POST https://az2.robinhood.astralane.io \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "eth_sendRawTransaction",
    "params": ["0x02f873821237..."]
  }'
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a"
}
```

### Nonce + signing examples

Read the wallet's `pending` nonce from `https://rpc.mainnet.chain.robinhood.com`, sign an EIP-1559 transaction for chain `4663`, and post it to Astralane.

{% tabs %}
{% tab title="Rust" %}
```rust
use alloy_consensus::{SignableTransaction, TxEip1559, TxEnvelope};
use alloy_eips::eip2718::Encodable2718;
use alloy_primitives::{Address, TxKind, U256};
use alloy_signer::SignerSync;
use alloy_signer_local::PrivateKeySigner;
use reqwest::{
    Client,
    header::{CONTENT_TYPE, HeaderMap, HeaderValue},
};
use serde_json::{Value, json};
use std::time::Duration;

const READ_RPC: &str = "https://rpc.mainnet.chain.robinhood.com";
const SEND_URL: &str = "https://az2.robinhood.astralane.io";
const CHAIN_ID: u64 = 4663;

pub fn astralane_client(api_key: &str) -> anyhow::Result<Client> {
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

pub async fn pending_nonce(read_client: &Client, wallet: Address) -> anyhow::Result<u64> {
    let resp: Value = read_client
        .post(READ_RPC)
        .json(&json!({
            "jsonrpc": "2.0",
            "id": 1,
            "method": "eth_getTransactionCount",
            "params": [format!("{wallet:#x}"), "pending"]
        }))
        .send()
        .await?
        .json()
        .await?;

    let hex_nonce = resp["result"]
        .as_str()
        .ok_or_else(|| anyhow::anyhow!("bad nonce response: {resp}"))?;
    Ok(u64::from_str_radix(hex_nonce.trim_start_matches("0x"), 16)?)
}

pub fn sign_tx(
    signer: &PrivateKeySigner,
    nonce: u64,
    to: Address,
    value: U256,
    input: Vec<u8>,
    gas_limit: u64,
    max_fee_per_gas: u128,
    max_priority_fee_per_gas: u128,
) -> anyhow::Result<String> {
    let tx = TxEip1559 {
        chain_id: CHAIN_ID,
        nonce,
        gas_limit,
        max_fee_per_gas,
        max_priority_fee_per_gas,
        to: TxKind::Call(to),
        value,
        input: input.into(),
        access_list: Default::default(),
    };

    let sig = signer.sign_hash_sync(&tx.signature_hash())?;
    let envelope = TxEnvelope::from(tx.into_signed(sig));
    Ok(format!("0x{}", hex::encode(envelope.encoded_2718())))
}

pub async fn sign_and_send(
    read_client: &Client,
    send_client: &Client,
    signer: &PrivateKeySigner,
    to: Address,
    value: U256,
) -> anyhow::Result<String> {
    let nonce = pending_nonce(read_client, signer.address()).await?;
    let raw_tx = sign_tx(
        signer,
        nonce,
        to,
        value,
        Vec::new(),
        21_000,
        50_000_000, // 0.05 gwei
        10_000_000, // 0.01 gwei priority fee (0 for no priority fee)
    )?;

    let resp: Value = send_client
        .post(SEND_URL)
        .json(&json!({
            "jsonrpc": "2.0",
            "id": 1,
            "method": "eth_sendRawTransaction",
            "params": [raw_tx]
        }))
        .send()
        .await?
        .json()
        .await?;

    if let Some(err) = resp.get("error") {
        anyhow::bail!("rpc error: {err}");
    }
    resp["result"]
        .as_str()
        .map(str::to_owned)
        .ok_or_else(|| anyhow::anyhow!("missing result: {resp}"))
}
```
{% endtab %}

{% tab title="TypeScript" %}
```typescript
import { createPublicClient, defineChain, http, parseEther, parseGwei } from "viem";
import { privateKeyToAccount } from "viem/accounts";

const robinhood = defineChain({
  id: 4663,
  name: "Robinhood Chain",
  nativeCurrency: { name: "Ether", symbol: "ETH", decimals: 18 },
  rpcUrls: { default: { http: ["https://rpc.mainnet.chain.robinhood.com"] } },
});

const readClient = createPublicClient({
  chain: robinhood,
  transport: http("https://rpc.mainnet.chain.robinhood.com"),
});

export async function signAndSend(
  apiKey: string,
  privateKey: `0x${string}`,
  to: `0x${string}`,
  ethAmount: string
): Promise<string> {
  const account = privateKeyToAccount(privateKey);

  const nonce = await readClient.getTransactionCount({
    address: account.address,
    blockTag: "pending",
  });

  const rawTx = await account.signTransaction({
    chainId: 4663,
    type: "eip1559",
    nonce,
    to,
    value: parseEther(ethAmount),
    gas: 21000n,
    maxFeePerGas: parseGwei("0.05"),
    maxPriorityFeePerGas: parseGwei("0.01"),
  });

  const res = await fetch("https://az2.robinhood.astralane.io", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": apiKey,
    },
    body: JSON.stringify({
      jsonrpc: "2.0",
      id: 1,
      method: "eth_sendRawTransaction",
      params: [rawTx],
    }),
  });

  const body = await res.json();
  if (body.error) {
    throw new Error(`${body.error.code}: ${body.error.message}`);
  }
  return body.result;
}
```
{% endtab %}

{% tab title="Go" %}
```go
package main

import (
	"bytes"
	"context"
	"crypto/ecdsa"
	"encoding/json"
	"fmt"
	"math/big"
	"net/http"
	"time"

	"github.com/ethereum/go-ethereum/common"
	"github.com/ethereum/go-ethereum/common/hexutil"
	"github.com/ethereum/go-ethereum/core/types"
	"github.com/ethereum/go-ethereum/crypto"
	"github.com/ethereum/go-ethereum/ethclient"
)

const (
	readRPC = "https://rpc.mainnet.chain.robinhood.com"
	sendURL = "https://az2.robinhood.astralane.io"
	chainID = 4663
)

func signAndSend(
	ctx context.Context,
	rpc *ethclient.Client,
	client *http.Client,
	apiKey string,
	key *ecdsa.PrivateKey,
	to common.Address,
	valueWei *big.Int,
) (string, error) {
	nonce, err := rpc.PendingNonceAt(ctx, crypto.PubkeyToAddress(key.PublicKey))
	if err != nil {
		return "", err
	}

	cid := big.NewInt(chainID)
	tx := types.NewTx(&types.DynamicFeeTx{
		ChainID:   cid,
		Nonce:     nonce,
		GasTipCap: big.NewInt(10_000_000), // 0.01 gwei
		GasFeeCap: big.NewInt(50_000_000), // 0.05 gwei
		Gas:       21_000,
		To:        &to,
		Value:     valueWei,
	})

	signed, err := types.SignTx(tx, types.NewLondonSigner(cid), key)
	if err != nil {
		return "", err
	}
	raw, err := signed.MarshalBinary()
	if err != nil {
		return "", err
	}

	payload, _ := json.Marshal(map[string]any{
		"jsonrpc": "2.0",
		"id":      1,
		"method":  "eth_sendRawTransaction",
		"params":  []string{hexutil.Encode(raw)},
	})
	req, err := http.NewRequestWithContext(ctx, "POST", sendURL, bytes.NewReader(payload))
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

	var out struct {
		Result string `json:"result"`
		Error  *struct {
			Code    int    `json:"code"`
			Message string `json:"message"`
		} `json:"error"`
	}
	if err := json.NewDecoder(resp.Body).Decode(&out); err != nil {
		return "", err
	}
	if out.Error != nil {
		return "", fmt.Errorf("rpc %d: %s", out.Error.Code, out.Error.Message)
	}
	return out.Result, nil
}

func main() {
	ctx := context.Background()
	rpc, _ := ethclient.DialContext(ctx, readRPC)
	key, _ := crypto.HexToECDSA("YOUR_PRIVATE_KEY_WITHOUT_0X")
	client := &http.Client{Timeout: 5 * time.Second}

	hash, err := signAndSend(
		ctx,
		rpc,
		client,
		"YOUR_API_KEY",
		key,
		common.HexToAddress("0x3F769d6C354F8f8252a07EbEB3f72E78001fe983"),
		big.NewInt(1_000_000_000_000_000),
	)
	if err != nil {
		panic(err)
	}
	fmt.Println(hash)
}
```
{% endtab %}
{% endtabs %}

## `eth_sendBatch`

Send 1–10 signed transactions in order (such as `nonce` followed by `nonce + 1`).

* Transactions leave in array order with a **5 ms** interval between them.
* Each transaction uses 1 unit of your rate limit. If a send fails mid-batch, later items in the array are not sent.
* Batches are not atomic and do not have revert protection.

```bash
curl -X POST https://az2.robinhood.astralane.io \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{
    "jsonrpc": "2.0",
    "id": 1,
    "method": "eth_sendBatch",
    "params": [[
      "0x02f873821237...tx0",
      "0x02f873821237...tx1"
    ]]
  }'
```

All sent:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    { "hash": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a" },
    { "hash": "0xb43e81755470b84e5bdd7d92e66042410994576e8050b0ae75f725d91d3e8f05" }
  ]
}
```

Mid-batch failure:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": [
    { "hash": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a" },
    { "error": { "code": -32005, "message": "API-key submission rate exceeded" } },
    { "error": { "code": -32000, "message": "not sent: an earlier transaction in the batch failed" } }
  ]
}
```

Rejected before send (`error.data` lists failing indices):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32602,
    "message": "batch rejected: no transaction was sent",
    "data": [
      { "index": 1, "code": -32602, "message": "wrong or missing chain ID" }
    ]
  }
}
```

## Errors

| Code | Message | Meaning |
| --- | --- | --- |
| `-32001` | `unauthorized` | Missing, unknown, inactive, or expired API key. |
| `-32005` | `API-key submission rate exceeded` | Over your key's RPS or burst limit. |
| `-32005` | `dispatch unavailable or full` | Internal queue full during a burst. |
| `-32006` | `required direct tip missing or below API-key minimum` | Tip transfer missing or below your key's minimum. See [Tip in ETH or Tokens](tip-in-eth-or-tokens.md). |
| `-32602` | `wrong or missing chain ID` | Transaction chain ID is not `4663`. |
| `-32602` | `a batch holds 1 to 10 transactions` | Empty batch or more than 10 transactions. |
| `-32602` | `batch rejected: no transaction was sent` | Batch failed validation; check `error.data`. |
| `-32000` | `transaction fee cap below configured min_gas_price_wei` | `maxFeePerGas` or `gasPrice` is below the fee floor. |
| `-32000` | `not sent: an earlier transaction in the batch failed` | Item skipped because an earlier item in the batch failed. |

## Optimistic return

Getting a hash back means the transaction passed local checks and was sent to the sequencer. It does not confirm block inclusion, and there are no automatic retries. Check receipts on your read RPC before resending.

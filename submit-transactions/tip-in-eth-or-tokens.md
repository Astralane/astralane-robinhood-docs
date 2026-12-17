# Tip in ETH or Tokens

You can pay direct tips in native ETH or in USDC, USDT, or USDG on Robinhood Chain (`chain_id = 4663`). A valid tip satisfies your API key's tip minimum (if one is set on your key) and routes the transaction over priority lanes.

## Tip wallets

Send tips from any wallet to any of these addresses:

* `0x3F769d6C354F8f8252a07EbEB3f72E78001fe983`
* `0x58dA62379ee62596261A4886142f06bA01058f58`
* `0x4Bee9B75b0CdDD968af65c6Bd221AeEF9459615a`
* `0xC5847eb3A7770E4B72d56562fEf6fC74dE6eBA62`

## Supported tokens

| Token | Contract | Decimals | `$0.25` amount |
| --- | --- | --- | --- |
| USDC | `0x80e0e24718dbFcad49ECAA6F1e6C89A190586cA8` | `6` | `250000` |
| USDT | `0xE246BC49b0598d7Cd9f0eAD48B885034f1254380` | `6` | `250000` |
| USDG | `0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168` | `6` | `250000` |

## Tip format

Only top-level transaction fields (`to`, `value`, `input`) are checked. Internal contract transfers are not detected.

* **Native ETH:** `to` is one of the 4 tip wallets, `value > 0`, and `input` is empty (`0x`).
* **USDC / USDT / USDG:** `to` is one of the 3 token contracts, `value = 0`, and `input` is a 68-byte ERC-20 `transfer(address,uint256)` (`0xa9059cbb` + 32-byte recipient + 32-byte non-zero amount) to one of the 4 tip wallets.

If your API key requires a minimum tip and none is present, the request fails with `-32006` (`"required direct tip missing or below API-key minimum"`).

## Examples: trade + tip batch

Read the `pending` nonce, sign your trade at `nonce` and the tip at `nonce + 1` to one of the tip wallets, and send both through [`eth_sendBatch`](README.md#eth_sendbatch).

{% tabs %}
{% tab title="Rust" %}
```rust
use alloy_consensus::{SignableTransaction, TxEip1559, TxEnvelope};
use alloy_eips::eip2718::Encodable2718;
use alloy_primitives::{Address, TxKind, U256, address};
use alloy_signer::SignerSync;
use alloy_signer_local::PrivateKeySigner;
use reqwest::Client;
use serde_json::{Value, json};

const READ_RPC: &str = "https://rpc.mainnet.chain.robinhood.com";
const SEND_URL: &str = "https://az2.robinhood.astralane.io";
const CHAIN_ID: u64 = 4663;

pub const TIP_WALLETS: [Address; 4] = [
    address!("3F769d6C354F8f8252a07EbEB3f72E78001fe983"),
    address!("58dA62379ee62596261A4886142f06bA01058f58"),
    address!("4Bee9B75b0CdDD968af65c6Bd221AeEF9459615a"),
    address!("C5847eb3A7770E4B72d56562fEf6fC74dE6eBA62"),
];

pub const USDC: Address = address!("80e0e24718dbFcad49ECAA6F1e6C89A190586cA8");
pub const USDT: Address = address!("E246BC49b0598d7Cd9f0eAD48B885034f1254380");
pub const USDG: Address = address!("5fc5360D0400a0Fd4f2af552ADD042D716F1d168");

pub fn erc20_tip_calldata(tip_wallet: Address, amount_micros: u64) -> Vec<u8> {
    let mut data = Vec::with_capacity(68);
    data.extend_from_slice(&[0xa9, 0x05, 0x9c, 0xbb]);
    data.extend_from_slice(&[0u8; 12]);
    data.extend_from_slice(tip_wallet.as_slice());
    data.extend_from_slice(&U256::from(amount_micros).to_be_bytes::<32>());
    data
}

fn sign_tx(
    signer: &PrivateKeySigner,
    nonce: u64,
    to: Address,
    value: U256,
    input: Vec<u8>,
    gas_limit: u64,
) -> anyhow::Result<String> {
    let tx = TxEip1559 {
        chain_id: CHAIN_ID,
        nonce,
        gas_limit,
        max_fee_per_gas: 50_000_000,
        max_priority_fee_per_gas: 10_000_000,
        to: TxKind::Call(to),
        value,
        input: input.into(),
        access_list: Default::default(),
    };
    let sig = signer.sign_hash_sync(&tx.signature_hash())?;
    let envelope = TxEnvelope::from(tx.into_signed(sig));
    Ok(format!("0x{}", hex::encode(envelope.encoded_2718())))
}

pub async fn send_trade_and_tip(
    read_client: &Client,
    send_client: &Client,
    signer: &PrivateKeySigner,
    trade_to: Address,
    trade_data: Vec<u8>,
    tip_wei: U256,
) -> anyhow::Result<Value> {
    let nonce_resp: Value = read_client
        .post(READ_RPC)
        .json(&json!({
            "jsonrpc": "2.0",
            "id": 1,
            "method": "eth_getTransactionCount",
            "params": [format!("{:#x}", signer.address()), "pending"]
        }))
        .send()
        .await?
        .json()
        .await?;
    let nonce = u64::from_str_radix(
        nonce_resp["result"].as_str().unwrap_or("0x0").trim_start_matches("0x"),
        16,
    )?;

    let tip_wallet = TIP_WALLETS[(nonce as usize) % TIP_WALLETS.len()];

    let trade_tx = sign_tx(signer, nonce, trade_to, U256::ZERO, trade_data, 200_000)?;
    let tip_tx = sign_tx(signer, nonce + 1, tip_wallet, tip_wei, Vec::new(), 21_000)?;

    // For a $0.25 USDC tip instead of native ETH:
    // let tip_tx = sign_tx(signer, nonce + 1, USDC, U256::ZERO, erc20_tip_calldata(tip_wallet, 250_000), 65_000)?;

    Ok(send_client
        .post(SEND_URL)
        .json(&json!({
            "jsonrpc": "2.0",
            "id": 1,
            "method": "eth_sendBatch",
            "params": [[trade_tx, tip_tx]]
        }))
        .send()
        .await?
        .json()
        .await?)
}
```
{% endtab %}

{% tab title="TypeScript" %}
```typescript
import {
  createPublicClient,
  defineChain,
  encodeFunctionData,
  http,
  parseAbi,
  parseEther,
  parseGwei,
  parseUnits,
} from "viem";
import { privateKeyToAccount } from "viem/accounts";

export const TIP_WALLETS = [
  "0x3F769d6C354F8f8252a07EbEB3f72E78001fe983",
  "0x58dA62379ee62596261A4886142f06bA01058f58",
  "0x4Bee9B75b0CdDD968af65c6Bd221AeEF9459615a",
  "0xC5847eb3A7770E4B72d56562fEf6fC74dE6eBA62",
] as const;

export const USDC = "0x80e0e24718dbFcad49ECAA6F1e6C89A190586cA8";
export const USDT = "0xE246BC49b0598d7Cd9f0eAD48B885034f1254380";
export const USDG = "0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168";

const ERC20_ABI = parseAbi(["function transfer(address to, uint256 amount) returns (bool)"]);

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

export async function sendTradeAndTip(
  apiKey: string,
  privateKey: `0x${string}`,
  tradeTo: `0x${string}`,
  tradeData: `0x${string}`,
  ethTip = "0.0001"
) {
  const account = privateKeyToAccount(privateKey);
  const nonce = await readClient.getTransactionCount({
    address: account.address,
    blockTag: "pending",
  });

  const tipWallet = TIP_WALLETS[nonce % TIP_WALLETS.length];

  const tradeTx = await account.signTransaction({
    chainId: 4663,
    type: "eip1559",
    nonce,
    to: tradeTo,
    value: 0n,
    data: tradeData,
    gas: 200000n,
    maxFeePerGas: parseGwei("0.05"),
    maxPriorityFeePerGas: parseGwei("0.01"),
  });

  const tipTx = await account.signTransaction({
    chainId: 4663,
    type: "eip1559",
    nonce: nonce + 1,
    to: tipWallet,
    value: parseEther(ethTip),
    data: "0x",
    gas: 21000n,
    maxFeePerGas: parseGwei("0.05"),
    maxPriorityFeePerGas: parseGwei("0.01"),
  });

  // For a $0.25 USDC tip instead of ETH:
  // const usdcData = encodeFunctionData({
  //   abi: ERC20_ABI,
  //   functionName: "transfer",
  //   args: [tipWallet, parseUnits("0.25", 6)],
  // });

  const res = await fetch("https://az2.robinhood.astralane.io", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": apiKey,
    },
    body: JSON.stringify({
      jsonrpc: "2.0",
      id: 1,
      method: "eth_sendBatch",
      params: [[tradeTx, tipTx]],
    }),
  });

  return res.json();
}
```
{% endtab %}
{% endtabs %}

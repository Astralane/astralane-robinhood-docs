# Tip in ETH or Tokens

How direct tipping works on Robinhood Chain (`chain_id = 4663`).

You can pay a direct tip in native ETH or in any of three 6-decimal stablecoins (**USDC**, **USDT**, or **USDG**). A recognized tip transaction does two things:

1. **Satisfies your API key's tip minimum** if your key policy has a minimum ETH or USD tip configured.
2. **Unlocks reserved priority lanes:** Our gateway reserves its two fastest pre-ranked sequencer sockets exclusively for high-tier keys and tip transactions.

## Tip Recipient Wallets

You can send tips from any wallet to any of Astralane's official tip wallets on Robinhood Chain:

* `0x3F769d6C354F8f8252a07EbEB3f72E78001fe983`
* `0x58dA62379ee62596261A4886142f06bA01058f58`
* `0x4Bee9B75b0CdDD968af65c6Bd221AeEF9459615a`
* `0xC5847eb3A7770E4B72d56562fEf6fC74dE6eBA62`

## How the Gateway Detects a Tip

The gateway inspects the top-level fields of your signed transaction (`to`, `value`, and `input`). Internal contract calls are not scanned: the transaction itself must be a direct ETH transfer or a direct ERC-20 `transfer(address,uint256)` call.

### Option 1: Native ETH Tip

Your transaction is recognized as a native ETH tip when all three hold:

* `to` is one of Astralane's allowlisted tip recipient addresses.
* `value` is greater than `0` (in wei, 18 decimals).
* `input` (calldata) is empty (`0x`).

### Option 2: Token Tip (USDC, USDT, or USDG)

Your transaction is recognized as a stablecoin tip when all five hold:

* `to` is one of the three verified token contract addresses on Robinhood Chain listed below.
* `value` is `0`.
* `input` is exactly **68 bytes** (`0xa9059cbb` selector for `transfer(address,uint256)` + 32-byte zero-padded recipient address + 32-byte big-endian amount).
* The `recipient` inside the calldata is one of Astralane's allowlisted tip recipient addresses.
* The `amount` inside the calldata is greater than `0`.

## Supported Token Contracts on Robinhood Chain

All three supported stablecoins use **6 decimals**, and 1 token unit (`1,000,000` raw units) counts as `$1.00` (`1,000,000` USD micros):

| Token | Contract Address | Decimals | Example (`$0.25` tip) |
| :--- | :--- | :--- | :--- |
| **USDC** | `0x80e0e24718dbFcad49ECAA6F1e6C89A190586cA8` | `6` | `250000` (`0.25` USDC) |
| **USDT** | `0xE246BC49b0598d7Cd9f0eAD48B885034f1254380` | `6` | `250000` (`0.25` USDT) |
| **USDG** | `0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168` | `6` | `250000` (`0.25` USDG) |

## Code Examples

When sending a trade followed by a tip (or a tip followed by a trade), use [`eth_sendBatch`](README.md#eth_sendbatch) so both transactions are validated together and delivered to the sequencer in order.

{% tabs %}
{% tab title="TypeScript (viem)" %}
```typescript
import { encodeFunctionData, parseAbi, parseEther, parseUnits } from "viem";

const ERC20_TRANSFER_ABI = parseAbi([
  "function transfer(address to, uint256 amount) returns (bool)",
]);

export const ROBINHOOD_USDC = "0x80e0e24718dbFcad49ECAA6F1e6C89A190586cA8";
export const ROBINHOOD_USDT = "0xE246BC49b0598d7Cd9f0eAD48B885034f1254380";
export const ROBINHOOD_USDG = "0x5fc5360D0400a0Fd4f2af552ADD042D716F1d168";

// 1. Build a native ETH tip transaction (empty data, value > 0)
export function buildEthTipTx(tipRecipient: `0x${string}`, ethAmount: string, nonce: number) {
  return {
    chainId: 4663,
    to: tipRecipient,
    value: parseEther(ethAmount),
    data: "0x" as const,
    gas: 21000n,
    maxFeePerGas: 30_000_000n, // >= 0.03 gwei
    maxPriorityFeePerGas: 0n,
    nonce,
  };
}

// 2. Build a 6-decimal USDC / USDT / USDG tip transaction (68-byte transfer calldata, value = 0)
export function buildTokenTipTx(
  tokenContract: `0x${string}`,
  tipRecipient: `0x${string}`,
  usdAmount: string,
  nonce: number
) {
  const data = encodeFunctionData({
    abi: ERC20_TRANSFER_ABI,
    functionName: "transfer",
    args: [tipRecipient, parseUnits(usdAmount, 6)],
  });

  return {
    chainId: 4663,
    to: tokenContract,
    value: 0n,
    data,
    gas: 65000n,
    maxFeePerGas: 30_000_000n,
    maxPriorityFeePerGas: 0n,
    nonce,
  };
}
```
{% endtab %}

{% tab title="Rust (alloy)" %}
```rust
use alloy_primitives::{Address, Bytes, U256};

/// Builds the exact 68-byte ERC-20 `transfer(address,uint256)` calldata required for a token tip.
pub fn encode_erc20_tip_calldata(recipient: Address, amount_micros: u64) -> Bytes {
    let mut data = Vec::with_capacity(68);
    // Function selector: transfer(address,uint256) = 0xa9059cbb
    data.extend_from_slice(&[0xa9, 0x05, 0x9c, 0xbb]);
    // 12 zero bytes + 20-byte recipient address
    data.extend_from_slice(&[0u8; 12]);
    data.extend_from_slice(recipient.as_slice());
    // 32-byte big-endian amount (in 6-decimal token units / USD micros)
    data.extend_from_slice(&U256::from(amount_micros).to_be_bytes::<32>());
    Bytes::from(data)
}
```
{% endtab %}
{% endtabs %}

## Tip Minimum Enforcement Rules

If your API key has a required tip minimum configured on your policy:

* If only a **minimum ETH tip** (`min_tip_eth_wei`) is set on your key, you must tip in native ETH at or above that wei amount.
* If only a **minimum USD tip** (`min_tip_usd_micros`) is set on your key, you must tip in USDC, USDT, or USDG at or above that USD micro amount.
* If **both** minimums are set on your key, you can satisfy the requirement with either a qualifying native ETH tip or a qualifying USDC/USDT/USDG tip.
* If a required tip is missing or below your key's minimum, the gateway rejects the transaction with JSON-RPC error `-32006`: `"required direct tip missing or below API-key minimum"`.

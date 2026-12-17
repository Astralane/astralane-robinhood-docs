# Keep Alive / Healthy Ping

Call `eth_chainId` every 2–5 seconds on the same HTTP/1.1 client you use for `eth_sendRawTransaction` so idle connections don't go cold.

* Uses your `x-api-key` header and returns `"0x1237"` (`4663`).
* Does not count against your submission rate limit.
* Reuse the same connection pool; pinging on a separate client does not keep your sender sockets warm.

```bash
curl -X POST https://az2.robinhood.astralane.io \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_chainId","params":[]}'
```

Response:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x1237"
}
```

## Rust background loop

```rust
use reqwest::Client;
use serde_json::json;
use std::time::Duration;

pub async fn keep_warm(send_client: Client) {
    let body = json!({
        "jsonrpc": "2.0",
        "id": 1,
        "method": "eth_chainId",
        "params": []
    });
    let mut tick = tokio::time::interval(Duration::from_secs(2));
    loop {
        tick.tick().await;
        let _ = send_client
            .post("https://az2.robinhood.astralane.io")
            .json(&body)
            .send()
            .await;
    }
}
```

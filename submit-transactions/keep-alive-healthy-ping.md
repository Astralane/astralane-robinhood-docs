# Keep Alive / Healthy Ping

Keep your HTTP/1.1 connection pool warm so you never pay a TCP or TLS handshake when a trade triggers.

## Why Keep-Alive Matters

Opening a fresh TCP and TLS 1.3 connection costs multiple network round trips before a single byte of your transaction leaves your server. Even on an already-open socket, an idle TCP path decays over several seconds.

Calling `eth_chainId` on your existing HTTP client every **1 to 5 seconds** during quiet periods keeps:

* Your client's TCP and TLS session open (`Connection: keep-alive`).
* The Linux kernel's congestion window and routing cache warm.
* Our gateway's active-traffic state hot without consuming your transaction submission quota.

{% hint style="info" %}
`eth_chainId` requires a valid API key (`x-api-key` header), returns `"0x1237"` (`4663`), and does **not** consume any of your `eth_sendRawTransaction` rate-limit quota.
{% endhint %}

## Ping With `eth_chainId`

### Request

```bash
curl -X POST https://az2.robinhood.astralane.io \
  -H "Content-Type: application/json" \
  -H "x-api-key: YOUR_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"eth_chainId","params":[]}'
```

### Response

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": "0x1237"
}
```

## Code Examples

{% tabs %}
{% tab title="Rust" %}
```rust
use reqwest::{
    Client,
    header::{CONTENT_TYPE, HeaderMap, HeaderValue},
};
use serde_json::json;
use std::time::Duration;

pub fn build_keep_alive_client(api_key: &str) -> anyhow::Result<Client> {
    let mut headers = HeaderMap::new();
    headers.insert(CONTENT_TYPE, HeaderValue::from_static("application/json"));
    headers.insert("x-api-key", HeaderValue::from_str(api_key)?);

    Ok(Client::builder()
        .default_headers(headers)
        .tcp_nodelay(true)
        .tcp_keepalive(Duration::from_secs(15))
        .pool_idle_timeout(Duration::from_secs(85))
        .pool_max_idle_per_host(8)
        .build()?)
}

/// Spawn this background loop once to keep your HTTP/1.1 pool warm.
pub async fn run_keep_alive_loop(client: Client) {
    let ping_body = json!({
        "jsonrpc": "2.0",
        "id": 1,
        "method": "eth_chainId",
        "params": []
    });

    let mut interval = tokio::time::interval(Duration::from_secs(2));
    loop {
        interval.tick().await;
        let _ = client
            .post("https://az2.robinhood.astralane.io")
            .json(&ping_body)
            .send()
            .await;
    }
}
```
{% endtab %}

{% tab title="TypeScript" %}
```typescript
import https from "node:https";

// Reuse one persistent HTTPS agent with keepAlive and TCP_NODELAY enabled
export const keepAliveAgent = new https.Agent({
  keepAlive: true,
  keepAliveMsecs: 15_000,
  maxSockets: 8,
  maxFreeSockets: 8,
});

export async function pingChainId(apiKey: string): Promise<string> {
  const response = await fetch("https://az2.robinhood.astralane.io", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": apiKey,
    },
    body: JSON.stringify({
      jsonrpc: "2.0",
      id: 1,
      method: "eth_chainId",
      params: [],
    }),
  });

  const data = await response.json();
  return data.result; // "0x1237"
}

// Call every 2 seconds when idle to keep sockets hot
export function startKeepAliveTimer(apiKey: string, intervalMs = 2000): NodeJS.Timeout {
  return setInterval(() => {
    pingChainId(apiKey).catch(() => {});
  }, intervalMs);
}
```
{% endtab %}

{% tab title="Go" %}
```go
package main

import (
	"bytes"
	"io"
	"net"
	"net/http"
	"time"
)

func newKeepAliveClient() *http.Client {
	transport := &http.Transport{
		DialContext: (&net.Dialer{
			Timeout:   3 * time.Second,
			KeepAlive: 15 * time.Second,
		}).DialContext,
		MaxIdleConns:        8,
		MaxIdleConnsPerHost: 8,
		IdleConnTimeout:     85 * time.Second,
	}
	return &http.Client{
		Transport: transport,
		Timeout:   5 * time.Second,
	}
}

func startKeepAliveLoop(client *http.Client, apiKey string) {
	payload := []byte(`{"jsonrpc":"2.0","id":1,"method":"eth_chainId","params":[]}`)
	ticker := time.NewTicker(2 * time.Second)
	for range ticker.C {
		req, err := http.NewRequest("POST", "https://az2.robinhood.astralane.io", bytes.NewReader(payload))
		if err != nil {
			continue
		}
		req.Header.Set("Content-Type", "application/json")
		req.Header.Set("x-api-key", apiKey)
		resp, err := client.Do(req)
		if err == nil {
			_, _ = io.Copy(io.Discard, resp.Body)
			resp.Body.Close()
		}
	}
}
```
{% endtab %}
{% endtabs %}

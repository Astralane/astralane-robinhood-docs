# Send in Plain Text

`POST /v1/sendRawTransaction` takes one `0x`-prefixed signed transaction as raw text, with no JSON body.

Pass your API key in `x-api-key`, `Authorization: Bearer <key>`, or `?auth=<key>`. Using `?auth=` with `Content-Type: text/plain` also avoids browser CORS preflight.

## Examples

With `x-api-key` header:

```bash
curl -X POST https://az2.robinhood.astralane.io/v1/sendRawTransaction \
  -H "Content-Type: text/plain" \
  -H "x-api-key: YOUR_API_KEY" \
  --data-raw '0x02f873821237...'
```

With `?auth=` query parameter:

```bash
curl -X POST 'https://az2.robinhood.astralane.io/v1/sendRawTransaction?auth=YOUR_API_KEY' \
  -H "Content-Type: text/plain" \
  --data-raw '0x02f873821237...'
```

## Response

Returns JSON with `"id": null`:

```json
{
  "jsonrpc": "2.0",
  "id": null,
  "result": "0x8aea3fa6c208fa96a2adef27501a92ec8277b344cf1a04846b73f249cbbdcc7a"
}
```

| HTTP Status | Code | Meaning |
| --- | --- | --- |
| `200 OK` | None | Accepted and forwarded. |
| `401 Unauthorized` | `-32001` | Missing or invalid API key. |
| `429 Too Many Requests` | `-32005` | Rate limit exceeded. |
| `413 Payload Too Large` | `-32600` | Body over size limit. |
| `400 Bad Request` | `-32600` / `-32602` / `-32000` / `-32006` | Invalid transaction or missing required tip. |

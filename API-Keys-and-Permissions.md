**English** · [中文](API-Keys-and-Permissions_zh)

# Gateway keys and permissions

CrossLink works with two kinds of keys. Keep them apart:

- **Provider key.** The key a model provider issued to you, such as a DeepSeek or OpenAI key. You enter it once, under **Providers**. CrossLink stores it encrypted and uses it to call the provider.
- **Gateway key.** A key that CrossLink issues, with the prefix `cl-` followed by 48 hexadecimal characters. Your applications send this one. It can be restricted.

This page is about gateway keys.

## Create a key

1. In the [dashboard](http://localhost), open **API Keys**.
2. Create a key and give it a name that says what it is for, such as the application or environment.
3. Copy the key right away. CrossLink stores keys hashed, so the full value cannot be shown again. If you lose it, create a new key or regenerate it.
4. Give the key to your application. See [Point your app at CrossLink](Client-Setup).

Create one key per application or environment. When one key leaks or needs to be replaced, the others keep working.

## What a key can be restricted to

A new key with no restrictions can call every enabled model through both protocols. Narrow that down to what the application needs.

| Field in the form | What it limits |
|---|---|
| **Allowed Models** | The public Model Names the key may call. Type a model name and press Enter. `GET /v1/models` lists only these for that key. |
| **Allowed Routes** | `openai` for `/v1/chat/completions`, `anthropic` for `/v1/messages`, or both. |

A key can also carry limits:

| Field in the form | What it limits |
|---|---|
| **RPM Limit**, **TPM Limit** | Requests and tokens per minute. |
| **Budget Limit**, **Budget Period** | What the key may spend in a period: daily, weekly or monthly. |
| **Max Calls**, **Call Period** | How many calls the key may make in a period. |
| **Expiration** | When the key stops working. Choose a number of days, a date, or never. |

Enter `0` in a limit field to leave it unlimited.

## Example: a key for one model

Your application calls `team-chat` through the OpenAI SDK.

1. Click **Create Key** and give the key a name.
2. Under **Allowed Models**, enter `team-chat`.
3. Under **Allowed Routes**, choose `openai`.
4. Click **Copy & Close** in the **Key Created** dialog. The key is shown only this once.
5. Use the key with base URL `http://localhost/v1`.

To try the same model from the Anthropic SDK as well, allow the `anthropic` protocol too and use base URL `http://localhost`. See [First request](First-Request).

## What the client sees

Errors come back in the format of the request: OpenAI-style for `/v1/chat/completions`, Anthropic-style for `/v1/messages`. The `type` field names the reason.

| HTTP status | `type` | Meaning |
|---|---|---|
| `401` | `authentication_error` | The key is missing, unknown or disabled. |
| `403` | `permission_error` | The key may not use this model or protocol. |
| `429` | `rate_limit_error` | A request or token limit was reached. |
| `429` | `token_quota_exceeded`, `call_limit_exceeded`, `budget_exceeded` | The key used up a quota set on it. |
| `400` | `invalid_request_error` | The request body is malformed. |

## Check the usage of a key

In the dashboard, open **Operations** and then **Request Logs** to see each request with its tokens, cost and status. **Usage Statistics** shows the totals. A key holder can also query the usage of that key directly:

```bash
curl -sS http://localhost/v1/usage \
  -H "Authorization: Bearer $CROSSLINK_API_KEY"
```

The response format is in the OpenAPI spec at `http://localhost/openapi.json`.

## Replace or retire a key

- **Regenerate** a key to get a new value. Use it when a key may have leaked.
- **Disable** a key to stop it temporarily.
- **Delete** a key when nothing uses it any more.

Applications that still send the old key get `401` after you regenerate or disable it.

## Keep existing keys when you migrate

Applications that already hold a provider key can keep it. CrossLink can import such keys, so the only change on the client is the base URL. See [Migrate to CrossLink](Migrate-to-CrossLink).

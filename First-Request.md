**English** · [中文](First-Request_zh)

# First request

This page gets one response out of CrossLink. There are two ways:

- **Try it without a provider key.** The built-in demo answers with a simulated response. It costs nothing and calls no upstream.
- **Use a real provider.** Complete [Connect a provider](Connect-a-Provider) and [Gateway keys](API-Keys-and-Permissions) first.

Run every command from the repository root, in the same shell session.

## Try it without a provider key

Demo mode adds two simulated models, `mock-gpt4` and `mock-sonnet`, and a demo key that can call them. Run this once, on a fresh install. It needs OpenSSL.

```bash
export CROSSLINK_MODEL=mock-gpt4
demo_token=$(openssl rand -hex 24) &&
export CROSSLINK_API_KEY="cl-demo-$demo_token" &&
printf '\nDEMO_ENABLED=true\nDEMO_API_KEY=%s\n' "$CROSSLINK_API_KEY" >> .env &&
docker compose --env-file .env -f deployments/docker-compose.prod.yaml up -d --wait
```

The last command restarts the gateway so that it reads the new settings. If `.env` already contains `DEMO_ENABLED` or `DEMO_API_KEY`, edit those lines instead of appending them again.

The dashboard also has a [demo page](http://localhost/demo).

## Use a real provider

You need one provider with a working key, one enabled model, and a gateway key allowed to call it. This page uses `team-chat`, the model name from [Connect a provider](Connect-a-Provider).

```bash
export CROSSLINK_MODEL=team-chat
read -rs -p 'CrossLink API key: ' CROSSLINK_API_KEY && echo
export CROSSLINK_API_KEY
```

Paste the gateway key at the prompt. The input stays hidden, so the key is not written to the terminal or to the shell history. Live requests may cost money at the provider.

## Send the request

```bash
curl -sS http://localhost/v1/chat/completions \
  -H "Authorization: Bearer $CROSSLINK_API_KEY" \
  -H 'Content-Type: application/json' \
  --data-binary @- <<JSON
{
  "model": "$CROSSLINK_MODEL",
  "messages": [{"role": "user", "content": "Hello!"}]
}
JSON
```

The reply is in `choices[0].message.content`. The demo returns:

```text
[Mock] Model: mock-gpt4. Received 1 messages. This is a simulated response.
```

## The same model, Anthropic format

`/v1/messages` takes an Anthropic Messages request. CrossLink translates it and sends it to the same provider.

```bash
curl -sS http://localhost/v1/messages \
  -H "Authorization: Bearer $CROSSLINK_API_KEY" \
  -H 'Content-Type: application/json' \
  --data-binary @- <<JSON
{
  "model": "$CROSSLINK_MODEL",
  "max_tokens": 256,
  "messages": [{"role": "user", "content": "Hello!"}]
}
JSON
```

The reply is in `content[0].text`. The key must be allowed to use the Anthropic protocol. See [Gateway keys](API-Keys-and-Permissions).

## List the models your key can call

```bash
curl -sS http://localhost/v1/models \
  -H "Authorization: Bearer $CROSSLINK_API_KEY"
```

The list contains the public model names, restricted to what this key may use. Send one of these names in the `model` field.

## What to look at next

- **Headers.** Add `-i` to the `curl` command to print the response headers. `x-crosslink-fallback-model` shows the model that served the request. `x-crosslink-fallback-count` appears when CrossLink had to try more than one provider. See [Routing and failover](Routing-and-Failover).
- **Dashboard.** Open **Operations** and then **Request Logs** to see the request, its tokens, cost and latency.
- **SDKs and tools.** See [Point your app at CrossLink](Client-Setup).

## If the request fails

| Symptom | Likely cause | Fix |
|---|---|---|
| `Connection failed` | The stack is not up, or port 80 is taken. | Run `curl -fsS http://localhost/health`. Then check the containers and logs in [Troubleshooting](Troubleshooting). |
| `401` | The key is missing, mistyped or disabled. | Use the gateway key, which starts with `cl-`. Check for missing characters when you paste it. |
| `403` | The key is not allowed to use this model or protocol. | Allow the model and the protocol for the key. |
| Model not found or unavailable | The model name is not mapped and enabled, or the key cannot use it. | Send a name from `GET /v1/models`. Check the mapping in the dashboard. |
| Upstream error, `502` | The provider rejected the request. | Check the provider key, the upstream model ID and the account quota. See [Connect a provider](Connect-a-Provider). |
| `429` | A limit on the key was reached. | Check the limits set on the key. |

More cases are in [Troubleshooting](Troubleshooting).

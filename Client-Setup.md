**English** · [中文](Client-Setup_zh)

# Point your app at CrossLink

Any client that lets you set a base URL and an API key can use CrossLink. This page gives the addresses and the settings for common clients.

You need a gateway key. See [Gateway keys and permissions](API-Keys-and-Permissions).

## Addresses

| Protocol your client speaks | Base URL | Endpoint |
|---|---|---|
| OpenAI | `http://localhost/v1` | `POST /v1/chat/completions` |
| Anthropic | `http://localhost` | `POST /v1/messages` |

Send one of the public Model Names from CrossLink in the `model` field. Use the gateway key, which starts with `cl-`, as the API key.

If CrossLink runs on another server, replace `localhost` with its address. Use HTTPS before you send keys over a network you do not control.

## OpenAI SDK

The base URL ends with `/v1`. The model name is the **Model Name** you configured, not the provider's own model ID.

**Python**

```bash
python -m pip install openai
```

```python
import os
from openai import OpenAI

client = OpenAI(base_url="http://localhost/v1", api_key=os.environ["CROSSLINK_API_KEY"])
response = client.chat.completions.create(
    model=os.environ["CROSSLINK_MODEL"],
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.choices[0].message.content)
```

`CROSSLINK_API_KEY` and `CROSSLINK_MODEL` are set in [First request](First-Request).

## Anthropic SDK

The base URL has no `/v1`. The Anthropic SDK adds the path itself.

**Python**

```bash
python -m pip install anthropic
```

```python
import os
from anthropic import Anthropic

client = Anthropic(base_url="http://localhost", api_key=os.environ["CROSSLINK_API_KEY"])
response = client.messages.create(
    model=os.environ["CROSSLINK_MODEL"],
    max_tokens=256,
    messages=[{"role": "user", "content": "Hello!"}],
)
print(response.content[0].text)
```

The key must be allowed to use the Anthropic protocol.

Both SDK examples reach the same provider. This is protocol translation at work: an OpenAI-format request and an Anthropic-format request end up as the same call to the upstream.

## Claude Code

Claude Code reads its endpoint and credential from environment variables.

```bash
export ANTHROPIC_BASE_URL=http://localhost
export ANTHROPIC_AUTH_TOKEN=cl-<your gateway key>
claude
```

To make the setting permanent, put it in the `env` block of `~/.claude/settings.json`:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost",
    "ANTHROPIC_AUTH_TOKEN": "cl-<your gateway key>"
  }
}
```

- **Base URL.** Set it to the scheme and host only. Do not add `/v1`. Claude Code calls `/v1/messages` itself.
- **Credential.** `ANTHROPIC_AUTH_TOKEN` sends the key as a bearer token. CrossLink also accepts `ANTHROPIC_API_KEY`, which sends the key in the `x-api-key` header.
- **Model.** `ANTHROPIC_MODEL` must be a Model Name that exists in CrossLink. Set `ANTHROPIC_DEFAULT_HAIKU_MODEL` to a model CrossLink knows as well, so that background requests do not fail on a model name CrossLink cannot map.
- **Secrets.** Do not put the key in a project's `.claude/settings.json`. That file is shared and committed. Use your user settings or `settings.local.json`.

Test the setting before you open Claude Code:

```bash
curl -sS -X POST "$ANTHROPIC_BASE_URL/v1/messages" \
  -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model": "<model name>", "max_tokens": 64, "messages": [{"role": "user", "content": "Hello!"}]}'
```

Then run `/status` inside Claude Code. It shows the base URL and the credential type in use.

### Limits to know about

Claude Code is built for Claude models. It sends request fields that other models may not accept.

- Anthropic states that it does not support running Claude Code on non-Claude models through a gateway. Whether it works well depends on the model you route it to.
- A model that does not recognize a newer request field can answer `400`. Setting `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` reduces the extra fields Claude Code sends.
- Claude Code assumes that a model name it does not recognize has a 1M context window. If your model's context is smaller, set `CLAUDE_CODE_MAX_CONTEXT_TOKENS`.

The current details are in the Claude Code documentation: [Connect to an LLM gateway](https://code.claude.com/docs/en/llm-gateway-connect) and [Environment variables](https://code.claude.com/docs/en/env-vars).

## Other tools

Tools differ in where the settings are, but they need the same three values:

| What to look for | Value |
|---|---|
| OpenAI base URL, or API endpoint | `http://localhost/v1` |
| Anthropic base URL, if the tool supports the Anthropic protocol | `http://localhost` |
| API key | A CrossLink gateway key |
| Model | A Model Name from CrossLink, entered by hand if the tool does not list it |

Some tools fetch a model list from `/v1/models` and show the Model Names. Others ask you to type the model ID.

## If the tool does not connect

1. Send the same request with `curl`. See [First request](First-Request).
2. If `curl` works, the problem is in the tool's settings. Check the base URL for a missing or extra `/v1`.
3. If `curl` fails, see [Troubleshooting](Troubleshooting).

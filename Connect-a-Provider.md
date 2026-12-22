**English** · [中文](Connect-a-Provider_zh)

# Connect a provider

This page adds one upstream provider and makes one of its models available under a name of your choice.

Two settings work together:

- **Provider.** Where CrossLink sends requests: the type of API, its base URL and the key for that service.
- **Model mapping.** One model on that provider, published under a name that your applications use.

## The quick way: the setup wizard

A new install opens a setup wizard in the dashboard. It creates the provider, the model mappings and a first gateway key in one go. You need the provider's API URL and key.

1. Sign in. The wizard starts with **Welcome to CrossLink**. If it does not start, open **Providers** and click **Run setup wizard**.
2. Choose **Quick Setup**. It detects the models behind your key.
3. Under **Where do your models come from?**, pick the service or the kind of API.
4. Enter the API URL and the API key, then click **Test connection**. You should see **Connected** and how many models are available.
5. Under **Select models to enable**, tick the models you want. The first chat model is selected for you.
6. Give the first gateway key a name. The limits on this step are optional.
7. Click **Submit & finish**.

The last step, **Setup complete**, shows the gateway key once and a sample request in cURL, Python or Node.js. Copy the key now. Then see [First request](First-Request).

**Custom Setup** in the first step does the same, but you choose the adapter type and the model IDs by hand.

The wizard names each mapping after the upstream model ID. To use a name of your own, edit the mapping afterwards.

## Add a provider and a model by hand

The steps use DeepSeek as an example.

1. In the [dashboard](http://localhost), open **Providers**.
2. Click **Add Provider**. Fill in:
   - **Identifier** and **Display Name**: a name for the provider, such as `deepseek`.
   - **Adapter Type**: `OpenAI Compatible` for DeepSeek.
   - **Base URL**: `https://api.deepseek.com/v1`.
   - **API Key**: the key issued by DeepSeek.

   Save, then enable the provider.
3. On the provider, click **Add Model**. Fill in:
   - **Model Name**: `team-chat`. This is the name your applications send. Choose any name you like.
   - **Provider Model**: a model ID available to your account, such as `deepseek-chat`.

   Set **Status** to enabled and save.
4. Click **Test Connection** to check the provider. You can let CrossLink pick a model for the test.
5. Create a gateway key that may call the model. See [Gateway keys and permissions](API-Keys-and-Permissions).
6. Send a request. See [First request](First-Request).

To copy several models from the upstream at once, use **Import models from upstream** on the provider.

Keep the provider key in the dashboard. Applications never see it. They use a CrossLink gateway key.

## What each setting means

| Setting | Meaning | Example |
|---|---|---|
| **Identifier**, **Display Name** | A name for the provider, for you. | `deepseek` |
| **Adapter Type** | The kind of API the upstream speaks. | `OpenAI Compatible` |
| **Base URL** | The address of the upstream API. | `https://api.deepseek.com/v1` |
| **API Key** | Your key for that service. CrossLink stores it encrypted. | `sk-...` |
| **Model Name** | The name your applications send in the `model` field. | `team-chat` |
| **Provider Model** | The model ID at the upstream. | `deepseek-chat` |
| **Weight** | This provider's share of the traffic when several providers serve the same Model Name. The form starts at `1`. | `3` |
| **Priority** | The order in which providers with the same weight are tried when one fails. A lower number goes first. | `1` |
| **Routing Strategy** | How one provider is picked when several serve the same Model Name. Leave it at `weighted_random` unless you have a reason to change it. | `weighted_random` |
| **Status** | Whether the provider or the model takes part in routing. | enabled |

You can leave **Max Context**, **Modality**, **Input Price**, **Output Price** and the advanced sections at their defaults when you start. See [Routing and failover](Routing-and-Failover) for Weight and Priority.

To find valid values for **Provider Model**, use the model ID exactly as the provider names it in its own documentation.

### Addresses that CrossLink refuses

CrossLink refuses a base URL that points to an internal address, such as a host on a private network. This protects the server from being pointed at its own internal services. The error says that the address is not in the internal allowlist.

Cloud providers such as DeepSeek, OpenAI and Anthropic are never affected. For a model on your own network, see the next section.

## Adapter types

| Adapter type | Use it for | Notes |
|---|---|---|
| `OpenAI Compatible` | Any service with an OpenAI-style chat API: OpenAI, DeepSeek, Qwen, Moonshot, SiliconFlow, vLLM and others. | The base URL usually ends with `/v1`. |
| `Ollama` | Models served by a local Ollama. | See [Ollama or another model server on your own network](#ollama-or-another-model-server-on-your-own-network). |
| `Anthropic` | Claude models from `https://api.anthropic.com`. | Has an API version setting. |
| `Azure OpenAI` | Models deployed in an Azure OpenAI resource. | Needs a **Deployment Name** and an API version. |
| `Mock` | Simulated responses. | Used by the [demo mode](First-Request). |

`OpenAI Compatible`, `Ollama` and `Anthropic` providers also have an optional HTTP timeout for non-streaming requests, from 5 to 600 seconds. The default is 300 seconds.

### Common base URLs

| Provider | Adapter type | Base URL |
|---|---|---|
| DeepSeek | `OpenAI Compatible` | `https://api.deepseek.com/v1` |
| OpenAI | `OpenAI Compatible` | `https://api.openai.com/v1` |
| Anthropic | `Anthropic` | `https://api.anthropic.com` |
| Azure OpenAI | `Azure OpenAI` | `https://<your-resource>.openai.azure.com` |
| Ollama | `Ollama` | `http://<host>:11434` |

Providers can change their addresses. Confirm the base URL in the provider's documentation if **Test Connection** fails.

### Ollama or another model server on your own network

Two things stop a private address from working out of the box.

1. **`localhost` does not reach your machine.** The gateway runs inside a container, so `localhost` and `127.0.0.1` are the container itself. Loopback addresses are always refused.
2. **Private addresses are refused by default.** You have to allow them.

To make it work:

1. Let the model server listen on your machine's private network address, not only on `localhost`. For Ollama, set `OLLAMA_HOST=0.0.0.0`.
2. Find that private address, for example `192.168.1.20`. Use it as the **Base URL**, with Ollama's port: `http://192.168.1.20:11434`.
3. Allow the address range. In the dashboard, open **Settings** and the **Egress Policy** tab. Click **Edit allowlist** and add one range per line, for example `192.168.1.0/24`. Saving asks you to confirm with your password.

These ranges can be allowed: `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`, `100.64.0.0/10` and `fc00::/7`, among others. The full list is in `configs/config.example.yaml`, next to `internal_allow_cidrs`.

## The provider that a fresh install already has

A new install comes with one provider, **DeepSeek**, and one model mapping. Do not be surprised by it. You have three options:

- **You use DeepSeek.** Open the provider and paste your DeepSeek key. The mapping's Model Name is `claude-sonnet-4-20250514` and its Provider Model is `deepseek-chat`. Rename the Model Name, or add a mapping of your own.
- **You want to set `DEEPSEEK_API_KEY` in `.env` before the first start.** CrossLink reads it when it creates the provider.
- **You do not use DeepSeek.** Edit the provider's base URL, key and type for another service, or delete it.

If the provider still has the placeholder text as its key, requests fail with an authentication error from the upstream. Paste a real key to fix it.

## Test the connection

1. Click **Test Connection** on the provider. Pick a model for the test, or choose **Auto Select** and let CrossLink pick one. Behind the scenes, it calls `POST /admin/api/providers/:id/test`.
2. Send a request with `curl`. See [First request](First-Request).
3. For interactive tests, use the dashboard's **Playground**.

## Change the upstream without touching your applications

Applications send the Model Name. The upstream behind it can change.

1. Edit the model mapping.
2. Change the Provider Model, or move the mapping to another provider.
3. Save. Applications keep calling the same Model Name.

Treat a new Model Name as a change for every application. Renaming it breaks each application that still sends the old name.

## Serve one Model Name from several providers

Use this to switch providers automatically when one fails.

1. Add the second provider.
2. Add a model under it with the **same Model Name** and the second provider's model ID.
3. Set a **Weight** for each mapping. The weights decide how the traffic is split.

When one provider fails, CrossLink sends the request to the next one. Details are in [Routing and failover](Routing-and-Failover).

## Pause or remove a provider

Disable a provider or a mapping that you do not want to use. Requests then go to the remaining providers without a restart. Disabling keeps the usage history readable. Delete only when you are sure that nothing refers to it.

## If the provider does not work

| Symptom | Likely cause | Fix |
|---|---|---|
| **Test Connection** says the key is invalid or expired | The key is wrong, not set, or still the placeholder. | Paste the full key. Check that it belongs to this provider. |
| **Test Connection** fails: cannot connect, or timed out | The base URL is wrong, or the server cannot reach it. | Check the base URL, including `/v1`. Test it with `curl` from the server. |
| The base URL is refused as an internal address | The URL points to a private network address. | See [Addresses that CrossLink refuses](#addresses-that-crosslink-refuses). |
| Model not found at the upstream | The Provider Model ID is wrong, or the account cannot use it. | Copy the exact model ID from the provider. |
| Requests to a model server on your own network fail | `localhost` is used, or the private address is not allowed. | See [Ollama or another model server on your own network](#ollama-or-another-model-server-on-your-own-network). |
| **Runtime Circuits** lists a model with state `Open` | Its circuit breaker is open after repeated failures. | Fix the upstream problem. CrossLink tests the provider again when the cooldown ends. See [Routing and failover](Routing-and-Failover). |

More cases are in [Troubleshooting](Troubleshooting).

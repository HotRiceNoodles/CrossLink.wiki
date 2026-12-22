**English** · [中文](Migrate-to-CrossLink_zh)

# Migrate to CrossLink

This page is for two situations:

- **Your application calls a provider directly**, with the OpenAI or Anthropic SDK or a compatible client. You want it to call CrossLink instead.
- **You run another gateway.** You want to replace it with CrossLink.

In both cases the plan is the same. Set CrossLink up next to what runs today, check it, move one client over, then move the rest.

## Part 1: an application that calls a provider directly

The application sends a model name and a key to a base URL. CrossLink can accept all three unchanged, so the only edit on the client is the base URL.

### Step 1: recreate the models

For each model the application uses, add a model mapping in CrossLink:

- **Model Name**: the model ID the application sends today, such as `deepseek-chat`.
- **Provider Model**: the same model ID at the provider.

Using the current model ID as the Model Name means no change in the application's code or configuration. Later you can give the model a name of your own and change the application at a time that suits you.

See [Connect a provider](Connect-a-Provider).

### Step 2: decide which keys the application will send

You have two options.

| Option | Change on the client | Best when |
|---|---|---|
| Issue new gateway keys | Base URL **and** key | You can update the application's configuration. |
| Import the keys the application already has | Base URL only | You cannot touch the key, or you want the smallest possible change. |

Importing is described below. New gateway keys are the better end state: they can be restricted and replaced without involving the provider. See [Gateway keys and permissions](API-Keys-and-Permissions).

### Step 3: change the base URL

| The application uses today | Use with CrossLink |
|---|---|
| `https://api.openai.com/v1` | `http://localhost/v1` |
| `https://api.anthropic.com` | `http://localhost` |
| `https://api.deepseek.com` or `https://api.deepseek.com/v1` | `http://localhost/v1` |
| Any other OpenAI-compatible base URL that ends with `/v1` | `http://localhost/v1` |

CrossLink exposes `POST /v1/chat/completions` and `POST /v1/messages` at the same paths as the providers. Keep the path the application already uses and replace only the host. Replace `localhost` with your own address if CrossLink runs on another server.

SDK settings for more clients are in [Point your app at CrossLink](Client-Setup).

### Step 4: move one client, check it, then move the rest

1. Change the base URL on one client or one environment.
2. Send a request that the application depends on: a streaming request, a request with tool calls, and a long prompt.
3. Check the request under **Operations** and **Request Logs** in the dashboard.
4. Roll the change out to the remaining clients.

CrossLink translates streaming, tool calls and extended thinking between the two protocols. Still, test the requests your application relies on before you move production traffic. A provider-specific feature may behave differently after translation. Compare answers in the dashboard's **Playground** if something looks off.

## Import existing keys

Importing registers a key that a provider issued as a gateway key, with the same value. The client keeps the key and only changes the base URL.

### How to import

1. Create the model mappings first, as in step 1 above.
2. Open **API Keys** in the dashboard and click **Import Keys**. The dialog is called **Batch Import Vendor Keys**.
3. Paste the keys into the text box. Put one key on each line. To name a key, add a comma and the name after it:

   ```text
   sk-0123456789abcdef0123456789abcdef,mobile-app
   sk-abcdef0123456789abcdef0123456789,batch-job
   ```

4. Check **Vendor**. CrossLink detects it from the key's prefix when it can. Choose `openai`, `anthropic`, `gemini`, `azure` or `other`. The vendor is a note only. It has no effect on routing.
5. Choose the protocol. Leave **No restriction (both protocols)** to allow both, or pick one.
6. Optionally choose **Allowed Models**. The choice applies to every key in the batch.
7. Click **Import**.

A batch holds at most 100 keys. All keys in a batch share the vendor, the protocol and the allowed models. To give keys different settings, import them in separate batches.

### Read the results

The **Import Results** table lists each key with its status. Each key is handled on its own. One bad key does not block the others.

| Status | Meaning |
|---|---|
| `Created` | The key is now a gateway key. |
| `Duplicate` | The key was already imported. |
| `Invalid` | The key broke a rule below. |
| `Model Not Found` | A model in Allowed Models does not exist in CrossLink. |
| `Failed` | The key could not be saved. Try again or create a key by hand. |

Imported keys carry an **Imported** mark in the key list.

### Rules

- A key must be 16 to 200 printable ASCII characters, with no spaces.
- Create the model mappings **before** you import.

### What to know about imported keys

- **They are still provider keys.** Anyone who holds one can call the provider directly and skip CrossLink. CrossLink's restrictions apply only to requests that go through CrossLink.
- **Revoking one breaks the client.** If you revoke the key at the provider, the client's key stops working, because it is the same key.
- **A provider can change its keys.** Keys a provider rotates on its own schedule stop matching the imported value.

For these reasons, treat imported keys as a transition. Issue a CrossLink key for each application when you can.

## Part 2: replace another gateway

CrossLink has no import tool for another gateway's configuration. Recreate the settings by hand in the dashboard or through the admin API.

### Step 1: list what the current gateway does

Go through its settings and note:

- Each upstream: its type, base URL, key and the models it serves.
- The model names clients send, and any rewriting the gateway does between that name and the upstream model.
- The keys clients use. Check whether the gateway issued its own keys or passes provider keys through.
- Limits on each key: quotas, rate limits, expiry, allowed models.
- Anything else the gateway does for clients: request rewriting, special headers, proxies.

CrossLink needs to cover each item, or you need a plan for it.

### Step 2: install CrossLink next to the current gateway

Install on the same host or a new one. See [Installation](Installation). Leave the current gateway running.

### Step 3: recreate upstreams and models

Add each upstream as a provider. Add a model mapping for each model clients call. Use **the model names clients already send** as the Model Names.

### Step 4: recreate the keys

- **Clients send provider keys.** Import them. Clients then only need a new base URL.
- **The gateway issued its own keys.** Create a gateway key for each client and update the clients' key and base URL.

Apply the limits the old gateway had. See [Gateway keys and permissions](API-Keys-and-Permissions).

### Step 5: check before the switch

For each model, send the same request to both gateways and compare:

- a plain request;
- a streaming request;
- a request with tool calls;
- a request at the size your clients really use.

Then open **Operations** and **Usage Statistics** in the dashboard. Check that each request shows up with the expected tokens and cost.

### Step 6: switch over in stages

1. Move one client to CrossLink by changing its base URL and, if needed, its key.
2. Watch the error rate under **Operations** and **Usage Statistics** for a while.
3. Move the remaining clients.
4. Keep the old gateway available until you trust the new one.

### Step 7: retire the old gateway

Stop the old gateway. Revoke the keys that nothing uses any more. If you imported provider keys, plan their move to CrossLink keys.

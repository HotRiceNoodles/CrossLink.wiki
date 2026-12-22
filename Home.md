**English** · [中文](Home_zh)

# CrossLink Wiki

CrossLink is a self-hosted AI gateway. Keep the OpenAI or Anthropic SDK in your application. CrossLink sits between your application and the model providers: it translates between the two protocols, sends each request to a provider you chose, and switches to another one when the first fails.

**This wiki covers the Community edition**, the open-source version in the [CrossLink repository](https://github.com/HotRiceNoodles/CrossLink). Features that exist only in the Pro and Enterprise editions are not documented here.

## Where to start

| Your situation | Go to |
|---|---|
| New machine, nothing installed yet | [Installation](Installation) |
| Installed, no provider key yet | [First request](First-Request), section *Try it without a provider key* |
| You have a provider key | [Connect a provider](Connect-a-Provider) |
| You want to connect your own code or a tool | [Point your app at CrossLink](Client-Setup) |
| Your application already calls OpenAI or Anthropic directly, or through another gateway | [Migrate to CrossLink](Migrate-to-CrossLink) |
| Something does not work | [Troubleshooting](Troubleshooting) |

## The path to a first request

1. **Install.** One script pulls the images, asks for passwords and starts CrossLink. See [Installation](Installation).
2. **Sign in.** Open `http://localhost` as `admin` with `ADMIN_PASSWORD` from the `.env` file.
3. **Connect a provider.** The setup wizard asks for the provider's URL and key, and creates a model mapping and a gateway key for you. See [Connect a provider](Connect-a-Provider).
4. **Create a gateway key.** This is the key your application sends to CrossLink. See [Gateway keys and permissions](API-Keys-and-Permissions).
5. **Point your application at CrossLink.** Change the base URL and the key. See [Point your app at CrossLink](Client-Setup).

## What the Community edition does

- **Protocol translation.** Call the same model from the OpenAI SDK or the Anthropic SDK. Streaming, tool calls and extended thinking are translated in both directions.
- **Model mapping.** Your application uses one model name. Change the provider or the upstream model behind that name without touching your code.
- **Failover.** Map several providers to one model name. When one is rate-limited or its quota runs out, CrossLink sends the request to the next one.
- **Gateway keys.** Issue `cl-` keys and restrict each one to chosen models and protocols. Keys are stored hashed.
- **MCP gateway.** Register MCP servers, discover their tools, allow or deny individual tools for a key, and review tool calls.
- **Usage dashboard.** See request volume, token usage, cost, time to first token and error rate.
- **Playground.** Send test requests to a model from the dashboard, without writing code.

## Pages in this wiki

**Getting started**

- [Installation](Installation): install with the script, sign in, back up `.env`, what runs on the host, restricted networks.
- [Connect a provider](Connect-a-Provider): add a provider, map a model, change the upstream later.
- [First request](First-Request): run the built-in demo or send a real request with `curl`.
- [Gateway keys and permissions](API-Keys-and-Permissions): create keys, restrict them, read the errors clients get.
- [Point your app at CrossLink](Client-Setup): base URLs and settings for SDKs and tools.
- [Migrate to CrossLink](Migrate-to-CrossLink): move an existing application or replace another gateway.

**How it works**

- [Routing and failover](Routing-and-Failover): how a request picks a provider and what happens when a provider fails.

**Operating**

- [Upgrade and rollback](Upgrade-and-Rollback): update an install, undo a failed update.
- [Troubleshooting](Troubleshooting): symptoms, causes and fixes, ordered by where you are in the setup.

## Outside the wiki

- [README](https://github.com/HotRiceNoodles/CrossLink) with the quick start, also in [中文](https://github.com/HotRiceNoodles/CrossLink/blob/main/README_zh.md), [한국어](https://github.com/HotRiceNoodles/CrossLink/blob/main/README_ko.md) and [العربية](https://github.com/HotRiceNoodles/CrossLink/blob/main/README_ar.md).
- [In-depth documentation](https://github.com/HotRiceNoodles/CrossLink/tree/main/docs): architecture, API reference, deployment, MCP gateway.
- [Changelog](https://github.com/HotRiceNoodles/CrossLink/blob/main/CHANGELOG.md).
- [Discussions](https://github.com/HotRiceNoodles/CrossLink/discussions) for questions and ideas.
- [Issues](https://github.com/HotRiceNoodles/CrossLink/issues/new/choose) for bug reports and feature requests.
- [Security policy](https://github.com/HotRiceNoodles/CrossLink/blob/main/SECURITY.md) for reporting a vulnerability.

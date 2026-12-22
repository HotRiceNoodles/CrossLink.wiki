**English** · [中文](Routing-and-Failover_zh)

# Routing and failover

This page explains how CrossLink chooses a provider for a request, and what happens when that provider fails. It covers what the Community edition does. The internals are described in [Routing & Failover](https://github.com/HotRiceNoodles/CrossLink/blob/main/docs/routing-and-failover.md) and [Architecture](https://github.com/HotRiceNoodles/CrossLink/blob/main/docs/architecture.md) in the repository.

## One Model Name, several providers

A model mapping connects a Model Name to one provider and one upstream model. Several mappings can share a Model Name:

| Model Name | Provider | Provider Model | Weight |
|---|---|---|---|
| `team-chat` | DeepSeek | `deepseek-chat` | 3 |
| `team-chat` | Ollama | `qwen3:8b` | 1 |
| `team-chat` | Backup service | `some-model` | 0 |

Together they are the candidates for `team-chat`. For each request, CrossLink picks one of them and tries the others in turn if it fails.

To set this up, see [Serve one Model Name from several providers](Connect-a-Provider#serve-one-model-name-from-several-providers).

## Weight

Weight decides each provider's share of the traffic. The model form starts at `1`.

- **Weight above zero.** The provider is in regular rotation. A provider with weight 3 gets three times the traffic of one with weight 1.
- **Weight 0.** The provider is a fallback only. It receives no regular traffic while another provider for the model has a weight above zero. CrossLink tries it when those fail. Use it for an expensive backup or a local model.

If every mapping of a model has weight 0, they all serve, in no particular order.

**Priority** breaks a tie. When two providers have the same weight and the first one fails, the one with the lower number is tried next.

A provider in poor health gets a smaller share, whatever its weight. CrossLink tracks the health of each provider and model and lowers the share of one that keeps failing.

## Routing strategy

The Community edition has two strategies. `weighted_random` is the default.

| Strategy | Behavior |
|---|---|
| `weighted_random` | Picks a provider at random, with the weights as chances. |
| `round_robin` | Takes the providers in turn. With several CrossLink instances, the turn is shared through Redis, so the load stays even. |

## What happens when a provider fails

1. CrossLink sends the request to the chosen provider.
2. If the provider fails with an error that can be retried, CrossLink tries the next candidate.
3. If the request still fails after every candidate, the client gets an error.

A failure that cannot be retried, such as a malformed request, is returned to the client at once. There is no point in trying it elsewhere.

### Circuit breaker

Each provider and model has a circuit breaker. It stops CrossLink from sending requests to a provider that is known to be failing.

| Kind of failure | Examples | What CrossLink does |
|---|---|---|
| Persistent | Quota exhausted, billing disabled, invalid key | Opens the circuit at once, for about 30 minutes. The provider will not recover without someone fixing it. |
| Transient | Rate limit, server error, timeout | Counts the failures. The circuit opens only after repeated failures, and for a shorter time. |

When the cooldown ends, CrossLink lets one request through as a test. If it succeeds, the provider is back in rotation. If it fails, the cooldown starts again.

So after a rate limit at the provider, expect that provider to receive no traffic for a while. This is intended. It gives the provider time to recover.

### Where to see open circuits

Open **Providers** in the dashboard. The **Runtime Circuits** table lists each circuit that is not closed:

| Column | Meaning |
|---|---|
| State | `Open` means the provider gets no traffic. `Half-open` means a test request is allowed through. |
| Kind | `Persistent` or `Transient`. |
| Auto recovery | When CrossLink tests the provider again. |
| Last error | The error that opened the circuit. |

The table is empty when every provider is in normal rotation.

## See what happened

### Response headers

Every gateway response can carry these headers. Add `-i` to a `curl` command to see them.

| Header | When it is set | Meaning |
|---|---|---|
| `x-crosslink-fallback-model` | When a model is determined | The model that served the request. It differs from the requested model after a switch to a fallback model. |
| `x-crosslink-fallback-count` | When at least one fallback happened | How many providers were tried before one succeeded. |

A fallback count above zero means the first provider failed. If it keeps appearing, find out why the first provider fails.

### Interrupted streams

If the provider's stream ends before it is complete, for example after a network problem, CrossLink sends an error event instead of ending quietly:

```
data: {"error":{"type":"stream_interrupted","message":"upstream stream ended unexpectedly"}}
```

Treat the output before it as incomplete and send the request again.

## Problems and causes

| Symptom | Likely cause | What to do |
|---|---|---|
| Traffic is not split as the weights suggest | Small sample, or a provider in poor health gets a smaller share. | Compare over a larger number of requests. Check the provider's error rate. |
| One provider gets no traffic | Its weight is 0, it is disabled, or its circuit breaker is open. | Check the weight and the status. If the circuit is open, fix the provider and wait for the cooldown. |
| `x-crosslink-fallback-count` keeps appearing | The first provider keeps failing. | Check the provider's key, quota and rate limits. |

More cases are in [Troubleshooting](Troubleshooting).

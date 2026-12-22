[English](First-Request) · **中文**

# 发出第一个请求

本页的目标是让 CrossLink 返回一次响应。有两种方式：

- **不使用供应商密钥先试用。** 内置演示会返回一段模拟的响应，不产生费用，也不调用任何上游。
- **使用真实的供应商。** 请先完成[接入供应商](Connect-a-Provider_zh)和[网关密钥与权限](API-Keys-and-Permissions_zh)。

所有命令都在仓库根目录的同一个 shell 会话中执行。

## 不使用供应商密钥先试用

演示模式会加入两个模拟模型 `mock-gpt4` 和 `mock-sonnet`，以及一个可以调用它们的演示密钥。在全新安装上执行一次即可，需要 OpenSSL。

```bash
export CROSSLINK_MODEL=mock-gpt4
demo_token=$(openssl rand -hex 24) &&
export CROSSLINK_API_KEY="cl-demo-$demo_token" &&
printf '\nDEMO_ENABLED=true\nDEMO_API_KEY=%s\n' "$CROSSLINK_API_KEY" >> .env &&
docker compose --env-file .env -f deployments/docker-compose.prod.yaml up -d --wait
```

最后一条命令会重启网关，让它读取新的设置。如果 `.env` 中已经有 `DEMO_ENABLED` 或 `DEMO_API_KEY`，请修改这几行，不要重复追加。

管理台里也有一个[演示页面](http://localhost/demo)。

## 使用真实的供应商

你需要一个密钥可用的供应商、一个已启用的模型，以及一个有权调用它的网关密钥。本页使用 `team-chat`，即[接入供应商](Connect-a-Provider_zh)中创建的模型名称。

```bash
export CROSSLINK_MODEL=team-chat
read -rs -p 'CrossLink API key: ' CROSSLINK_API_KEY && echo
export CROSSLINK_API_KEY
```

在提示符处粘贴网关密钥。输入不会显示在屏幕上，所以密钥不会出现在终端或 shell 历史里。真实请求可能会在供应商处产生费用。

## 发送请求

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

响应在 `choices[0].message.content` 中。演示模式返回：

```text
[Mock] Model: mock-gpt4. Received 1 messages. This is a simulated response.
```

## 同一个模型，Anthropic 格式

`/v1/messages` 接收 Anthropic Messages 格式的请求。CrossLink 会转换它，并发送给同一个供应商。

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

响应在 `content[0].text` 中。密钥必须被允许使用 Anthropic 协议。见[网关密钥与权限](API-Keys-and-Permissions_zh)。

## 列出密钥可以调用的模型

```bash
curl -sS http://localhost/v1/models \
  -H "Authorization: Bearer $CROSSLINK_API_KEY"
```

列表中是对外的模型名称，并且只包含这个密钥有权使用的部分。请把其中的一个名称填入 `model` 字段。

## 接下来看什么

- **响应头。** 给 `curl` 命令加上 `-i`，可以打印响应头。`x-crosslink-fallback-model` 表示实际响应请求的模型。当 CrossLink 不得不尝试多个供应商时，会出现 `x-crosslink-fallback-count`。见[路由与故障转移](Routing-and-Failover_zh)。
- **管理台。** 打开**运维**（Operations）下的**请求日志**（Request Logs），查看这个请求及其 Token、成本和延迟。
- **SDK 和工具。** 见[将应用接入 CrossLink](Client-Setup_zh)。

## 请求失败时

| 现象 | 可能的原因 | 解决方法 |
|---|---|---|
| `Connection failed` | 服务没有启动，或 80 端口被占用。 | 执行 `curl -fsS http://localhost/health`。然后按[故障排查](Troubleshooting_zh)检查容器和日志。 |
| `401` | 密钥缺失、输错或已被禁用。 | 使用 `cl-` 开头的网关密钥。粘贴时注意有没有漏掉字符。 |
| `403` | 密钥无权使用这个模型或协议。 | 为密钥允许该模型和协议。 |
| 找不到模型或模型不可用 | 该模型名称没有映射或没有启用，或者密钥无权使用。 | 使用 `GET /v1/models` 返回的名称。在管理台检查映射。 |
| 上游错误，`502` | 供应商拒绝了请求。 | 检查供应商密钥、上游模型 ID 和账户额度。见[接入供应商](Connect-a-Provider_zh)。 |
| `429` | 达到了密钥上的某个限制。 | 检查为密钥设置的限制。 |

更多情况见[故障排查](Troubleshooting_zh)。

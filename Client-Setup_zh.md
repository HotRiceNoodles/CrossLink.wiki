[English](Client-Setup) · **中文**

# 将应用接入 CrossLink

任何允许设置 Base URL 和 API 密钥的客户端都可以使用 CrossLink。本页给出常见客户端的地址和配置。

你需要一个网关密钥。见[网关密钥与权限](API-Keys-and-Permissions_zh)。

## 地址

| 客户端使用的协议 | Base URL | 端点 |
|---|---|---|
| OpenAI | `http://localhost/v1` | `POST /v1/chat/completions` |
| Anthropic | `http://localhost` | `POST /v1/messages` |

在 `model` 字段中填入 CrossLink 中的一个对外模型名称。API 密钥使用 `cl-` 开头的网关密钥。

如果 CrossLink 部署在另一台服务器上，把 `localhost` 换成它的地址。在你不控制的网络上传输密钥之前，请先启用 HTTPS。

## OpenAI SDK

Base URL 以 `/v1` 结尾。模型名称填你配置的**模型名称**，而不是供应商自己的模型 ID。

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

`CROSSLINK_API_KEY` 和 `CROSSLINK_MODEL` 在[发出第一个请求](First-Request_zh)中设置。

## Anthropic SDK

Base URL 不带 `/v1`。Anthropic SDK 会自己加上路径。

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

密钥必须被允许使用 Anthropic 协议。

两段 SDK 示例访问的是同一个供应商。这就是协议转换在起作用：一个 OpenAI 格式的请求和一个 Anthropic 格式的请求，最终是对上游的同一次调用。

## Claude Code

Claude Code 从环境变量读取端点和凭据。

```bash
export ANTHROPIC_BASE_URL=http://localhost
export ANTHROPIC_AUTH_TOKEN=cl-<你的网关密钥>
claude
```

要让配置长期生效，把它写进 `~/.claude/settings.json` 的 `env` 块：

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost",
    "ANTHROPIC_AUTH_TOKEN": "cl-<你的网关密钥>"
  }
}
```

- **Base URL。** 只填协议和主机，不要加 `/v1`。Claude Code 会自己请求 `/v1/messages`。
- **凭据。** `ANTHROPIC_AUTH_TOKEN` 把密钥作为 bearer token 发送。CrossLink 也接受 `ANTHROPIC_API_KEY`，它把密钥放在 `x-api-key` 请求头里。
- **模型。** `ANTHROPIC_MODEL` 必须是 CrossLink 中存在的模型名称。`ANTHROPIC_DEFAULT_HAIKU_MODEL` 也请设为 CrossLink 认识的模型，否则后台请求会因为无法映射的模型名称而失败。
- **密钥安全。** 不要把密钥放进项目的 `.claude/settings.json`。那个文件是共享并提交到仓库的。请使用用户级设置或 `settings.local.json`。

打开 Claude Code 之前，先测试配置：

```bash
curl -sS -X POST "$ANTHROPIC_BASE_URL/v1/messages" \
  -H "Authorization: Bearer $ANTHROPIC_AUTH_TOKEN" \
  -H "anthropic-version: 2023-06-01" \
  -H "content-type: application/json" \
  -d '{"model": "<模型名称>", "max_tokens": 64, "messages": [{"role": "user", "content": "Hello!"}]}'
```

然后在 Claude Code 中运行 `/status`，其中会显示 Base URL 和当前使用的凭据类型。

### 需要知道的限制

Claude Code 是为 Claude 模型设计的。它会发送一些其他模型可能不接受的请求字段。

- Anthropic 声明不支持通过网关在非 Claude 模型上运行 Claude Code。实际效果取决于你把请求路由到哪个模型。
- 不认识新请求字段的模型可能返回 `400`。设置 `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1` 可以减少 Claude Code 发送的额外字段。
- 对于不认识的模型名称，Claude Code 会假定它的上下文窗口是 100 万 Token。如果你的模型上下文更小，请设置 `CLAUDE_CODE_MAX_CONTEXT_TOKENS`。

最新细节见 Claude Code 的官方文档（英文）：[连接 LLM 网关](https://code.claude.com/docs/en/llm-gateway-connect)和[环境变量](https://code.claude.com/docs/en/env-vars)。

## 其他工具

各个工具的设置位置不同，但需要的都是这三项：

| 要找的设置项 | 填入的值 |
|---|---|
| OpenAI Base URL，或 API 端点 | `http://localhost/v1` |
| Anthropic Base URL（工具支持 Anthropic 协议时） | `http://localhost` |
| API 密钥 | CrossLink 的网关密钥 |
| 模型 | CrossLink 中的模型名称；工具不列出时手动输入 |

有些工具会从 `/v1/models` 获取模型列表，并显示这些模型名称。另一些则需要你手动输入模型 ID。

## 工具连不上时

1. 用 `curl` 发送同样的请求。见[发出第一个请求](First-Request_zh)。
2. `curl` 能成功，问题就在工具的设置上。检查 Base URL 是否漏了或多加了 `/v1`。
3. `curl` 失败，见[故障排查](Troubleshooting_zh)。

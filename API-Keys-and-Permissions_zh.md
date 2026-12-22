[English](API-Keys-and-Permissions) · **中文**

# 网关密钥与权限

CrossLink 涉及两种密钥，请注意区分：

- **供应商密钥。** 模型供应商签发给你的密钥，例如 DeepSeek 或 OpenAI 的密钥。它只需在**供应商管理**中填写一次。CrossLink 加密保存，并用它调用供应商。
- **网关密钥。** CrossLink 签发的密钥，以 `cl-` 开头，后跟 48 个十六进制字符。应用发送的是这一种，它可以被限制。

本页讲的是网关密钥。界面标签以中文界面为准，括号中是对应的英文界面文案。

## 创建密钥

1. 在[管理台](http://localhost)中打开 **API 密钥**（API Keys）。
2. 点击**创建密钥**（Create Key），起一个能说明用途的名称，例如应用名或环境名。
3. 立即复制密钥。CrossLink 以哈希形式保存密钥，之后无法再显示完整值。如果弄丢了，新建一个或者重新生成。
4. 把密钥交给应用。见[将应用接入 CrossLink](Client-Setup_zh)。

每个应用或环境使用一个密钥。这样一个密钥泄露或需要更换时，其它的不受影响。

## 密钥可以被限制什么

没有任何限制的新密钥可以通过两种协议调用所有已启用的模型。请把它收窄到应用实际需要的范围。

| 表单中的字段 | 限制的内容 |
|---|---|
| **允许模型**（Allowed Models） | 密钥可以调用的对外模型名称。输入模型名称后回车。对该密钥而言，`GET /v1/models` 只列出这些模型。 |
| **允许路由**（Allowed Routes） | `openai` 对应 `/v1/chat/completions`，`anthropic` 对应 `/v1/messages`，也可以两者都选。 |

密钥还可以带有额度限制：

| 表单中的字段 | 限制的内容 |
|---|---|
| **RPM 限制**、**TPM 限制** | 每分钟的请求数和 Token 数。 |
| **预算上限**、**预算周期** | 密钥在一个周期内的花费上限：每日、每周或每月。 |
| **最大调用次数**、**调用周期** | 密钥在一个周期内的调用次数上限。 |
| **过期时间**（Expiration） | 密钥何时失效。可以选天数、指定日期，或者永久有效。 |

限制字段填 `0` 表示不限制。

## 示例：只能调用一个模型的密钥

你的应用通过 OpenAI SDK 调用 `team-chat`。

1. 点击**创建密钥**，给密钥起名。
2. 在**允许模型**中输入 `team-chat`。
3. 在**允许路由**中选择 `openai`。
4. 在**密钥创建成功**对话框中点击**复制并关闭**。密钥只显示这一次。
5. Base URL 使用 `http://localhost/v1`。

如果还想用 Anthropic SDK 调用同一个模型，再允许 `anthropic` 协议，Base URL 使用 `http://localhost`。见[发出第一个请求](First-Request_zh)。

## 客户端会看到什么

错误以请求的格式返回：`/v1/chat/completions` 是 OpenAI 风格，`/v1/messages` 是 Anthropic 风格。`type` 字段说明原因。

| HTTP 状态码 | `type` | 含义 |
|---|---|---|
| `401` | `authentication_error` | 密钥缺失、不存在或已被禁用。 |
| `403` | `permission_error` | 密钥无权使用这个模型或协议。 |
| `429` | `rate_limit_error` | 达到了请求或 Token 限制。 |
| `429` | `token_quota_exceeded`、`call_limit_exceeded`、`budget_exceeded` | 密钥用完了为它设置的额度。 |
| `400` | `invalid_request_error` | 请求体格式有误。 |

## 查看密钥的用量

在管理台中打开**运维**（Operations）下的**请求日志**（Request Logs），查看每个请求及其 Token、成本和状态。**用量统计**（Usage Statistics）显示汇总数据。密钥的持有者也可以直接查询该密钥的用量：

```bash
curl -sS http://localhost/v1/usage \
  -H "Authorization: Bearer $CROSSLINK_API_KEY"
```

响应格式见 `http://localhost/openapi.json` 中的 OpenAPI 定义。

## 更换或停用密钥

- **重新生成**（Regenerate）密钥，得到一个新的值。密钥可能泄露时使用它。
- **禁用**密钥，让它暂时失效。
- **删除**不再使用的密钥。

重新生成或禁用之后，仍在发送旧密钥的应用会收到 `401`。

## 迁移时保留已有密钥

已经持有供应商密钥的应用可以继续使用它。CrossLink 可以导入这类密钥，客户端只需要修改 Base URL。见[迁移到 CrossLink](Migrate-to-CrossLink_zh)。

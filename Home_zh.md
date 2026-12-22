[English](Home) · **中文**

# CrossLink 中文 Wiki

CrossLink 是一个可自托管的 AI 网关。应用可以继续使用 OpenAI SDK 或 Anthropic SDK，CrossLink 位于应用和模型供应商之间：它在两种协议之间做转换，把每个请求发给你指定的供应商，并在该供应商失败时切换到另一个。

**本 Wiki 只覆盖社区版**，即 [CrossLink 仓库](https://github.com/HotRiceNoodles/CrossLink)中的开源版本。仅 Pro 版和 Enterprise 版才有的功能不在这里介绍。

## 从哪里开始

| 你的情况 | 前往 |
|---|---|
| 新机器，还没安装 | [安装](Installation_zh) |
| 已安装，还没有供应商密钥 | [发出第一个请求](First-Request_zh)中的“不使用供应商密钥先试用”一节 |
| 已有供应商密钥 | [接入供应商](Connect-a-Provider_zh) |
| 想接入自己的代码或某个工具 | [将应用接入 CrossLink](Client-Setup_zh) |
| 应用已经在直接调用 OpenAI 或 Anthropic，或经由其他网关 | [迁移到 CrossLink](Migrate-to-CrossLink_zh) |
| 某个环节不工作 | [故障排查](Troubleshooting_zh) |

## 发出第一个请求的步骤

1. **安装。** 一个脚本拉取镜像、询问密码并启动 CrossLink。见[安装](Installation_zh)。
2. **登录。** 打开 `http://localhost`，用户名 `admin`，密码是 `.env` 中的 `ADMIN_PASSWORD`。
3. **接入供应商。** 配置向导会要求填写供应商的地址和密钥，并自动创建一个模型映射和一个网关密钥。见[接入供应商](Connect-a-Provider_zh)。
4. **创建网关密钥。** 这是应用访问 CrossLink 时使用的密钥。见[网关密钥与权限](API-Keys-and-Permissions_zh)。
5. **将应用指向 CrossLink。** 修改 Base URL 和密钥。见[将应用接入 CrossLink](Client-Setup_zh)。

## 社区版能做什么

- **协议转换。** 用 OpenAI SDK 或 Anthropic SDK 调用同一个模型。流式输出、工具调用和扩展思考都会双向转换。
- **模型映射。** 应用只使用一个模型名称。更换这个名称背后的供应商或上游模型，不需要改动代码。
- **故障转移。** 把多个供应商映射到同一个模型名称。当其中一个被限流或额度用尽时，CrossLink 会把请求发给下一个。
- **网关密钥。** 签发 `cl-` 开头的密钥，并限制每个密钥可用的模型和协议。密钥以哈希形式存储。
- **MCP 网关。** 注册 MCP 服务器、发现其中的工具、按密钥允许或禁用单个工具，并查看工具调用记录。
- **用量看板。** 查看请求量、Token 用量、成本、首 Token 延迟和错误率。
- **试验场。** 在管理台里直接向模型发送测试请求，不用写代码。

## 本 Wiki 的页面

**快速上手**

- [安装](Installation_zh)：用脚本安装、登录、备份 `.env`、主机上运行了什么、受限网络。
- [接入供应商](Connect-a-Provider_zh)：添加供应商、映射模型、日后更换上游。
- [发出第一个请求](First-Request_zh)：运行内置演示，或用 `curl` 发送真实请求。
- [网关密钥与权限](API-Keys-and-Permissions_zh)：创建密钥、设置限制、读懂客户端收到的错误。
- [将应用接入 CrossLink](Client-Setup_zh)：各类 SDK 和工具的 Base URL 与配置。
- [迁移到 CrossLink](Migrate-to-CrossLink_zh)：迁移已有应用，或替换其他网关。

**工作原理**

- [路由与故障转移](Routing-and-Failover_zh)：一个请求如何选择供应商，以及供应商失败时会发生什么。

**运维**

- [升级与回滚](Upgrade-and-Rollback_zh)：更新已有安装，撤销失败的更新。
- [故障排查](Troubleshooting_zh)：按所处阶段排列的现象、原因和解决方法。

## Wiki 之外

- [README](https://github.com/HotRiceNoodles/CrossLink)，另有[中文](https://github.com/HotRiceNoodles/CrossLink/blob/main/README_zh.md)、[한국어](https://github.com/HotRiceNoodles/CrossLink/blob/main/README_ko.md)和[العربية](https://github.com/HotRiceNoodles/CrossLink/blob/main/README_ar.md)版本。
- [深入文档](https://github.com/HotRiceNoodles/CrossLink/tree/main/docs)（英文）：架构、API 参考、部署、MCP 网关。
- [更新日志](https://github.com/HotRiceNoodles/CrossLink/blob/main/CHANGELOG.md)（英文）。
- [Discussions](https://github.com/HotRiceNoodles/CrossLink/discussions)：提问和交流想法。
- [Issues](https://github.com/HotRiceNoodles/CrossLink/issues/new/choose)：报告缺陷和提出需求。
- [安全策略](https://github.com/HotRiceNoodles/CrossLink/blob/main/SECURITY.md)（英文）：报告漏洞。

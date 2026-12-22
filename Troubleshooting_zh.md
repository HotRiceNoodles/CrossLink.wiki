[English](Troubleshooting) · **中文**

# 故障排查

先找到你所处的阶段，再查找对应的现象。每个条目都给出原因和解决方法。找不到时，见[在哪里获得帮助](#在哪里获得帮助)。

所有命令都在仓库根目录执行。引用的界面标签以中文界面为准。

## 先收集信息

求助时，请附上前三条命令的输出。

```bash
docker compose --env-file .env -f deployments/docker-compose.prod.yaml ps
docker compose --env-file .env -f deployments/docker-compose.prod.yaml logs --tail=200 gateway
curl -sS http://localhost/health
```

| 需要的信息 | 命令 |
|---|---|
| 容器的状态 | `docker compose --env-file .env -f deployments/docker-compose.prod.yaml ps` |
| 网关日志 | `docker compose --env-file .env -f deployments/docker-compose.prod.yaml logs --tail=200 gateway` |
| 管理台日志 | `docker compose --env-file .env -f deployments/docker-compose.prod.yaml logs --tail=100 frontend` |
| 健康状态 | `curl -sS http://localhost/health`。结果应该是 `{"status":"ok"}`。 |
| `.env` 是否有效 | `docker compose --env-file .env -f deployments/docker-compose.prod.yaml run --rm --no-deps gateway -preflight` |
| 已安装的版本 | `bash scripts/upgrade.sh --status` |
| 单个请求的结果 | 见[发出第一个请求](First-Request_zh)。 |

不要公开 `.env`、API 密钥或供应商密钥。供应商返回的错误信息里可能带有密钥的一部分，请先删掉。

## 安装与启动

### `No permission for /var/run/docker.sock`

你的用户没有使用 Docker 的权限。把它加入 `docker` 组，然后退出登录并重新登录：

```bash
sudo usermod -aG docker $USER
```

用 root 运行脚本也可以。

### `port 80 is already in use by something else`

另一个程序占用了 80 端口。Compose 部署会把管理台发布在 80 端口。用 `ss -tlnp` 找到那个程序并停止它，或者把它改到别的端口。

### `less than 1.2GB RAM detected`

这是警告，不是错误，安装会继续。它的意思是本地构建镜像时内存可能不够。只有预构建镜像拉取不到时才会本地构建。构建失败的话，请添加交换空间。

### 脚本在本地构建，而不是拉取镜像

你看到 `skipping the pull (ghcr.io unreachable) — building locally`。镜像仓库无法访问。脚本回退到本地构建，需要几分钟。在无法访问 `ghcr.io` 的网络上这是正常现象。见[受限网络](Installation_zh#受限网络)。

### `gateway did not become healthy`

网关在三分钟内没有响应。查看它的日志：

```bash
docker compose --env-file .env -f deployments/docker-compose.prod.yaml logs --tail=200 gateway
```

| 日志中的内容 | 原因 | 解决方法 |
|---|---|---|
| `insecure default admin password detected` | `ADMIN_PASSWORD` 缺失，或者是默认值。 | 在 `.env` 中设置一个高强度的 `ADMIN_PASSWORD`，然后重新启动整套服务。 |
| `insecure default gateway auth key detected` | `GATEWAY_AUTH_KEY` 是默认值。 | 在 `.env` 中设置 `GATEWAY_AUTH_KEY`。 |
| `Set DB_PASSWORD`、`Set GATEWAY_AUTH_KEY`、`Set JWT_SECRET` 或 `Set ADMIN_PASSWORD` | `.env` 中缺少必需的值，或者没有把 `.env` 传给 Compose。 | 始终带上 `--env-file .env`。补上缺少的值。 |

### `the DB_PASSWORD in .env does not match the existing database volume`

PostgreSQL 保留**首次**启动时的密码。之后再修改 `.env` 中的 `DB_PASSWORD` 不起作用。网关连不上数据库，于是反复重启。

- **容器还在运行。** 它们保存着最初的值。执行 `bash scripts/upgrade.sh --recover-env`。
- **你知道原来的密码。** 把它写回 `.env`。
- **你想从头开始。** 这会抹掉所有数据。先用 `down` 停掉整套服务，再删除 PostgreSQL 卷。默认安装中它叫 `deployments_pgdata`。删除之前先执行 `docker volume ls` 确认名称。

删除容器和镜像并不会删除卷。

### 网关健康，但管理台打不开

前端容器发布 80 端口，并且只会在网关健康之后才启动。检查前端是否在运行：

```bash
docker compose --env-file .env -f deployments/docker-compose.prod.yaml ps
```

## 登录与管理台

### 用 `ADMIN_PASSWORD` 登录失败

`ADMIN_PASSWORD` 只决定首次登录的密码。在管理台修改密码之后，密码以数据库为准。修改 `.env` 不会重置它。

- 全新安装上，检查 `.env` 中的值。它就是初始密码。
- 已经用过的安装上，使用在管理台设置的密码。

### `too many login attempts, please try again later`

15 分钟内，你的地址有十次以上登录失败。等待 15 分钟，然后用正确的密码重试。

如果只有一个人输错了密码，多个人却被同时锁定，说明 CrossLink 把他们都当成了同一个地址。这发生在管理台前面还有另一层代理的时候。把那层代理的地址加入 `.env` 中的 `TRUSTED_PROXIES`。

### 首次登录时管理台要求设置新密码

这是有意设计的。设置一个新密码后继续。

## 发给网关的请求

先按[发出第一个请求](First-Request_zh)用 `curl` 测试。`curl` 能成功，问题就在客户端的设置上。

### `401`，`authentication_error`

密钥缺失、不存在或已被禁用。

- 在请求头 `Authorization: Bearer <密钥>` 中发送密钥。
- 使用 CrossLink 签发的、`cl-` 开头的**网关密钥**。供应商密钥只有在[导入](Migrate-to-CrossLink_zh)之后才可用。
- 重新复制一次密钥。复制时丢字符是最常见的原因。
- 在管理台中确认密钥已启用，并且没有过期。

### `429`，`too many failed authentication attempts`

15 分钟内，你的地址有 20 个以上携带错误密钥的请求。某个客户端一直在发送无效密钥时会出现这种情况。修好客户端，然后等待 15 分钟。

### `403`，`permission_error`

密钥无权使用这个模型或协议。在管理台中，为该密钥允许这个模型名称和协议。见[网关密钥与权限](API-Keys-and-Permissions_zh)。

### 找不到模型，或模型不可用

`model` 字段中的名称必须是 CrossLink 中的**模型名称**，而不是供应商的模型 ID。

1. 列出你的密钥可以调用的模型：

   ```bash
   curl -sS http://localhost/v1/models -H "Authorization: Bearer $CROSSLINK_API_KEY"
   ```

2. 模型不在列表里，请在**供应商管理**中确认它的映射已启用。
3. 模型在映射列表里，但不在该密钥的列表里，请为密钥允许它。

## 供应商与配置向导

### 向导提示 API Key 无效或已过期

供应商拒绝了该密钥。

- 从供应商的网站重新复制密钥。复制时丢字符是最常见的原因。
- 确认密钥属于 API 地址对应的服务。
- 确认账户处于有效状态，并且有可用额度。

### 向导提示无法连接，或连接超时

CrossLink 无法访问该 API 地址。

- 检查地址，供应商要求时包括 `/v1`。
- 确认服务器能访问供应商。在服务器上用 `curl` 测试。
- 如果地址在私有网络中，看下一个条目。

### API 地址因是内网地址被拒绝

提示信息会说该地址不在内网白名单中。对于指向私有网络地址的 Base URL，在你允许之前 CrossLink 一律拒绝。按[自己网络中的 Ollama 或其他模型服务](Connect-a-Provider_zh#自己网络中的-ollama-或其他模型服务)操作。

### 向导提示供应商名称已存在，并停止

给供应商换一个名称。名称不能重复。

### 上游返回认证错误

CrossLink 连上了供应商，但供应商拒绝了它的密钥。

- 打开该供应商，检查密钥。
- 在全新安装上，预置的 **DeepSeek** 供应商的密钥可能还是占位文本。粘贴你的真实密钥。见[全新安装里已有的供应商](Connect-a-Provider_zh#全新安装里已有的供应商)。
- 确认密钥属于 Base URL 对应的服务。

### `502`，或上游错误

该模型的所有供应商都失败了。逐个检查：

- 供应商密钥和账户额度；
- 供应商模型 ID；
- Base URL。

在该供应商上点击**探测连通性**。

### 某个供应商有一段时间收不到流量

它因限流、额度用尽等失败而熔断了。打开**供应商管理**，该模型会列在**运行时熔断**中，状态为**熔断**。具体取决于失败的类型：

- 限流或服务端错误只在连续失败后才熔断，持续时间较短。
- 额度用尽或密钥无效会立即熔断，持续约 30 分钟。

解决供应商那边的问题。冷却时间结束后，CrossLink 会再次测试它。见[路由与故障转移](Routing-and-Failover_zh)。

### `429`，`rate_limit_error`、`budget_exceeded` 或额度相关的提示

密钥达到了为它设置的某个限制：每分钟的请求数或 Token 数、花费上限，或调用次数。提高或去掉该密钥上的限制。

### `413 Request Entity Too Large`

CrossLink 对 `/v1/` 下的请求最多接受 10 MB，其他端点最多 50 MB。

如果被拒绝的请求没有出现在管理台里，说明 CrossLink 前面的反向代理在请求到达之前就拒绝了它。Nginx 默认只允许 1 MB。在你自己的代理中把 `client_max_body_size` 调成相同的值。

### 长时间的请求被切断

你自己部署的反向代理可能超时了。CrossLink 自带的 nginx 配置等待 900 秒。检查你代理中的 `proxy_read_timeout`。

### 流式输出很晚才到，或者完全没有

客户端与 CrossLink 之间的代理缓冲了响应。关闭响应缓冲。自带的配置使用 `proxy_buffering off`。

### `stream_interrupted`

供应商的流在结束之前就断了。错误之前的输出是不完整的。重新发送请求。如果反复出现，检查供应商。

### 所有用户共用同一个登录限制或限流

CrossLink 把每个客户端都看成它前面那层代理的地址。在 `.env` 中把 `TRUSTED_PROXIES` 设为你信任的代理的地址。默认值覆盖 Docker 自己的地址范围。

## 升级

### 升级以退出码 `3` 停止

本地代码有未提交的修改、有自己的提交，或者不在分支上。脚本不会覆盖它们。提交或暂存你的改动。没有 `.git` 的源码目录无法用这种方式升级。

### `.env` 不完整

脚本在做任何改动之前先检查 `.env`。容器还在运行时，执行 `bash scripts/upgrade.sh --recover-env`。

### 新版本启动不了

脚本会自动恢复到之前的镜像。原因记录在 `backups/failed-upgrade-*.log` 中。

### 脚本发现了第二套 CrossLink

一台主机只能运行一套安装。两套会互相覆盖镜像。移除其中一套。

这方面的更多内容见[升级与回滚](Upgrade-and-Rollback_zh)。

## 在哪里获得帮助

- **提问或交流想法。** 发起一个 [Discussion](https://github.com/HotRiceNoodles/CrossLink/discussions)。
- **报告缺陷。** [提交 Issue](https://github.com/HotRiceNoodles/CrossLink/issues/new/choose)，并使用缺陷报告模板。附上本页开头那几条命令的输出。
- **安全问题。** 不要公开提交 Issue。按 [SECURITY.md](https://github.com/HotRiceNoodles/CrossLink/blob/main/SECURITY.md)处理。

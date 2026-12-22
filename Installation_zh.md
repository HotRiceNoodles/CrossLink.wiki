[English](Installation) · **中文**

# 安装

本页介绍如何用安装脚本在一台全新的 Linux 机器上安装 CrossLink。手动使用 Docker Compose、从源码构建、systemd、nginx 和 Caddy 等方式，请看仓库中的[部署文档](https://github.com/HotRiceNoodles/CrossLink/blob/main/docs/deployment.md)（英文）。

## 准备

- 装有 Git、Bash 和 `curl` 的 Linux。
- Docker Engine 23 或更高版本，以及 Docker Compose v2。
- 运行 Docker 的权限。`docker info` 必须能正常执行。
- 主机的 **80 端口空闲**。Compose 部署会把管理台发布在 80 端口。
- 供应商密钥是可选的。内置演示不需要它。见[发出第一个请求](First-Request_zh)。

CrossLink 以四个容器运行：网关、前端（由 nginx 提供的管理台）、PostgreSQL 和 Redis。Compose 会替你启动 PostgreSQL 和 Redis。

## 安装

```bash
git clone https://github.com/HotRiceNoodles/CrossLink.git
cd CrossLink
bash scripts/install.sh
curl -fsS http://localhost/health
```

脚本会依次做这些事：

1. 检查 Docker、Docker 权限和 80 端口。
2. 获取镜像。它会从 `ghcr.io` 拉取预构建的镜像。如果镜像仓库无法访问，就改为在本地构建，耗时更长，占用的内存也更多。
3. 写入 `.env`。它会询问：
   - 部署形态。接受默认值 `docker` 即可；
   - 数据库密码和 Redis 密码；
   - 管理员密码。留空则自动生成；
   - 统计时区、网关 URL、计费货币和加密算法标准。
4. 启动整套服务，并最多等待三分钟，直到网关变得健康。
5. 写入 `.crosslink-state`，记录已安装的版本。`scripts/upgrade.sh` 会读取它。

健康检查应该输出 `{"status":"ok"}`。

本 Wiki 后续的所有命令都在仓库根目录的同一个 shell 会话中执行。

## 登录

打开 `http://localhost`，用 `admin` 和 `.env` 中的 `ADMIN_PASSWORD` 登录。管理台要求修改密码时，请照做。

`ADMIN_PASSWORD` 只决定首次登录的密码。在管理台修改之后，密码以数据库为准。之后再改 `.env` 不会重置它。

## 备份 `.env`

把 `.env` 的副本保存在安全的地方，并与服务器分开存放。供应商密钥用 `ENCRYPTION_KEY` 加密。这个密钥一旦丢失，已存储的供应商密钥就无法恢复。

## 在向他人开放之前

整套服务通过 80 端口提供 HTTP，没有 TLS。在前面加上支持 HTTPS 的反向代理之前，请只在可信网络中运行。见[反向代理](https://github.com/HotRiceNoodles/CrossLink/blob/main/docs/deployment.md#reverse-proxy)（英文）。

## 安装脚本的选项

在命令前设置变量，例如 `REF=<tag> bash scripts/install.sh`。

| 变量 | 作用 |
|---|---|
| `REF=<tag>` | 安装 `ghcr.io` 上的某个发行版本，而不是 `main`。 |
| `CROSSLINK_NO_PULL=1` | 不拉取镜像，始终在本地构建。 |
| `CROSSLINK_IMAGE_TAG=<tag>` | 使用本机上已加载的镜像。请先执行 `docker load`。这是离线安装的方式。 |
| `CROSSLINK_CN=0` | 使用标准的 Dockerfile 构建，而不是使用软件包镜像源的那一套。 |
| `CROSSLINK_SOURCE_COMMIT=<sha>` | 用于没有 `.git` 的源码目录，例如压缩包。记录它来自哪个提交。 |

## 再次运行安装脚本

- **`.env` 已存在。** 脚本会复用它，并检查 `DB_PASSWORD` 与现有数据库是否匹配。
- **`.env` 不存在，但数据库卷还在。** 脚本会询问是否清空该卷。除非你想抹掉全部数据，否则回答 `N`。没有终端时，脚本会直接停止，不做询问。
- **要更新已有安装，** 不要运行 `install.sh`，而要使用 `scripts/upgrade.sh`。见[升级与回滚](Upgrade-and-Rollback_zh)。

## 没有终端时安装

交互提示需要终端。在自动化管理的机器上，请自行生成 `.env`：

```bash
docker run --rm \
  -e INIT_DB_PASSWORD=<数据库密码> \
  -e INIT_REDIS_PASSWORD=<Redis 密码> \
  -e INIT_ADMIN_PASSWORD=<管理员密码> \
  crosslink:local init -out - --non-interactive --shape docker > .env

docker compose --env-file .env -f deployments/docker-compose.prod.yaml up -d
```

要先有 `crosslink:local` 这个镜像。安装脚本会创建它，你也可以自己拉取并打标签：

```bash
docker pull ghcr.io/hotricenoodles/crosslink:main
docker tag ghcr.io/hotricenoodles/crosslink:main crosslink:local
```

在 `.env` 定义 `DB_PASSWORD`、`GATEWAY_AUTH_KEY`、`JWT_SECRET` 和 `ADMIN_PASSWORD` 之前，Compose 拒绝启动。`INIT_BILLING_CURRENCY` 和 `INIT_CRYPTO_MODE` 是可选项。完整列表见 `scripts/install.sh` 的文件头和 `internal/install`。

## 单机部署

安装脚本把 CrossLink 部署在一台主机上。所有组件都通过 Docker Compose 运行在这台机器上，不需要另外准备数据库或缓存。

### 主机上运行了什么

| 容器 | 作用 | 说明 |
|---|---|---|
| `gateway` | CrossLink 网关及其管理 API。 | 不对外发布端口，只有前端能访问它。 |
| `frontend` | 管理台，由 nginx 提供。它把 API 请求转发给网关。 | 唯一发布的端口：80。 |
| `postgres` | PostgreSQL 16。保存用户、供应商、密钥和用量数据。 | |
| `redis` | Redis 7。保存响应缓存和路由状态。 | |

Compose 按顺序启动它们。PostgreSQL 和 Redis 先启动，两者健康后启动网关，网关健康后再启动前端。四个容器在崩溃或重启之后都会自动重新启动。

### 数据在哪里

| 数据 | 位置 |
|---|---|
| 用户、供应商、密钥、用量历史 | Docker 卷 `pgdata` |
| 网关的运行时状态 | Docker 卷 `gateway-data` |
| 密码和密钥，包括 `ENCRYPTION_KEY` | 仓库目录中的 `.env` |
| 已安装的版本 | 仓库目录中的 `.crosslink-state` |

删除容器后，这两个卷会保留下来。请把 `pgdata` 和 `.env` 一起备份。见[自行安排的备份](Upgrade-and-Rollback_zh#自行安排的备份)。

### 资源

每个服务都有内存上限，可以在 `.env` 中修改：

| `.env` 中的变量 | 服务 | 默认值 |
|---|---|---|
| `GATEWAY_MEM_LIMIT` | gateway | `1g` |
| `POSTGRES_MEM_LIMIT` | postgres | `1g` |
| `REDIS_MEM_LIMIT` | redis | `384m` |
| `FRONTEND_MEM_LIMIT` | frontend | `256m` |

默认值合计约 2.6 GB，此外还要给操作系统留出内存。容器日志会自动轮转，不会占满磁盘。

修改 `.env` 后，重新启动整套服务使其生效：

```bash
docker compose --env-file .env -f deployments/docker-compose.prod.yaml up -d
```

### 启动、停止和查看

所有命令使用相同的前缀：

```bash
docker compose --env-file .env -f deployments/docker-compose.prod.yaml
```

| 后接 | 作用 |
|---|---|
| `ps` | 查看容器及其状态。 |
| `logs --tail=200 gateway` | 查看网关日志。 |
| `up -d` | 启动整套服务，或应用 `.env` 中的修改。 |
| `down` | 停止整套服务。容器会被删除，卷和所有数据都会保留。 |

不要给 `down` 加 `-v`。那样会删除卷，包括数据库。

### 一台主机只能安装一套

一台主机运行一套 CrossLink。两套安装会共用镜像标签，互相覆盖对方的镜像。需要第二套安装时，请使用另一台主机。

## 受限网络

CrossLink 需要访问 `github.com` 来克隆代码，访问 `ghcr.io` 来拉取镜像。本地构建时还需要访问 Go 和 npm 的软件包源。

- **克隆失败。** 通过你信任的加速地址克隆，例如 `git clone https://gh-proxy.com/https://github.com/HotRiceNoodles/CrossLink.git`。
- **镜像拉取不到。** 脚本会自动回退到本地构建。本地构建默认使用带软件包镜像源的 Dockerfile，不需要额外配置。
- **构建时基础镜像拉取超时。** 在 `/etc/docker/daemon.json` 中配置镜像仓库加速地址。

## 下一步

- [接入供应商](Connect-a-Provider_zh)
- [发出第一个请求](First-Request_zh)
- 安装没有完成时，见[故障排查](Troubleshooting_zh)

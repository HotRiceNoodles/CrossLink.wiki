[English](Upgrade-and-Rollback) · **中文**

# 升级与回滚

更新已有安装请使用 `scripts/upgrade.sh`。不要直接执行 `docker compose up --build`：它不备份数据库，不等网关变得健康，也无法撤销一次失败的更新。

所有命令都在仓库根目录执行。

## 命令

| 命令 | 作用 |
|---|---|
| `bash scripts/upgrade.sh --check` | 有没有新版本？不做任何改动。 |
| `bash scripts/upgrade.sh --status` | 当前安装的是什么版本，记录的是什么版本。 |
| `bash scripts/upgrade.sh` | 升级前端和网关。 |
| `bash scripts/upgrade.sh --frontend` | 只升级管理台。不做数据库备份。 |
| `bash scripts/upgrade.sh --backend` | 只升级网关。 |
| `bash scripts/upgrade.sh --rollback` | 回到上次升级之前的版本。 |
| `bash scripts/upgrade.sh --recover-env` | 用正在运行的容器重建损坏的 `.env`。 |

## 升级

1. 检查是否有更新。`--check` 把已安装的提交与上游分支的最新提交比较，不构建任何东西。

   ```bash
   bash scripts/upgrade.sh --check
   ```

   | 退出码 | 含义 |
   |---|---|
   | `0` | 已是最新。 |
   | `10` | 有可用更新。 |
   | `2` | 无法判断。上游不可达，或者没有记录已安装的版本。 |

2. 执行升级。

   ```bash
   bash scripts/upgrade.sh
   ```

3. 确认整套服务健康。

   ```bash
   curl -fsS http://localhost/health
   ```

## 升级做了什么

- **更新代码。** 本地构建编译的是磁盘上的代码。如果本地代码落后于上游，脚本会先把它快进到最新。
- **构建或拉取新镜像**，先放在暂存标签下。运行中的容器此时不受影响。
- **备份配置**到 `backups/`，在切换网关之前进行。保留最近五份备份。
- **切换镜像**并重建容器。
- **等待网关变得健康。** 如果没有成功，会恢复到之前的镜像。失败容器的状态和最后 80 行日志保存到 `backups/failed-upgrade-*.log`。

升级从不修改密码、API 密钥、`.env` 和数据卷。

### 停机时间

- **管理台。** 一次短暂的连接中断。
- **网关。** 一次短暂停机，因为它是单实例运行。进行中的请求会先获得最多 60 秒时间来完成。新版本还可能在启动时执行数据库迁移。

请选一个业务空闲的时间升级。

### 备份里有什么

新版本可能修改数据库结构，而一次有问题的修改会损坏配置：用户、供应商、密钥和规则。升级前的备份保存所有表的结构，以及所有配置表的数据。它不包含大表的数据，例如用量日志。

所以无论网关处理过多少流量，这份备份都又快又小。恢复它之后，用量和指标表是空的。它用于从一次糟糕的迁移中恢复，不能代替定期备份。

| 变量 | 作用 |
|---|---|
| `CROSSLINK_BACKUP_MODE=full` | 改为完整导出。更慢，也更大。 |
| `CROSSLINK_NO_BACKUP=1` | 跳过备份。不推荐。 |
| `CROSSLINK_KEEP_BACKUPS=<n>` | 保留多少份备份。默认是 5。 |

## 回滚

升级成功，但新版本不符合你的需要时，执行：

```bash
bash scripts/upgrade.sh --rollback
```

它会把镜像换回上次升级之前的版本。数据库迁移在编写时就兼容上一个版本，所以不需要回滚数据库结构。极少情况下确实需要时，见[回滚指南](https://github.com/HotRiceNoodles/CrossLink/blob/main/docs/rollback.md)（英文）。

## 脚本停止时

| 信息或退出码 | 原因 | 处理方法 |
|---|---|---|
| 退出码 `3` | 本地代码有未提交的修改、有自己的提交，或者不在分支上。脚本不会覆盖进行中的工作。 | 提交或暂存你的改动，然后重新运行。`CROSSLINK_NO_FETCH=1` 可以不改动本地代码。 |
| `.env` 不完整 | 脚本会先检查 `.env`，然后拒绝做任何改动。 | 如果容器还在运行，执行 `bash scripts/upgrade.sh --recover-env` 重建它。 |
| 发现了第二套 CrossLink | 一套安装占用一整台主机。两套会互相覆盖镜像。 | 移除另一套，或者换一台主机。 |
| 脚本立即返回 | 当前已是最新版本。没有构建，也没有重启。 | 执行 `bash scripts/upgrade.sh --check` 确认。 |

## 修复 `.env`

`.env` 是唯一无法重新生成的文件。丢失 `ENCRYPTION_KEY` 后，已存储的供应商密钥就无法读取。

如果一次错误的编辑或中断的写入损坏了 `.env`，而容器还在运行，它们保存着最后一份正确的值：

```bash
bash scripts/upgrade.sh --recover-env
```

这条命令重写 `.env`，把损坏的文件保留为 `.env.damaged-<时间戳>`，并且不会打印任何值。

## 其他设置

| 变量 | 作用 |
|---|---|
| `REF=<标签或分支>` | 要安装的版本。默认是 `main`。 |
| `CROSSLINK_NO_PULL=1` | 始终在本地构建。 |
| `CROSSLINK_CN=0` | 使用标准的 Dockerfile 构建，而不是使用软件包镜像源的那一套。 |
| `CROSSLINK_FORCE=1` | 即使本地代码落后于上游也构建。这会安装磁盘上的代码。 |

## 自行安排的备份

升级前的备份不能代替定期备份。所有状态都在 PostgreSQL 卷和 `.env` 中。每日导出的做法见仓库文档中的[备份](https://github.com/HotRiceNoodles/CrossLink/blob/main/docs/deployment.md#backups)（英文）。请按同样的周期备份 `.env`，并与导出文件分开存放。

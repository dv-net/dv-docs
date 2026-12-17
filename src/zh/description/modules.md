# 应用模块

## 主要模块

应用程序由四个模块组成：

- `dv-merchant` — Web 服务器、支付表单和控制面板、与交易所的集成以及全部业务逻辑：项目、客户钱包、向商店发送 Webhook、收到的加密货币的转发规则。
- `dv-processing` — 与区块链交互：创建钱包地址、跟踪入账付款、按照 `dv-merchant` 的指令构建并发送交易。从 0.10 版本起不再保存密钥：每笔交易都通过 `dv-signer` 签名。
- `dv-signer` — 密钥保管库。以加密形式保存所有者的助记词，并根据 `dv-processing` 的请求签署交易。密钥由主密码加密，主密码不保存在任何地方：每次重启后都需要解锁保管库（`sudo dv-signer admin unlock`）。向任意地址提现以及更改冷钱包列表需要用 2FA 验证码确认，验证码由 `dv-signer` 自己校验。
- `dv-updater` — 自动更新 `dv-merchant` 和 `dv-processing`。由 `dv-merchant` 管理。

`dv-signer` 可以与其他模块安装在同一台服务器上，也可以安装在单独的服务器上。在同一台服务器上时，它只监听 `127.0.0.1`。在单独的服务器上时，只有 `dv-processing` 通过双向验证的证书连接到它（参见[安装](../installation/installation.md)）。

## 其他软件包

生态系统中提供了可用于安装和配置辅助服务（如 PostgreSQL、Redis 等）的额外软件包和工具。其组成和安装方式可能因操作系统和应用程序的具体构建而有所不同。

## 应用位置和用户权限

`dv-merchant`、`dv-processing` 和 `dv-updater` 安装在 `/home/dv` 目录中。系统会为它们自动创建系统用户 `dv:dv`，用于运行服务并拥有配置文件。

`dv-signer` 以单独的系统用户 `dv-signer` 运行，位于系统目录中：

| 路径 | 用途 |
|---|---|
| `/usr/bin/dv-signer` | 可执行文件 |
| `/etc/dv-signer/config.yaml` | 配置 |
| `/etc/dv-signer/tls/` | 服务器证书和密钥 |
| `/var/lib/dv-signer/db` | 加密的密钥保管库 |
| `/var/lib/dv-signer/backup` | 加密的备份 |
| `/run/dv-signer/admin.sock` | `dv-signer admin` 命令使用的套接字；root 和 `dv-signer-admin` 组有访问权限 |

PostgreSQL 和 Redis 等服务使用操作系统的标准工具或随应用提供的自动化工具安装。它们使用普通的系统账户和标准端口（除非配置中指定了其他端口）。
服务的自动启动由 `systemd` 负责。

# 安装

脚本会安装 PostgreSQL、Redis、`dv-signer`、`dv-processing`、`dv-merchant` 和 `dv-updater`。

如果服务器上已经安装了 `dv-processing`，脚本不会重新安装，而是进行升级：参见[升级到 dv-signer](./upgrade.md)。

## 在一台服务器上安装

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

`dv-signer` 保存所有者的密钥并签署交易。与 `dv-processing` 在同一台服务器上时，它只监听 `127.0.0.1`，外部无法访问。

安装过程中，脚本会要求创建 **`dv-signer` 主密码**（至少 12 个字符）。所有者的全部密钥都用它加密。

::: danger 主密码不保存在任何地方，也无法找回
请把它保存在安全的地方。没有它，就无法打开 `dv-signer` 及其备份中的密钥。
:::

如果启用了防火墙，请开放端口 80 和 443。

## 在单独的服务器上运行 dv-signer {#separate-signer}

密钥可以保存在单独的服务器上，只有 `dv-processing` 连接到它。

1. 在 `dv-signer` 服务器上运行下面的命令。`dv-processing` 将通过服务器的第一个 IP 连接到它。如需使用其他地址（例如 DNS 名称），请在 `bash -c` 之前添加 `DV_SIGNER_HOST=<主机>`。

   ```bash
   sudo DV_SIGNER_ONLY=1 bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

   脚本会安装 `dv-signer`，询问主密码，并输出用于第二台服务器的命令，其中包含一次性连接码（`dvs1-…`）。连接码有效期为 2 小时。

2. 在 `dv-processing` 和 `dv-merchant` 服务器上运行输出的命令：

   ```bash
   sudo DV_SIGNER_JOIN=<连接码> bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

连接码包含 `dv-signer` 的地址、其证书的指纹和一次性密钥。服务器之间不复制任何密钥或证书。

在防火墙中**只对 `dv-processing` 服务器**开放 `dv-signer` 的端口（默认 9443）。端口可通过 `DV_SIGNER_PORT` 修改。

如果连接码已过期，请在 `dv-signer` 服务器上创建新的连接码：

```bash
sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
```

## 手动将 dv-processing 连接到 dv-signer {#manual-join}

从 0.10 版本起，没有 `dv-signer` 时 `dv-processing` 无法启动。`dv-processing` 和 `dv-merchant` 软件包可以提前安装，但 `dv-processing` 只有在连接到已安装并已解锁的 `dv-signer` 之后才能工作。`dv-merchant` 通过 `dv-processing` 发放钱包和执行提现，因此也只有在此之后才能工作。

通常脚本会自动连接 `dv-processing`。如果脚本结束时输出以下信息，则需要手动连接：

```
Installation completed, but dv-processing is not connected to dv-signer yet
```

例如，脚本在没有终端的情况下运行而无法询问主密码，或者连接码已过期，都会出现这种情况。

1. 准备 `dv-signer`。在新服务器上创建保管库（会询问主密码），在已有的服务器上解锁保管库：

   ```bash
   sudo dv-signer admin init      # 新保管库
   sudo dv-signer admin unlock    # 已有保管库
   ```

2. 在 `dv-signer` 服务器上创建连接码。在 `--addr` 中填写 `dv-processing` 用来连接的地址：

   ```bash
   # dv-signer 在同一台服务器上
   sudo dv-signer admin join-token --addr 127.0.0.1:9443 --replace

   # dv-signer 在单独的服务器上
   sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
   ```

   命令会输出一次性连接码 `dvs1-…`。

3. 在 `dv-processing` 所在服务器上连接并重启它：

   ```bash
   cd /home/dv/processing && sudo ./dv-processing signer join -c config.yaml <连接码>
   sudo chown -R dv:dv /home/dv/processing/signer
   sudo systemctl restart dv-processing
   ```

`signer join` 根据连接码中的证书指纹验证 `dv-signer`，在其中注册 `dv-processing`，并在 `config.yaml` 中添加 `signer:` 部分。配置的其余部分保持不变。

## 安装之后

在浏览器中打开 `http://<服务器 IP>` 或绑定到该 IP 的域名，完成设置。如何绑定域名：[域链接](./domain-linking.md)。

## 重启后解锁 dv-signer

每次重启 `dv-signer` 或服务器后，密钥保管库都会被锁定。锁定期间 `dv-processing` 无法签署交易，提现会等待。用主密码解锁：

```bash
sudo dv-signer admin unlock
```

查看保管库状态：

```bash
sudo dv-signer admin status
```

## dv-signer 备份

```bash
sudo dv-signer admin backup
```

备份由主密码加密，保存在 `/var/lib/dv-signer/backup`。请定期把备份复制到其他服务器或存储介质。

## 从处理钱包付款 {#processing-payout}

默认情况下，`dv-signer` 不会签署从处理钱包到任意地址的转账：这类付款无法用 2FA 验证码确认，因此会被拒绝。如果您需要从处理钱包付款，请在 `dv-signer` 服务器上的配置中允许它们。

::: warning 无需 2FA 验证码的付款
启用此设置后，`dv-signer` 会在没有 2FA 验证码的情况下签署从处理钱包发出的任何转账。如果 `dv-processing` 服务器被入侵，攻击者可以转走处理钱包中的全部资金。热钱包和冷钱包不受影响。处理钱包中只保留付款所需的金额。
:::

在 `/etc/dv-signer/config.yaml` 中添加 `policy` 部分，检查配置并重启 `dv-signer`。重启后保管库处于锁定状态，请解锁：

```bash
sudo nano /etc/dv-signer/config.yaml
```

```yaml
policy:
  external:
    processing_payout: true
```

```bash
sudo dv-signer config validate -c /etc/dv-signer/config.yaml
sudo systemctl restart dv-signer
sudo dv-signer admin unlock
```

同一设置也允许从处理钱包激活外部 Tron 地址。自己的钱包不需要此设置也能激活。

## 脚本参数

参数以环境变量的形式写在 `bash -c` 之前：

| 变量 | 含义 |
|---|---|
| `DV_SIGNER_ONLY=1` | 只安装 `dv-signer` |
| `DV_SIGNER_HOST=<主机>` | `dv-signer` 服务器的 DNS 名称或 IP，与 `DV_SIGNER_ONLY` 一起使用 |
| `DV_SIGNER_PORT=<端口>` | `dv-signer` 端口，默认 9443 |
| `DV_SIGNER_JOIN=<连接码>` | 连接到另一台服务器上的 `dv-signer` |
| `DV_UPGRADE=1` | 升级时不询问确认 |

在没有终端的情况下运行（例如从自动化系统运行）时，脚本无法询问主密码。此时保管库保持未初始化状态，脚本会输出需要手动执行的命令。

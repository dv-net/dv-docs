# 升级到 dv-signer

从 0.10 版本起，`dv-processing` 只通过 `dv-signer` 签署交易，没有它就无法启动。已有的安装使用与安装相同的脚本升级：

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

具体步骤以及升级后需要做的事情见下文。

::: warning 不要通过 yum/apt 或管理面板将 dv-processing 升级到 0.10
这样 `dv-processing` 会在没有 `dv-signer` 的情况下被升级，并且无法启动。请只使用脚本升级：它会先安装 `dv-signer` 并做备份，然后再升级 `dv-processing`。

脚本只在升级到 0.10 时需要。之后的 `dv-processing` 和 `dv-merchant` 版本照常通过管理面板更新（参见[后续更新](#later-updates)）。
:::

## 升级之前

- 确认 `dv-processing` 安装在这台服务器上：文件 `/home/dv/processing/dv-processing` 和 `/home/dv/processing/config.yaml` 存在。如果没有这些文件，脚本会开始**全新安装**，而不是升级。
- 为 `dv-signer` 主密码准备一个安全的保存位置。主密码不保存在任何地方，也无法找回。
- 在密钥迁移到 `dv-signer` 的过程中，提现会等待。请选择负载较低的时间。

## 升级

在 `dv-processing` 服务器上运行：

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

如果 `dv-signer` 要运行在单独的服务器上，请先在那台服务器上安装它（参见[在单独的服务器上运行 dv-signer](./installation.md#separate-signer)），然后在 `dv-processing` 服务器上运行输出的带有 `DV_SIGNER_JOIN=<连接码>` 的命令。

脚本会显示计划并询问 `Continue? [y/N]`。在您回答之前不会做任何更改。之后脚本会：

1. 安装 `dv-signer` 并要求创建主密码。在 `dv-signer` 就绪之前，`dv-processing` 照常工作；
2. 停止 `dv-processing`，并把其数据库、配置和可执行文件备份到 `/root/dv-upgrade-<日期>`；
3. 升级 `dv-processing` 并将其连接到 `dv-signer`；
4. 等待所有所有者的密钥迁移到 `dv-signer`。`dv-processing` 中的数据不会被删除；
5. 升级 `dv-merchant` 和 `dv-updater`；
6. 备份 `dv-signer`。

`dv-processing` 和 `dv-merchant` 的配置不会被覆盖。`/home/dv/processing/config.yaml` 中只会添加 `signer:` 部分。

如果出现问题，请排除原因后再次运行脚本：它会从中断的地方继续。

## 升级之后

脚本会在最后输出这些步骤，它们也会保存在 `/root/dv-upgrade-<日期>/README.txt` 中。

### 1. 检查商户

在管理面板中检查：

- 各商店的余额和钱包与升级前相同；
- 可以为客户发放新钱包；
- 向该钱包的付款能够入账；
- 提现（转账）能够完成。

如果您需要从处理钱包付款，请在 `dv-signer` 配置中启用：参见[从处理钱包付款](./installation.md#processing-payout)。

### 2. 清除 dv-processing 中的密钥信息

所有者的助记词、密码短语和 2FA 密钥现在保存在 `dv-signer` 中，但 `dv-processing` 数据库中仍留有副本。请清除它们。`dv-signer` 必须正在运行并已解锁（`sudo dv-signer admin status`）。

先进行检查。检查不会更改任何内容；每个所有者都必须是 `ok`：

```bash
sudo -u dv sh -c 'cd /home/dv/processing && ./dv-processing signer wipe-secrets -c config.yaml'
```

然后清除：

```bash
sudo -u dv sh -c 'cd /home/dv/processing && ./dv-processing signer wipe-secrets -c config.yaml --confirm'
```

::: danger 清除无法撤销
清除后，助记词只存在于 `dv-signer` 及其备份中，而它们只能用主密码打开。清除前请确认 `dv-signer` 的备份存在（`/var/lib/dv-signer/backup`），并且主密码已记录下来。
:::

未通过检查的所有者不会被清除，保持原样。

### 3. 删除升级备份

`/root/dv-upgrade-<日期>` 中以**明文**形式保存着所有所有者的助记词。全部检查完毕后，请删除它：

```bash
sudo rm -rf /root/dv-upgrade-<日期>
```

在删除之前，root 每次登录都会看到提醒。所有 `/root/dv-upgrade-*` 文件夹删除后，提醒会自行移除。

## 后续更新 {#later-updates}

升级到 0.10 之后，`dv-processing` 和 `dv-merchant` 仍像以前一样通过管理面板更新。更新时与 `dv-signer` 的连接保持不变。

`dv-signer` 不通过管理面板更新。请在 `dv-signer` 服务器上使用包管理器更新：

```bash
sudo yum install dv-signer      # CentOS / RHEL
sudo apt install dv-signer      # Debian / Ubuntu
```

更新会重启 `dv-signer` 并锁定保管库。更新后请立即解锁，否则提现会等待：

```bash
sudo dv-signer admin unlock
```

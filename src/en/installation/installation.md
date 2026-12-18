# Installation

The script installs PostgreSQL, Redis, `dv-signer`, `dv-processing`, `dv-merchant` and `dv-updater`.

If `dv-processing` is already installed on the server, the script does not reinstall it but upgrades it: see [Upgrade to dv-signer](./upgrade.md).

## Installation on one server

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

`dv-signer` keeps the owner keys and signs transactions. On the same server as `dv-processing` it listens on `127.0.0.1` only and can not be reached from outside.

During the installation the script asks you to create the **`dv-signer` master password** (12 characters or more). It encrypts all owner keys.

::: danger The master password is not stored anywhere and can not be recovered
Keep it in a safe place. Without it the keys in `dv-signer` and in its backups can not be opened.
:::

If a firewall is enabled, open ports 80 and 443.

## dv-signer on a separate server {#separate-signer}

The keys can be kept on a separate server that only `dv-processing` connects to.

1. On the `dv-signer` server run the command below. `dv-processing` will connect to it at the first IP of the server. For another address (for example, a DNS name) add `DV_SIGNER_HOST=<host>` before `bash -c`.

   ```bash
   sudo DV_SIGNER_ONLY=1 bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

   The script installs `dv-signer`, asks for the master password and prints the command for the second server with a one-time join code (`dvs1-…`). The code is valid for 2 hours.

2. On the `dv-processing` and `dv-merchant` server run the printed command:

   ```bash
   sudo DV_SIGNER_JOIN=<code> bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

The code carries the `dv-signer` address, the fingerprint of its certificate and a one-time secret. No keys or certificates are copied between the servers.

Open the `dv-signer` port (9443 by default) in the firewall **only for the `dv-processing` server**. The port is set with `DV_SIGNER_PORT`.

If the code has expired, create a new one on the `dv-signer` server:

```bash
sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
```

## Connecting dv-processing to dv-signer by hand {#manual-join}

From version 0.10 on, `dv-processing` does not start without `dv-signer`. The `dv-processing` and `dv-merchant` packages can be installed earlier, but `dv-processing` works only after it is connected to an installed and unlocked `dv-signer`. `dv-merchant` issues wallets and makes withdrawals through `dv-processing`, so it works only after that too.

Usually the script connects `dv-processing` itself. Connect it by hand when the script ends with:

```
Installation completed, but dv-processing is not connected to dv-signer yet
```

This happens, for example, when the script runs without a terminal and can not ask for the master password, or when the join code has expired.

1. Prepare `dv-signer`. On a new server create the vault (it asks for the master password), on an existing one unlock it:

   ```bash
   sudo dv-signer admin init      # new vault
   sudo dv-signer admin unlock    # existing vault
   ```

2. Create a join code on the `dv-signer` server. Set `--addr` to the address `dv-processing` connects to:

   ```bash
   # dv-signer on the same server
   sudo dv-signer admin join-token --addr 127.0.0.1:9443 --replace

   # dv-signer on a separate server
   sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
   ```

   The command prints a one-time code `dvs1-…`.

3. Connect `dv-processing` on its server and restart it:

   ```bash
   cd /home/dv/processing && sudo ./dv-processing signer join -c config.yaml <code>
   sudo chown -R dv:dv /home/dv/processing/signer
   sudo systemctl restart dv-processing
   ```

`signer join` verifies `dv-signer` by the certificate fingerprint in the code, registers `dv-processing` in it and adds the `signer:` section to `config.yaml`. The rest of the config is not changed.

## After the installation

Open `http://<server IP>` or a domain linked to this IP in the browser and finish the setup. How to link a domain: [Domain linking](./domain-linking.md).

## Unlocking dv-signer after a restart

After every restart of `dv-signer` or reboot of the server the key vault is locked. While it is locked, `dv-processing` can not sign transactions and withdrawals wait. Unlock it with the master password:

```bash
sudo dv-signer admin unlock
```

The state of the vault:

```bash
sudo dv-signer admin status
```

## dv-signer backups

```bash
sudo dv-signer admin backup
```

The backup is encrypted with the master password and saved to `/var/lib/dv-signer/backup`. Copy the backups to another server or storage regularly.

## Payouts from the processing wallet {#processing-payout}

By default `dv-signer` does not sign transfers from the processing wallet to arbitrary addresses: such payouts can not be confirmed with a 2FA code, so they are refused. If you make payouts from the processing wallet, allow them in the `dv-signer` config on its server.

::: warning Payouts without a 2FA code
With this setting `dv-signer` signs any transfer from the processing wallet without a 2FA code. If the `dv-processing` server is compromised, an attacker can send away everything on the processing wallet. Hot and cold wallets are not affected. Keep on the processing wallet only the amount needed for payouts.
:::

Add the `policy` section to `/etc/dv-signer/config.yaml`, check the config and restart `dv-signer`. After the restart the vault is locked, unlock it:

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

The same setting allows activating external Tron addresses from the processing wallet. Your own wallets are activated without it too.

## Script settings

Settings are environment variables before `bash -c`:

| Variable | Meaning |
|---|---|
| `DV_SIGNER_ONLY=1` | install only `dv-signer` |
| `DV_SIGNER_HOST=<host>` | DNS name or IP of the `dv-signer` server, with `DV_SIGNER_ONLY` |
| `DV_SIGNER_PORT=<port>` | `dv-signer` port, 9443 by default |
| `DV_SIGNER_JOIN=<code>` | connect to `dv-signer` on another server |
| `DV_UPGRADE=1` | upgrade without asking to confirm |

Run without a terminal (for example, from an automation system), the script can not ask for the master password. The vault is then left uninitialized and the script prints the commands to run by hand.

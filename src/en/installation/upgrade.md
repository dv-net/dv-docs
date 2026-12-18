# Upgrade to dv-signer

From version 0.10 on, `dv-processing` signs transactions only through `dv-signer` and does not start without it. An existing installation is upgraded with the same script as the installation:

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

The steps and what to do after the upgrade are described below.

::: warning Do not update dv-processing to 0.10 with yum/apt or from the admin panel
`dv-processing` would be updated without `dv-signer` and would not start. Upgrade only with the script: it installs `dv-signer` and makes a backup first, and updates `dv-processing` after that.

The script is needed only for the move to 0.10. Later versions of `dv-processing` and `dv-merchant` are updated as usual, from the admin panel (see [Later updates](#later-updates)).
:::

## Before the upgrade

- Make sure `dv-processing` is installed on this server: the files `/home/dv/processing/dv-processing` and `/home/dv/processing/config.yaml` exist. Without them the script starts a **new installation**, not an upgrade.
- Prepare a safe place for the `dv-signer` master password. It is not stored anywhere and can not be recovered.
- Withdrawals wait while the keys are moved into `dv-signer`. Choose a time of low load.

## Upgrade

On the `dv-processing` server run:

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

If `dv-signer` is to run on a separate server, install it there first (see [dv-signer on a separate server](./installation.md#separate-signer)), then run the printed command with `DV_SIGNER_JOIN=<code>` on the `dv-processing` server.

The script shows the plan and asks `Continue? [y/N]`. Nothing is changed before you answer. Then it:

1. installs `dv-signer` and asks you to create the master password. Until `dv-signer` is ready, `dv-processing` keeps working as before;
2. stops `dv-processing` and saves a backup of its database, config and binary to `/root/dv-upgrade-<date>`;
3. updates `dv-processing` and connects it to `dv-signer`;
4. waits until the keys of all owners are moved into `dv-signer`. Nothing is deleted in `dv-processing`;
5. updates `dv-merchant` and `dv-updater`;
6. makes a backup of `dv-signer`.

The configs of `dv-processing` and `dv-merchant` are not overwritten. Only the `signer:` section is added to `/home/dv/processing/config.yaml`.

If something goes wrong, fix the cause and run the script again: it continues where it stopped.

## After the upgrade

The script prints these steps at the end. They are also saved to `/root/dv-upgrade-<date>/README.txt`.

### 1. Check the merchant

In the admin panel check that:

- the balances and wallets of the stores are the same as before the upgrade;
- a new wallet is issued to a customer;
- a payment to it is credited;
- a transfer (withdrawal) goes through.

If you make payouts from the processing wallet, enable them in the `dv-signer` config: see [Payouts from the processing wallet](./installation.md#processing-payout).

### 2. Wipe the secrets in dv-processing

The mnemonics, passphrases and 2FA secrets of the owners are in `dv-signer` now, but copies are left in the `dv-processing` database. Wipe them. `dv-signer` must be running and unlocked (`sudo dv-signer admin status`).

First the check. It changes nothing; every owner must be `ok`:

```bash
sudo -u dv sh -c 'cd /home/dv/processing && ./dv-processing signer wipe-secrets -c config.yaml'
```

Then wipe:

```bash
sudo -u dv sh -c 'cd /home/dv/processing && ./dv-processing signer wipe-secrets -c config.yaml --confirm'
```

::: danger Wiping can not be undone
Afterwards the mnemonics are only in `dv-signer` and its backups, which open only with the master password. Before wiping make sure a `dv-signer` backup exists (`/var/lib/dv-signer/backup`) and the master password is written down.
:::

Owners that fail the check are not wiped and stay as they are.

### 3. Delete the upgrade backup

`/root/dv-upgrade-<date>` holds the mnemonics of all owners **in the clear**. When everything is checked, delete it:

```bash
sudo rm -rf /root/dv-upgrade-<date>
```

Until it is deleted, root sees a reminder at every login. Once all `/root/dv-upgrade-*` folders are deleted, the reminder removes itself.

## Later updates {#later-updates}

After the move to 0.10, `dv-processing` and `dv-merchant` are updated from the admin panel as before. The connection to `dv-signer` is kept by the update.

`dv-signer` is not updated from the admin panel. Update it with the package manager on the `dv-signer` server:

```bash
sudo yum install dv-signer      # CentOS / RHEL
sudo apt install dv-signer      # Debian / Ubuntu
```

The update restarts `dv-signer` and locks the vault. Unlock it right after the update, otherwise withdrawals wait:

```bash
sudo dv-signer admin unlock
```

# Seed-Phrase: Export, Import und Adresssuche

Die Seed-Phrase ist der Master-Schlüssel Ihres Händlers. Alle Hot-Wallet-Adressen werden daraus mathematisch abgeleitet. Mit der Seed-Phrase können Sie jede Adresse wiederherstellen und alle jemals erzeugten Einzahlungsadressen finden.

> ⚠️ **Die Seed-Phrase ist das sensibelste Geheimnis.** Wer sie kennt, hat Zugriff auf alle Wallets. Offline und sicher aufbewahren; niemals weitergeben.

## Seed-Phrase exportieren

Das Control Panel lädt die Seed-Phrase nicht herunter. Die Seed liegt in `dv-signer` und wird nur auf dem Server angezeigt, auf dem `dv-signer` installiert ist.

1. Verbinden Sie sich mit dem Server von `dv-signer`. Liegt er auf demselben Server wie der Händler, nutzen Sie diesen Server.
2. Ist der Tresor gesperrt: `sudo dv-signer admin unlock`
3. Schlüssel auflisten: `sudo dv-signer admin list-keys`. Die Schlüsselkennung steht in der Spalte **KEY ID**.
4. Seed anzeigen: `sudo dv-signer admin export-mnemonic <key_id>`.
   - Der Befehl fragt erneut nach dem Master-Passwort.
   - Die Phrase wird nur im Terminal (`/dev/tty`) ausgegeben, nicht nach stdout und nicht in eine Datei. Ohne Umleitung der Ausgabe starten.
   - Eine erneute Anzeige auf diesem Signer ist standardmäßig nach 10 Minuten möglich (`vault.export_interval` / `DV_SIGNER_VAULT_EXPORT_INTERVAL`).
   - Nach dem Notieren Enter drücken: Bildschirm und Scrollback werden geleert. tmux/screen leeren ihren eigenen Scrollback nicht.
   - Hat der Befehl eine BIP39-Passphrase angezeigt, bewahren Sie sie zusammen mit der Seed auf.

> Auf Papier oder auf einem offline-Gerät ohne Internet speichern.

## Seed-Phrase in eine Wallet importieren

Der Import ermöglicht Zugriff auf alle Händler-Adressen über eine Standard-Krypto-Wallet.

### MetaMask (EVM)

1. [MetaMask](https://metamask.io) installieren
2. **Import an existing wallet** wählen
3. Seed-Phrase (12 oder 24 Wörter) in Reihenfolge eingeben. Wurde eine BIP39-Passphrase angezeigt, diese ebenfalls eingeben
4. Passwort setzen und Setup abschließen
5. Netzwerk oben auswählen

> MetaMask unterstützt alle EVM-Netzwerke: Ethereum, Base, BNB Chain, Polygon, Arbitrum u. a.

### OKX Wallet (EVM + BTC u. a.)

1. [OKX Wallet](https://www.okx.com/web3) installieren
2. **Import wallet → Seed phrase**
3. Seed-Phrase in Reihenfolge eingeben. Wurde eine BIP39-Passphrase angezeigt, diese ebenfalls eingeben
4. Passwort setzen
5. Gewünschtes Netzwerk bzw. Coin wählen

> OKX bietet EVM, Bitcoin, Bitcoin Cash u. v. m.

## Einzahlungsadressen aus der Seed-Phrase finden {#deposit-addresses}

DV.net nutzt standardisierte Ableitungspfade (derivation paths).

### Standard-Pfade

| Netzwerk | Ableitungspfad |
|---|---|
| Ethereum und alle EVM | `m/44'/60'/0'/0/N` |
| Bitcoin (Legacy) | `m/44'/0'/0'/0/N` |
| Bitcoin (SegWit) | `m/84'/0'/0'/0/N` |
| Bitcoin Cash | `m/44'/145'/0'/0/N` |

`N` ist der Index (0, 1, 2, …).

### Konkrete Adresse finden

Am einfachsten mit einem Tool, das alle abgeleiteten Adressen mit Indizes und Private Keys listet.

#### Tool: iancoleman BIP39

[iancoleman.io/bip39](https://iancoleman.io/bip39/) — Open-Source im Browser; Seite speichern und offline öffnen.

> ⚠️ **Seed-Phrase nur offline eingeben.** Seite per „Speichern unter“ speichern, Internet trennen, dann eingeben. Niemals auf fremden Geräten und nicht online eingeben.

**Vorgehen:**

1. Seite öffnen und offline speichern (Strg+S / Cmd+S)
2. Offline die gespeicherte Datei im Browser öffnen
3. In **BIP39 Mnemonic** die Seed-Phrase eintragen. Wurde eine BIP39-Passphrase angezeigt, diese ebenfalls eingeben
4. Unter **Coin** wählen:
   - `ETH — Ethereum` für alle EVM-Ketten
   - `BTC — Bitcoin` für Legacy/SegWit
   - `BCH — Bitcoin Cash`
5. Unter **Derivation Path** den passenden Tab (**BIP44** / **BIP84**)
6. Tabelle **Derived Addresses** nutzen
7. Adresse mit der Transaktion abgleichen
8. Passenden Private Key kopieren und in Wallet importieren

Standard: Indizes 0–19; mehr über **Show more rows** oder **starting from index**.

> Die meisten Adressen liegen zwischen 0 und 1000; Bereich schrittweise erweitern (z. B. je 20).

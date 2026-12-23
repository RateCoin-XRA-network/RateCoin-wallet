![Ratecoin Wallet download and staking](assets/ratecoin-wallet-download-staking-app-banner.png)

# Ratecoin Wallet: Proof-of-Stake desktop wallet for XRA

A standalone desktop wallet for the Ratecoin (XRA) network, with staking and coin control built in.

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/blob/HEAD/COPYING"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.0.0.5

<p align="center"><a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`rate-coin-wallet-v2.0.0.5-win.exe`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe) | `98ffbaf5c60fbb0823ab3b1bf10d202eb0307c20ca76c9305783cf2280ddbe50` |
| [`rate-coin-wallet-v2.0.0.5-macos.dmg`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg) | `52946079a7155d513e57eb5caf2dc913cc2b8ee75e1bd4fd3e76591ebbf0e7be` |
| [`rate-coin-wallet-v2.0.0.5-Linux64.tar.gz`](https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz) | `2b8151e6b311665a83185e7e59edfad01cd3ef2fb2f6860bf461214bb800d08c` |
<!-- SHA256-END -->


> Official Ratecoin Wallet builds come from this repository only. Never send a wallet file, passphrase or private key to anyone.

## What Ratecoin Wallet solves

Ratecoin Wallet is the official desktop client for Ratecoin (XRA), a standalone Proof-of-Stake chain launched in June 2015. It keeps your keys in a Berkeley DB wallet.dat file on your own computer, encrypts them with a passphrase you choose, and signs every send and stake locally. There is no account, no registration and no seed phrase. The wallet runs on Windows, macOS and Linux as one client on the same chain, so a wallet.dat made on one system opens on the others.

What sets Ratecoin apart from a generic coin wallet is that staking on this chain is decided per output, not per balance. Each payment you receive arrives as its own output with its own age and staking weight. Ratecoin Wallet shows that per-output view: amount, age, age tier and status on each row, plus an honest staking estimate presented as a probability with its inputs visible. Coin control lets you stop one output from staking, resume it later, or split a large output into several smaller ones. The result is a wallet that shows you what is actually happening on the chain instead of a single total that cannot answer the question.

The current release is v2.0.0.5, published with one file per system: a Windows installer, a macOS disk image and a 64-bit Linux archive. Every file has a published SHA-256 value on this page and on the release page.

## Everyday tasks in Ratecoin Wallet.

- **Install and update.** Pick the build for your system and follow the [Ratecoin Wallet download guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-download-official.md), then move your existing wallet forward with the [Ratecoin Wallet update guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-update-guide.md).
- **Protect the keys.** Choose a passphrase on first start with the [Ratecoin Wallet passphrase guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-set-passphrase.md) and keep an off-machine copy with the [Ratecoin Wallet wallet.dat backup guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-backup-wallet-dat.md).
- **Recover an old file.** Bring a 2015 wallet.dat into the current client with the [Ratecoin Wallet wallet.dat recovery guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-recover-wallet-dat.md).
- **Start staking.** Sync, unlock and stay online as the [Ratecoin Wallet staking setup guide](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-staking-setup.md) describes, then read your odds in the [coin age tiers guide](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-coin-age-tiers.md).
- **Control the outputs.** Stop or resume a single output with the [Ratecoin Wallet coin control guide](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-coin-control.md) and change the mix with the [split output guide](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-split-output.md).
- **Send and receive.** Move coins with the [Ratecoin Wallet send guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-send-xra.md) and receive them with the [Ratecoin Wallet receive guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-receive-xra.md).
- **Check the chain.** Confirm any payment in the [Ratecoin-explorer transaction guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-guides/blob/HEAD/ratecoin-wallet-explorer-guide.md).

## Common problems and quick fixes

| Symptom | First fix |
|---|---|
| Wallet opens, spinner turns, height does not move | Install the current release, then follow the [five sync states](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-not-syncing.md) |
| Peer count sits at zero with no error | Fix the peer list through the [configuration file guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-sync-config-file.md) |
| An output has not staked | Run the six checks in the [stake not earning guide](https://github.com/RateCoin-XRA-network/RateCoin-staking-guides/blob/HEAD/ratecoin-wallet-stake-not-earning.md) |
| Zero balance after importing wallet.dat | Let the rescan finish, then use the [zero balance guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-zero-balance-after-import.md) |
| A transaction does not show in the list | Compare the wallet height with the chain using the [missing transaction guide](https://github.com/RateCoin-XRA-network/RateCoin-wallet-fixes/blob/HEAD/ratecoin-wallet-transaction-not-showing.md) |

The first fix for every problem is the current v2.0.0.5 build from the release page. A client built before the July 2015 hard fork cannot sync today, and no setting brings it forward.

## Questions people ask

### Does Ratecoin Wallet use a seed phrase?

No. Keys live in a Berkeley DB wallet.dat file protected by your passphrase, and there is no seed phrase. The file and the passphrase are the backup, so copy the file to a second device.

### Does staking lock my coins?

No. Staking never locks your coins. They stay spendable, subject to the 50-block maturity on anything a stake pays out.

### Is Ratecoin a token?

No. Ratecoin is a standalone Proof-of-Stake chain with its own code, its R-prefixed addresses and its own reward curve. The block target is three minutes and the stake age cap is 256 days.

### What does the wallet protect?

It protects the keys stored in wallet.dat with your passphrase and signs sends and stakes on your device without sending secret material anywhere. Protection stops at the operating system: malware on an unlocked machine can read the keys.

### Where do downloads verify against?

Every asset in v2.0.0.5 has a SHA-256 value in the table above and on the release page. Type the repository address yourself and compare the value before you run any file.

## How to install Ratecoin Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-win.exe">rate-coin-wallet-v2.0.0.5-win.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `98ffbaf5c60fbb0823ab3b1bf10d202eb0307c20ca76c9305783cf2280ddbe50`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-macos.dmg">rate-coin-wallet-v2.0.0.5-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `52946079a7155d513e57eb5caf2dc913cc2b8ee75e1bd4fd3e76591ebbf0e7be`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz && tar -xf app.tar.gz && chmod +x rate-coin-wallet && ./rate-coin-wallet
```

Manual install:
1. Download <a href="https://github.com/RateCoin-XRA-network/RateCoin-wallet/releases/latest/download/rate-coin-wallet-v2.0.0.5-Linux64.tar.gz">rate-coin-wallet-v2.0.0.5-Linux64.tar.gz</a>.
2. Extract the archive.
3. Run `rate-coin-wallet`.

Check the download: run the command below and compare the result with `2b8151e6b311665a83185e7e59edfad01cd3ef2fb2f6860bf461214bb800d08c`.

```bash
sha256sum app.tar.gz
```


## About and license

Ratecoin Wallet is published by RateCoin Community for the Ratecoin (XRA) network. Run the client on a computer you own and physically control, keep your wallet.dat backed up, and never share your passphrase or wallet file. The source is published in this repository under the MIT License; read the COPYING file at the repository root for the full text and copyright notices.

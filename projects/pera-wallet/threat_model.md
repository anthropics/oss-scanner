# Pera Wallet threat model

Pera Wallet is a self-custodial wallet for Algorand (with EVM chain support) on iOS, Android and a browser extension, written in TypeScript on React Native. Keys are generated and stored on the device, transactions are built and signed on the device, and the app talks to Pera's backend, Algorand node/indexer and EVM RPC endpoints for chain data, prices, swaps and notifications.

## Assets

- Mnemonics, HD seeds, private keys and passkey material held by the keystore (`extensions/*keystore*`, `extensions/vault-chrome`, `packages/kms`).
- Funds: the wallet must sign only what the user was shown and approved: the same receivers, amounts, assets, fees and rekey/close-to fields.
- Encrypted backups and account-transfer payloads (`packages/backup`, `packages/migrate`).
- Account addresses, contacts and history (privacy).

## Where untrusted input enters

- **dApps**: WalletConnect sessions and requests (`packages/walletconnect`), ARC-0027 / injected-provider requests (`packages/arc0027`, `packages/dapp`, `extensions/provider`), and the in-app browser. A dApp may send any transaction group or EVM call; what is signed must match what the signing screen showed.
- **Signing pipeline** (`packages/signing`, `packages/transactions`, `packages/multisig`, `packages/fee-delegation`): decoding and summarising transactions and groups, rekeys, close-outs, pre-signed slots from swap providers.
- **Deep links and QR codes** (`packages/deeplinks`, `apps/mobile/src/modules/deeplink`): may prefill a screen but must not move funds or change settings without user confirmation.
- **Backend and chain data**: Pera API, Algorand node/indexer, EVM RPC, swap quotes (`packages/swaps`), names (`packages/names`, `packages/nfd`), asset metadata. These may be malicious or impersonated; they must not change what is signed.
- **Imported material**: mnemonics, backup files, account-transfer QR payloads, Ledger responses (`extensions/ledger-*`).

## Out of scope

- `apps/benchmarks`, `e2e`, `conformance*`, `packages/dev-fixtures`, `packages/devtools`, test files and tooling under `tools/`.
- Findings that need a rooted/jailbroken device or physical access to an unlocked device.
- Vulnerabilities in third-party dependencies, unless Pera's own usage makes them exploitable.

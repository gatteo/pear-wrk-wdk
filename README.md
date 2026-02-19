# @tetherto/pear-wrk-wdk

The foundational infrastructure for running the Tether Wallet Development Kit (WDK) inside a **Bare Worklet**.

This package provides the primitives—RPC handlers, lifecycle management, and secure secret storage—to host WDK modules in a separate thread. This architecture allows you to run a full Javascript-based wallet stack anywhere the Bare runtime is embedded (Mobile, Desktop, Server, or Embedded devices) while keeping heavy cryptographic operations isolated from your main application thread.

## What is a Bare Worklet?

A **Bare Worklet** is a lightweight, isolated JavaScript environment (similar to a thread) running within the Bare runtime. Unlike standard Node.js workers, Worklets are designed for the Pear ecosystem to provide high-performance, non-blocking execution contexts.

In the context of a wallet, the Worklet acts as a "security enclave" running in the background. It holds the private keys in memory and performs signing operations, while your main application (the UI) simply sends requests to it.

## Why Use This?

The WDK is written in JavaScript, making it highly portable. However, cryptographic operations and network requests can be resource-intensive.

This package enables a **Worklet Architecture** where:
*   **Write Once, Run Anywhere**: You define your wallet logic (WDK setup) once in JavaScript.
*   **Thread Isolation**: The wallet runs in a dedicated Bare background thread, preventing UI freezes or main-process blocking on any platform.
*   **Secure & Standardized**: It provides a pre-built HRPC (Hyper RPC) bridge to communicate securely between your Host Application and the Wallet Worklet.

## Architecture

This package acts as the infrastructure layer for your worklet, handling the "plumbing" so you can focus on the wallet logic.

```mermaid
graph TD
    subgraph "Host Application"
        direction TB
        Host[Main App / UI]
        Client[HRPC Client]
    end

    subgraph "Bare Worklet (Background Thread)"
        direction TB
        Entry[worklet.js Entry]
        Infra["@tetherto/pear-wrk-wdk"]
        WDK[WDK Core & Modules]
    end

    Host --> Client
    Client <== IPC/HRPC ==> Entry
    Entry --> Infra
    Entry --> WDK
```

## Implementation Guide

While this package provides the core infrastructure, you typically don't need to implement everything manually. We provide high-level tooling to generate the worklet and consume it easily.

### Recommended: Automated Tooling

> **Note**: You likely do not need to install `@tetherto/pear-wrk-wdk` directly. It is a low-level dependency used internally by the higher-level libraries.

1.  **Generate the Worklet**: Install **[`@tetherto/wdk-worklet-bundler`](#)** (usually as a dev dependency). It provides a CLI to automatically generate the worklet entry file based on your WDK modules configuration.
2.  **Connect in your App**: Install **[`@tetherto/wdk-react-native-core`](#)** (or other platform-specific core libraries). This provides ready-to-use hooks to interact with the worklet without needing to manually manage the HRPC connection or the worklet lifecycle.

### Manual Implementation (For Custom Setups)

If you are building a custom integration (e.g., for Desktop, Server, or a custom Bare embedding) and cannot use the pre-built tools, you can implement the architecture manually using the primitives in this package.

#### 1. The Worklet Entry (Background Context)

Create an entry file (e.g., `src/worklet.js`) for your background thread. This file configures *which* WDK modules are available. This script runs inside the Bare worklet environment.

```javascript
/* src/worklet.js */
const { registerRpcHandlers } = require('@tetherto/pear-wrk-wdk/worklet')
const { WDK } = require('@tetherto/wdk')

// Import the specific wallet managers you need
const EvmWalletManager = require('@tetherto/wdk-wallet-evm')
const SparkWalletManager = require('@tetherto/wdk-wallet-spark')

// Define the context
// This tells the infrastructure which modules to expose to the host
const context = {
  WDK, 
  walletManagers: {
    ethereum: EvmWalletManager,
    spark: SparkWalletManager
  },
  protocolManagers: {}, // e.g. AAVE, Uniswap adapters
  requiredNetworks: ['ethereum', 'spark'],
  wdk: null // Initialized via RPC later
}

// Bind the standard WDK RPC handlers to the provided RPC server
module.exports = (rpc) => {
  registerRpcHandlers(rpc, context)
}
```

#### 2. The Host Client (Main Context)

In your main application (whether it's a CLI, a Mobile App, or a Desktop App), you connect to the worklet using the `HRPC` client.

```javascript
const { HRPC } = require('@tetherto/pear-wrk-wdk')
const IPC = require('bare-ipc')

// Initialize the connection to the worklet
// The specific IPC setup depends on how you embed Bare (e.g. bare-kit, pear)
const ipc = new IPC() 
const hrpc = new HRPC(ipc)

// 1. Secrets Management (Happens inside the worklet)
// Generates entropy and encrypts it in memory immediately
const secrets = await hrpc.generateEntropyAndEncrypt({ wordCount: 12 })

// 2. Initialize the WDK
await hrpc.initializeWDK({
  encryptionKey: secrets.encryptionKey,
  encryptedSeed: secrets.encryptedSeedBuffer,
  config: JSON.stringify({
    networks: {
      ethereum: { 
        blockchain: 'ethereum', 
        config: { rpcUrl: 'https://...' } 
      }
    }
  })
})

// 3. Execute Wallet Methods
// The call is serialized, sent to the worklet, executed, and returned
const address = await hrpc.callMethod({
  methodName: 'getAddress',
  network: 'ethereum',
  accountIndex: 0
})
```

## API Reference

### Secrets & Security
*   **`generateEntropyAndEncrypt(wordCount)`**: Generates BIP39 mnemonics and encrypts them immediately in the worklet memory. Returns only the encrypted buffer and key to the host.
*   **`getMnemonicFromEntropy(encryptedEntropy, key)`**: Decrypts and returns the mnemonic.
*   **`getSeedAndEntropyFromMnemonic(mnemonic)`**: Migrates an existing mnemonic into the secure encrypted storage format.

### WDK Lifecycle
*   **`initializeWDK(params)`**: Boots up the WDK instance inside the worklet.
    *   `encryptionKey`: The key to decrypt the seed (returned by `generateEntropyAndEncrypt`).
    *   `encryptedSeed`: The encrypted seed buffer (returned by `generateEntropyAndEncrypt`).
    *   `config`: JSON stringified configuration object (must contain `networks`).
*   **`dispose()`**: Tears down the WDK instance and clears sensitive memory.

### Wallet Interaction
*   **`callMethod(params)`**: The primary gateway for all wallet actions.
    *   `methodName`: The WDK method to call (e.g., `sendTransaction`, `signMessage`).
    *   `network`: The target blockchain (e.g., `ethereum`).
    *   `accountIndex`: The index of the account to use (e.g., `0`).
    *   `args`: Arguments for the method.

### Dynamic Registration
*   **`registerWallet(config)`**: Add support for a new blockchain network at runtime.
*   **`registerProtocol(config)`**: Add support for a new protocol (e.g., DeFi adapter) at runtime.

// Fee rates (chain-specific)
const fees = await wdk.getFeeRates('ethereum')
```

### Transfers and Quotes (Native)

```javascript
// Quote native transfer fee
const quote = await wdk.quoteSendTransaction('ethereum', 0, {
  to: '0xRecipient',
  value: 1000000000000000n // 0.001 ETH
})

// Send native transfer
const result = await wdk.sendTransaction('ethereum', 0, {
  to: '0xRecipient',
  value: 1000000000000000n
})
console.log(result.hash)
```

### Account Abstraction Flows

Supported on EVM (ERC-4337), TON (gasless), TRON (gasfree).

```javascript
// Derive an abstracted account and read balances
const aaAddress = await wdk.getAbstractedAddress('ethereum', 0)
const aaNativeBalance = await wdk.getAbstractedAddressBalance('ethereum', 0)

// Token balance (e.g., ERC20 on EVM)
const tokenBalance = await wdk.getAbstractedAddressTokenBalance(
  'ethereum', 0, '0xdAC17F958D2ee523a2206206994597C13D831ec7'
)

// Token transfer via AA
const transfer = await wdk.abstractedAccountTransfer('ethereum', 0, {
  token: '0xdAC17F...ec7',
  recipient: '0xRecipient',
  amount: 1_000_000n // base units
}, {
  // Optionally override configured transferMaxFee or paymaster token
  transferMaxFee: 2_000_000n,
  paymasterToken: { address: '0xPaymasterToken' }
})

// Quote AA transfer
const transferQuote = await wdk.abstractedAccountQuoteTransfer('ethereum', 0, {
  token: '0xdAC17F...ec7',
  recipient: '0xRecipient',
  amount: 1_000_000n
})

// AA send transaction (array of EVM tx objects)
const txResult = await wdk.abstractedSendTransaction('ethereum', 0, [{
  to: '0xContract',
  value: 0,
  data: '0x...' // encoded calldata
}])

// Receipt lookup
const receipt = await wdk.getTransactionReceipt('ethereum', 0, txResult.hash)
```


```javascript
const approveTx = await wdk.getApproveTransaction({
  token: '0xdAC17F...ec7',
  recipient: '0xSpender',
  amount: 1000000n
})
// { to, value: 0, data }
```

### Disposing

```javascript
wdk.dispose()

## 🔌 Integration Guide (React Native Bare)

1. Install the package; `postinstall` generates the bundle automatically.
2. Import `bundle` early in app startup to ensure the worklet code is loaded.
3. Use `HRPC` requests (see `hrpc-doc.md`) to call worklet commands, or call `WDK` directly if off-thread execution is not required.
4. For account abstraction, ensure relevant chain configs include `paymasterToken` if needed.

Minimal example:

```javascript
import WDK, { bundle, HRPC } from '@tetherto/pear-wrk-wdk'
const wdk = new WDK(seed, config)
const address = await wdk.getAddress('ethereum', 0)
```
```

## 📚 API Reference

### WDK

Constructor:

```javascript
new WDK(seedOrSeeds, config)
```

- `seedOrSeeds`: `string | Uint8Array | { ethereum, arbitrum, polygon, ton, tron, bitcoin, solana }`
- `config`: `{ ethereum, arbitrum, polygon, ton, tron, bitcoin, solana }` where each chain entry matches its wallet package config

Methods (async unless noted):

- `getAccount(blockchain, index=0): Promise<IWalletAccount>`
- `getAccountByPath(blockchain, path): Promise<IWalletAccount>`
- `getFeeRates(blockchain): Promise<FeeRates>`
- `getAddress(blockchain, index): Promise<string>`
- `getAddressBalance(blockchain, index): Promise<number>`
- `quoteSendTransaction(blockchain, index, options): Promise<{ fee: bigint }>`
- `sendTransaction(blockchain, index, options): Promise<{ hash: string, fee: bigint }>`
- `getAbstractedAccount(blockchain, index=0): Promise<IWalletAccount>`
- `getAbstractedAccountByPath(blockchain, path): Promise<IWalletAccount>`
- `getAbstractedAddress(blockchain, index): Promise<string>`
- `getAbstractedAddressBalance(blockchain, index): Promise<number>`
- `getAbstractedAddressTokenBalance(blockchain, index, tokenAddress): Promise<number>`
- `getAbstractedAddressPaymasterTokenBalance(blockchain, index): Promise<number>`
- `abstractedAccountTransfer(blockchain, index, transferOptions, transferConfig?): Promise<TransferResult>`
- `abstractedAccountQuoteTransfer(blockchain, index, transferOptions, transferConfig?): Promise<Omit<TransferResult,'hash'>>`
- `abstractedSendTransaction(blockchain, index, evmTransactions[], transferConfig?): Promise<TransactionResult>`
- `getTransactionReceipt(blockchain, index, hash): Promise<unknown | null>`
- `getApproveTransaction({ token, recipient, amount }): Promise<EvmTransaction>`
- `dispose(): void`

Supported blockchains enum values: `ethereum`, `arbitrum`, `polygon`, `ton`, `tron`, `bitcoin`, `solana`.

## 📦 Bundle Lifecycle & Performance

The prebuilt bundle is generated on `postinstall` via `bare-pack` for common iOS and Android targets.

- Regenerate when updating targets or this package: `npm run gen:bundle`.
- If CI cannot run `bare-pack`, consider committing the bundle to the repo.
- Performance: load once at startup and reuse the HRPC context to avoid re-initialization costs.

```javascript
import { bundle } from '@tetherto/pear-wrk-wdk'
// bundle points to bundle/worklet.bundle.mjs
```

Targets (from `gen:bundle`):
- iOS: `ios-arm64`, `ios-arm64-simulator`, `ios-x64-simulator`
- Android: `android-arm`, `android-arm64`, `android-ia32`, `android-x64`

## 🔌 HRPC

An HRPC schema and helpers are provided to integrate the worklet in a host app. See `hrpc-doc.md` for the current commands (e.g., `workletStart`, `getAddress`, `sendTransaction`, AA variants, etc.).

```javascript
import { HRPC } from '@tetherto/pear-wrk-wdk'
// Use HRPC.spec / messages as needed in your host runtime
```

## 🌐 Supported Chains

- Ethereum, Arbitrum, Polygon (EVM and Account Abstraction via `@tetherto/wdk-wallet-evm` and `@tetherto/wdk-wallet-evm-erc-4337`)
- TON (standard and gasless variants)
- TRON (standard and gasfree variants)
- Bitcoin, Solana

## 🔒 Security Considerations

- Treat seed phrases and private keys as highly sensitive; never log them
- Use trusted RPC endpoints; consider running your own nodes in production
- Always estimate costs before sending transactions
- Dispose managers when no longer needed to clear in-memory secrets

## 🛠️ Development

```bash
# Install deps
npm install

# Generate worklet bundle (also runs on postinstall)
npm run gen:bundle

# Generate schemas and HRPC docs
npm run gen:schema

# Build TypeScript declarations
npm run build:types

# Lint
npm run lint
# Fix lint issues
npm run lint:fix
```

## 🔗 Version & Compatibility

- Wallet dependencies are pinned to specific SHAs in `package.json`; keep your app's direct dependencies compatible when mixing.
- Node 18+ recommended. Ensure iOS/Android toolchains match `gen:bundle` targets when rebuilding bundles.

## 📜 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 📜 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Contributions are welcome! Please open a PR.

## 🆘 Support

For support, please open an issue in the repository.

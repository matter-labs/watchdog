# ZKsync OS Watchdog

[![GitHub license](https://img.shields.io/badge/license-MIT-blue)](https://github.com/matter-labs/zksync-wallet-vue/blob/master/LICENSE-MIT)

Service for submitting periodic on-chain transactions and exporting related metrics via a Prometheus exporter. Designed to monitor and ensure the health of ZKsync OS based chains, including during periods of low activity.

---

## Table of Contents
- [Background](#background)
- [Usage](#usage)
- [Configuration](#configuration)
- [Flows](#flows)
- [License](#license)

---

## Background
Maintaining a healthy chain is critical, including during periods of low activity. This watchdog performs periodic on-chain transactions to keep the chain active allowing to distinguish between genuine inactivity and outages.

## Usage

### Prerequisites
- Node.js (see `.nvmrc` for version)
- Yarn
- Docker (optional, for containerized deployment)

### Steps

Configure `.env` file with at least following options:

```env
WALLET_KEY=0xdeadbeef  # Hex private key, OR a GCP KMS resource name (see below)
CHAIN_RPC_URL=http://127.0.0.1:3052 # l2 json-rpc endpoint
PAYMASTER_ADDRESS=0x111C3E89Ce80e62EE88318C2804920D4c96f92bb  # if using paymaster for transactions
METRICS_PORT=8090  # Override to avoid collisions with zkstack server
CHAIN_L1_RPC_URL=http://127.0.0.1:8545
# Wanted flows
FLOW_TRANSFER_ENABLE=1
FLOW_DEPOSIT_ENABLE=1
FLOW_WITHDRAWAL_ENABLE=1
FLOW_WITHDRAWAL_FINALIZE_ENABLE=1
FLOW_WITHDRAWAL_INTERVAL=60000
FLOW_PRIVIDIUM_ENABLE=1
```

Install dependencies and start
```bash
yarn install
yarn run start
```

Or, to use Docker:
```bash
docker build -t zksync-os-watchdog .
docker run --env-file .env zksync-os-watchdog
```

## Configuration

All configuration is handled via environment variables (see `.env` for examples). Main options:

- `NODE_ENV`: `production` or `dev` (default: `dev`)
- `LOG_LEVEL`: Logging verbosity
- `CHAIN_RPC_URL`: L2 JSON-RPC endpoint
- `WALLET_KEY`: Watchdog wallet key — either a `0x`-prefixed hex private key **or** a GCP KMS resource name (see [GCP KMS Signing](#gcp-kms-signing) below)
- `PAYMASTER_ADDRESS`: (optional) Use paymaster for L2 transactions
- `METRICS_PORT`: Prometheus metrics port (default: `8080`)
- `CHAIN_L1_RPC_URL`: L1 JSON-RPC endpoint
- `L2_POLLING_INTERVAL`: L2 provider polling interval in ms (default: `100`)
- `L1_POLLING_INTERVAL`: L1 provider polling interval in ms (default: ethers.js default, currenly 4 sec)
- `L2_EXECUTION_TIMEOUT`: L2 transaction inclusion timeout in ms (default: 1 second). Behind an authenticated proxy one receipt poll costs 70–150 ms, so a 1 second budget fails on any single slow round trip; size it per environment.
- `L2_RPC_TIMEOUT`: Per-request timeout for the L2 provider in ms (default: 5 seconds). Ethers' own default is 300 seconds, far longer than any flow interval — a request that never receives a response keeps its caller blocked for five minutes instead of failing fast.
- `L1_RPC_TIMEOUT`: Per-request timeout for the L1 provider in ms (default: 5 seconds)
- `FLOW_CRASH_RESTART_INTERVAL`: How long to wait before restarting a flow after an unexpected error in ms (default: `10000`). The actual restart delay is `min(FLOW_CRASH_RESTART_INTERVAL, <flow interval>)` to avoid unnecessarily long waits for flows with large intervals (e.g. withdrawal).

### Flow-specific options
See below for detailed flow configuration.

## Flows

Each flow exports its status in the `watchdog_status` metric:
- `1`: Success
- `0.5`: Skipped due to gas conditions
- `0`: Failure

Failed runs may trigger retries, depending on configuration. Alerts should be set up to trigger if status is `0` for over 1–5 minutes.

### Transfer

Performs a 1 wei transaction on L2 (uses paymaster if configured).

Options:
- `FLOW_TRANSFER_ENABLE` -- set to `1` to enable
- `FLOW_TRANSFER_INTERVAL` -- interval in ms (default: 1 minute)
- `L2_BALANCE_TIMEOUT` -- timeout of the `balance` step in ms (default: 10 seconds)

### Deposit

Deposits 1 wei of base token from L1 to L2. Waits for execution on L2.

With `FLOW_DEPOSIT_L2_BALANCE_MIN` and `FLOW_DEPOSIT_L2_BALANCE_TARGET` set, the deposit also keeps the
watchdog's L2 wallet funded from its L1 wallet. When the L2 balance is below the minimum, the deposit carries
enough to bring it back to the target. It does this only when all of these hold:
- the chain's base token is ETH (the settings are ignored with an error log otherwise);
- the L2 balance could be read;
- the previous deposit has executed on L2 (its funds would not show in the L2 balance yet);
- the L1 wallet covers the amount plus the deposit fees.

Otherwise it deposits the usual 1 wei, so deposit monitoring keeps running.

This works on Prividium chains, whose L1 transaction filterer lets a wallet deposit to its own address.
Keep the L1 wallet funded for both sides.

Options:
- `FLOW_DEPOSIT_ENABLE` -- set to `1` to enable
- `FLOW_DEPOSIT_INTERVAL` -- interval in ms
- `FLOW_DEPOSIT_RETRY_INTERVAL` -- retry interval in ms (default to 5 minutes)
- `FLOW_DEPOSIT_RETRY_LIMIT` -- retry limit (default to 3)
- `FLOW_DEPOSIT_L2_TIMEOUT` -- timeout of l2 deposit confirmation in ms
- `FLOW_DEPOSIT_L1_GAS_PRICE_LIMIT_GWEI` -- gas price limit in gwei for l1 deposit transaction.
  If its exceeded in **estimation** the flow will skip
- `FLOW_DEPOSIT_L1_MIN_PRIORITY_FEE_GWEI` -- minimum L1 `maxPriorityFeePerGas` to use for
  watchdog deposit transactions (default: `0.001`)
- `FLOW_DEPOSIT_FEE_BUMP_PERCENT` -- percentage to increase both `maxFeePerGas` and
  `maxPriorityFeePerGas` when a deposit transaction is rejected as underpriced (default: `10`)
- `FLOW_DEPOSIT_L2_BALANCE_MIN` -- L2 balance in ETH below which the deposit tops the L2 wallet up
  (e.g. `0.5`; unset by default, which disables the top-up)
- `FLOW_DEPOSIT_L2_BALANCE_TARGET` -- L2 balance in ETH that a top-up brings the wallet back to
  (e.g. `1.5`; must be set together with the minimum and be at least as large)
- `MAX_LOGS_BLOCKS` -- max number of blocks in range of `eth_getLogs` request

### Deposit User

Observes onchain deposit transactions and performs deposit if none detected or if last failed.

Options:
- `FLOW_DEPOSIT_USER_INTERVAL` -- interval in ms (frequency of quaring latest deposit)
- `FLOW_DEPOSIT_USER_TX_TRIGGER_DELAY` -- max age of user transaction to consider. If exceeded
  watchdog will trigger deposit transaction from watchdog wallet
- `FLOW_DEPOSIT_L2_TIMEOUT`, `MAX_LOGS_BLOCKS`, `FLOW_DEPOSIT_RETRY_INTERVAL`,
  `FLOW_DEPOSIT_RETRY_LIMIT`, `FLOW_DEPOSIT_L1_GAS_PRICE_LIMIT_GWEI`,
  `FLOW_DEPOSIT_L1_MIN_PRIORITY_FEE_GWEI` shared with deposit flow

### Withdrawal

Withdraws 1 wei from L2 to L1 (does not finalize).

Options:
- `FLOW_WITHDRAWAL_ENABLE` -- set to `1` to enable
- `FLOW_WITHDRAWAL_INTERVAL` -- interval in ms
- `FLOW_WITHDRAWAL_RETRY_LIMIT` -- number of retries (defaults to 10)
- `FLOW_WITHDRAWAL_RETRY_INTERVAL` -- interval between retries in ms (defaults to 30sec)
- `MAX_LOGS_BLOCKS_L2` -- how many L2 blocks to search for the wallet's last withdrawal (`BridgeBurn` on the native token vault), used after a restart and by the finalize flow; defaults to 1000, capped at 10000, `0` turns it off

### Withdrawal Finalize

Simulates (via `eth_gasEstimate`) finalization of latest withdrawal for L1 validation.

Options:
- `FLOW_WITHDRAWAL_FINALIZE_ENABLE` -- set to `1` to enable
- `FLOW_WITHDRAWAL_FINALIZE_INTERVAL` -- interval in ms (defaults to 15 minutes)

### RPC Test

Perform a simple `eth_BlockNumber` request to check if the L2 RPC is available at all.

Options:
- `FLOW_RPC_TEST_ENABLE` -- set to `0` to disable (enabled by default)
- `FLOW_RPC_TEST_INTERVAL` -- interval in ms (defaults to 1000 ms = 1 second)
- `RPC_TEST_TIMEOUT` -- budget for the `eth_blockNumber` call in ms (defaults to 1000 ms = 1 second)

### Settlement

This flow is used to ensure timely L1 settlement.
Every second it evaluates the age of the oldest unsettled (also known as unexecuted on L1) L2 block.
This age is measured against the newest L1 block (that is, not local clock time or newest L2 block).
If it's older than `SETTLEMENT_DEADLINE` (15 minutes by default), the flow is considered failed.

Options:
- `FLOW_SETTLEMENT_ENABLE` -- set to `1` to enable 
- `SETTLEMENT_DEADLINE` -- acceptable settlement delay in ms (defaults to 1.5 hours)
- `FLOW_SETTLEMENT_INTERVAL` -- interval in ms (defaults to 1000 ms = 1 second)

### Prividium

Requests SIWE (Sign-In With Ethereum) messages from the Prividium permissions API and uses the obtained auth token for L2 RPC calls. This flow is only available for ZKOS mode chains. When enabled, all L2 RPC requests include the `Authorization: Bearer` header.

If you want a full test using prividium you have to change CHAIN_RPC_URL to Prividium API

Options:
- `FLOW_PRIVIDIUM_ENABLE` -- set to `1` to enable
- `FLOW_PRIVIDIUM_DOMAIN` -- Domain for the SIWE message (e.g., `user-panel.testnet-prividium.zksync.dev`)
- `FLOW_PRIVIDIUM_API_URL` -- Base URL of the Prividium permissions API (e.g., `https://permissions-api.testnet-prividium.zksync.dev`). The flow appends `/api/siwe-messages` and `/api/auth/login/crypto-native` automatically.
- `FLOW_PRIVIDIUM_INTERVAL` -- interval in ms (defaults to 1000 ms = 1 second)

#### Permissions:
Some flows require specific permissions to be granted to the watchdog address. Make sure to configure them for the flow to work:

**Deposit flow permissions:**

Contract: `Native Token Vault` (`0x0000000000000000000000000000000000010004`),
function permissions:
  * `BASE_TOKEN_ASSET_ID` - read
  * `L1_CHAIN_ID` - read
  * `WETH_TOKEN` - read
  * `originChainId` - read


**Withdrawal flow permissions:**

Contract: `Base Token` (`0x000000000000000000000000000000000000800A`),
function permissions:
  * `withdraw` - write

**Withdrawal finalization flow permissions:**

Contract: `Base Token` (`0x000000000000000000000000000000000000800A`),
event permissions:
* `Withdrawal`: topic1: `User Addr` topic2: `User Addr`

---

## GCP KMS Signing

Instead of providing a hex private key, you can set `WALLET_KEY` to a GCP Cloud KMS
CryptoKeyVersion resource name:

```env
WALLET_KEY=projects/my-project/locations/global/keyRings/my-ring/cryptoKeys/my-key/cryptoKeyVersions/1
```

Requirements:
- The KMS key **must** use the `EC_SIGN_SECP256K1_SHA256` algorithm (the secp256k1 curve used by Ethereum).
- Authentication uses [Application Default Credentials (ADC)](https://cloud.google.com/docs/authentication/application-default-credentials). In GKE this is typically provided via Workload Identity Federation — no explicit service account key file is needed.
- The service account must have the `roles/cloudkms.signerVerifier` role (or equivalent permissions: `cloudkms.cryptoKeyVersions.useToSign` and `cloudkms.cryptoKeyVersions.viewPublicKey`).

The watchdog auto-detects the format: if `WALLET_KEY` starts with `projects/`, GCP KMS signing is used; otherwise it is treated as a hex private key.

---

## License

This project is licensed under the terms of the MIT License. See the [LICENSE](LICENSE) file for details.

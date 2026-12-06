# Campus Equipment Rental Escrow

Decentralized equipment rental and escrow platform built with Solidity `^0.8.20`, Foundry (`forge` + `anvil`), Ethers.js v6, MetaMask, and Pinata IPFS.

## Group Members & Contributions

> Replace the placeholder names and IDs below with your group's details before final submission.

| Member | Student ID | Role & Contribution |
|---|---|---|
| Member 1 | `TBD` | Smart Contract Engineer: `CampusEquipmentEscrow.sol` registry, role isolation, exact-payment escrow, state machine, 2% protocol fee math, dispute arbitration, pull-payment `claimFunds()`, view getters, events, and Foundry test suite. |
| Member 2 | `TBD` | Frontend & IPFS Developer: Role-based dashboard, Split Receipt breakdown, side-by-side condition/return/dispute photo viewer, Tug-of-War deposit arbitration slider, Pinata `ipfsHelper.js` upload pipeline, and client-side filtering/sorting. |
| Member 3 | `TBD` | Web3 & Event Integrator: MetaMask auto-detection (`accountsChanged` / `chainChanged`), Ethers.js v6 read/write wiring, custom error decoding, live WebSocket event synchronization across two browser windows, and integration testing. |

## Architecture

- **On-Chain Settlement (`src/CampusEquipmentEscrow.sol`)**: Single source of truth for user registration, listings, isolated escrow bookings, strict deadline and exact-payment guards, 2% protocol fee calculation, dispute arbitration, and pull-payment withdrawals (`withdrawableBalances` + `claimFunds()`).
- **Off-Chain Storage (`frontend/ipfsHelper.js`)**: Two-step Pinata IPFS pipeline (`pinFileToIPFS` + `pinJSONToIPFS`) pins avatars, equipment photos/metadata, return proofs, and dispute evidence off-chain so only Content Identifiers (CIDs) are stored on-chain. Includes an optional Local Dev IPFS toggle served by `server.mjs` for offline testing without a Pinata key.
- **Gas-Optimized Reads & Live Sync (`frontend/app.js`)**: Fetches listings and bookings through read-only `view` getters and executes availability filtering and rental fee sorting client-side (0 gas). Subscribes to contract events over Anvil WebSocket (`ws://127.0.0.1:8545`) so two browser windows stay synchronized without manual reloads.

## Prerequisites

- [Foundry](https://book.getfoundry.sh/) (`forge`, `anvil`, `cast`)
- Node.js 18+ and `pnpm`
- MetaMask browser extension
- A [Pinata](https://app.pinata.cloud/) API JWT (optional for local offline dev mode; required for live Pinata IPFS pinning)

## Quick Start

### 1. Install dependencies & run smart contract tests

```bash
pnpm install
forge test -vv --gas-report
```

### 2. Start local Anvil node (Terminal 1)

```bash
anvil --host 127.0.0.1 --port 8545 --chain-id 31337
```

Keep this terminal open. Note the default funded test accounts printed by Anvil:
- **Account #0 (`0xf39F...2266`)**: Coordinator / Admin (contract deployer)
- **Account #1 (`0x7099...79C8`)**: Owner test wallet
- **Account #2 (`0x3C44...93BC`)**: Borrower test wallet

### 3. Deploy the smart contract & sync frontend ABI/address (Terminal 2)

```bash
pnpm run deploy:local
```

This runs `forge script script/Deploy.s.sol:DeployCampusEquipmentEscrow --rpc-url http://127.0.0.1:8545 --broadcast` using Anvil Account #0 and writes the deployed address and ABI to `frontend/contractConfig.js`.

### 4. Start the frontend server (Terminal 2)

```bash
pnpm run serve
```

Open `http://127.0.0.1:5173` in your browser.

### 5. Optional: Seed studio demo gear & avatars

Ready-to-upload Apple-style studio equipment photos (`cinema-camera-before.png`, `cinema-camera-return.png`, `cinema-camera-dispute.png`, `projector-4k.png`, `wireless-mic-kit.png`, `carbon-tripod.png`, and club emblems) live in `demo-assets/`. To populate the local Anvil instance with 2 registered clubs and 4 listings automatically:

```bash
pnpm run seed:demo
```

## MetaMask Local Network Setup

1. Open MetaMask and click **Add network** -> **Add a network manually**.
2. Enter:
   - **Network Name**: `Anvil Local`
   - **RPC URL**: `http://127.0.0.1:8545`
   - **Chain ID**: `31337`
   - **Currency Symbol**: `ETH`
3. Import at least 3 Anvil private keys (Account #0 as Coordinator, Account #1 as Owner, Account #2 as Borrower).
4. For the side-by-side live event sync demo, open `http://127.0.0.1:5173` in two browser profiles connected to different MetaMask accounts (for example, Owner in Profile 1 and Borrower in Profile 2).

## Pinata IPFS & Environment Setup

Copy `.env.example` to `.env` if overriding RPC or deployment defaults (never commit `.env` or real Pinata secrets):

```bash
cp .env.example .env
```

In the web app:
1. Click **Storage · Local dev** (or **Storage · Pinata**) in the top bar.
2. Select **Pinata**, paste your Pinata JWT, and save. The JWT stays only in `sessionStorage` for the current tab and is never written to source files.
3. For offline testing without a Pinata account, select **Local development** to store content-addressed files in `.local-ipfs/` via `server.mjs`.

## Testing Deadline Expiry & Non-Return Disputes Locally

Anvil lets you fast-forward `block.timestamp` during demos without waiting:

```bash
cast rpc evm_increaseTime 600 --rpc-url http://127.0.0.1:8545
cast rpc evm_mine --rpc-url http://127.0.0.1:8545
```

## Contract Verification Summary

- Exact payment enforcement (`msg.value == rentalFee + deposit`)
- Coordinator role isolation (cannot register, list, or book)
- 2% protocol fee math verified against the spec reference example (`0.02 ETH` rent + `0.08 ETH` deposit -> `0.0004 ETH` Coordinator, `0.0196 ETH` Owner, `0.08 ETH` Borrower)
- Non-return dispute enforces `ownerDepositAward == deposit` and keeps the listing `Unavailable`
- Pull-payment `claimFunds()` follows Checks-Effects-Interactions and passes reentrancy attack testing

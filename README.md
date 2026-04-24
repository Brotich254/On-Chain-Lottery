# LuckyChain — On-Chain Lottery

Solidity + Chainlink VRF + React + ethers.js.

## Stack
- Smart Contract: Solidity 0.8.20, Chainlink VRF v2, OpenZeppelin
- Frontend: React, Vite, Tailwind, ethers.js v6
- Local testing: MockVRFCoordinator (no Chainlink needed locally)

## How It Works
1. Players buy tickets with ETH (0.01 ETH each, multiple tickets = better odds)
2. Owner calls `pickWinner()` → requests randomness from Chainlink VRF
3. Chainlink VRF callback selects winner from the players array
4. Winner receives 90% of the pot; 10% goes to the owner
5. Lottery resets automatically for the next round

## Setup

### 1. Contracts (local)
```bash
cd contracts
npm install
npx hardhat node                              # Start local blockchain
npx hardhat run scripts/deploy.js --network localhost
# Deploys Lottery + MockVRFCoordinator, saves ABIs to frontend/src/contracts/
```

### 2. Frontend
```bash
cd frontend
npm install
npm run dev
```

### 3. MetaMask
- Add network: RPC `http://127.0.0.1:8545`, Chain ID `31337`
- Import test accounts from `hardhat node` output

### Local Testing Flow
1. Connect wallet → Buy tickets from multiple accounts
2. Go to Admin → Click "Pick Winner (Request VRF)"
3. Click "Fulfill VRF (Local Dev Only)" to simulate Chainlink callback
4. Winner is selected and paid out automatically

## Deploy to Sepolia
```bash
cd contracts
cp .env.example .env
# Fill in SEPOLIA_RPC_URL, PRIVATE_KEY, VRF_COORDINATOR, KEY_HASH, SUBSCRIPTION_ID
# Create a Chainlink VRF subscription at https://vrf.chain.link
# Fund it with LINK and add your contract as a consumer
npx hardhat run scripts/deploy.js --network sepolia
```

## Contract Features
- Provably fair randomness via Chainlink VRF v2
- Multiple tickets per player (proportional odds)
- Emergency refund function
- Full round history on-chain
- ReentrancyGuard + CEI pattern
# On-Chain-Lottery

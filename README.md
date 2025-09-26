# CDP Core Vue.js Demo

A Vue.js application demonstrating Coinbase Developer Platform (CDP) Embedded Wallets SDK integration.

## Features

- **Authentication**: Email/OTP sign-in flow
- **Embedded Wallet**: CDP Core integrated wallet
- **Message Signing**: Sign random messages with cryptographic proof
- **Chain Switching**: Toggle between Base Mainnet and Base Sepolia
- **EIP1193 Provider**: Standard Ethereum provider interface

## Setup

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Environment variables**
   Update projectID in .env
   ```
   VITE_CDP_PROJECT_ID=your_cdp_project_id
   ```
   You can get a projectID by signing up on https://portal.cdp.coinbase.com 

3. **Run development server**
   ```bash
   npm run dev
   ```

## Usage

1. Enter your email address
2. Verify with the OTP sent to your email
3. Once authenticated, the app will:
   - Initialize an embedded wallet
   - Sign a random message
   - Display current network (Base Mainnet/Sepolia)
   - Allow chain switching

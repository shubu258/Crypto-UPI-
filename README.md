# Crypto UPI
   
Crypto UPI Exchange is a decentralized payment gateway that enables users to purchase cryptocurrency using UPI (Unified Payments Interface) payments. The project provides a seamless bridge between traditional payment systems and blockchain networks.

## Project Overview

Crypto UPI Exchange consists of three main components:

1. **Client** - Next.js frontend application
2. **Contracts** - Solidity smart contracts
3. **Relayer** - Backend service handling UPI payments and blockchain interactions

## Architecture

### Frontend (client/)
- Built with Next.js 13+ using the App Router
- Real-time price feeds for ETH/USD and USD/INR
- QR code generation for UPI payments
- Wallet integration using ConnectKit
- Responsive UI with Tailwind CSS

### Smart Contracts (contracts/)
- Core components:
  - `Relayer.sol` - Handles cross-chain token swaps
  - `TicketNFT.sol` - NFT contract for payment verification
  - `TreasuryHook.sol` - Uniswap v4 Hook for treasury management
  - `PricingOracle.sol` - Price feed oracle using Pyth Network

### Relayer Backend (relayer/)
- Node.js/Express server
- Prisma for database management
- Real-time price updates using Hermes Client
- UPI payment processing and verification
- Blockchain transaction management

## Features

- Purchase ETH or USDC using UPI payments
- Real-time price tracking and updates
- Automated payment verification
- Quote-based swaps using Pyth Oracle
- Multi-chain support
- Transaction status monitoring
- NFT-based payment verification
- Slippage protection

## Getting Started

### Prerequisites
- Node.js 16+
- Bun or pnpm package manager
- Foundry for smart contract development

### Installation

1. Clone the repository:
```sh
git clone https://github.com/yourusername/unipay.git
cd unipay
```

2. Install dependencies:
```sh
# Install client dependencies
cd client
bun install

# Install relayer dependencies
cd ../relayer
pnpm install

# Install contract dependencies
cd ../contracts
forge install
```

3. Environment Setup:
```sh
# Client
cp client/.env.example client/.env.local

# Relayer
cp relayer/.env.example relayer/.env

# Contracts
cp contracts/.env.example contracts/.env
```

### Running the Project

1. Start the frontend:
```sh
cd client
bun dev
```

2. Start the relayer:
```sh
cd relayer
pnpm dev
```

3. Deploy contracts:
```sh
cd contracts
make deploy-relayer-testnet
```

## Testing

```sh
# Run contract tests
cd contracts
forge test

# Run relayer tests
cd relayer
pnpm test

# Run frontend tests
cd client
bun test
```

## Deployment

The project can be deployed to:
- Frontend: Vercel
- Relayer: Any Node.js hosting service
- Contracts: Various EVM chains (Base, Ethereum, UniChain)

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
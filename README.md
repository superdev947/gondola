# Gondola

A decentralized finance (DeFi) application built with React and Web3 technologies, enabling users to swap tokens, provide liquidity, and participate in staking pools.

## Features

- Token Swapping
- Liquidity Provision
- Staking Pools
- Airdrop Claims
- Multi-language Support (English, Chinese)
- Dark/Light Theme Support
- Web3 Wallet Integration
- Customizable Transaction Settings (Gas, Slippage, Deadline)

## Tech Stack

- React
- TypeScript
- Web3.js
- SCSS for styling
- Cypress for testing

## Getting Started

### Prerequisites

- Node.js (latest LTS version)
- npm or yarn
- A Web3 wallet (e.g., MetaMask)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/superdev947/gondola.git
cd gondola
```

2. Install dependencies:
```bash
npm install
# or
yarn install
```

3. Start the development server:
```bash
npm start
# or
yarn start
```

The application will be available at `http://localhost:3000`

## Testing

Run the Cypress test suite:

```bash
npm run cypress:open
# or
yarn cypress:open
```

## Project Structure

- `/src` - Source code
  - `/components` - React components
  - `/connectors` - Web3 connection handlers
  - `/constants` - Configuration and constants
  - `/hooks` - Custom React hooks
  - `/providers` - Context providers
  - `/state` - Application state management
  - `/utils` - Utility functions

## Internationalization

The application supports multiple languages. Locale files are located in:
- `/public/locales/en.json` - English
- `/public/locales/zh-CN.json` - Chinese (Simplified)

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request
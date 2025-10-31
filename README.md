# Solana Escrow Program

A decentralized escrow smart contract built on Solana using the Anchor framework. This program enables trustless token swaps between two parties through an escrow mechanism.



## Overview

The Solana Escrow program facilitates atomic token swaps where:
- A **maker** can deposit tokens (mint A) and specify the amount they want to receive (mint B)
- A **taker** can accept the escrow by providing the required tokens (mint B) to receive the deposited tokens (mint A)
- The **maker** can refund their deposited tokens if no one accepts the escrow

## Features

- ✅ Trustless token swaps between two parties
- ✅ Maker-initiated escrow with customizable deposit and receive amounts
- ✅ Atomic exchange execution (all-or-nothing)
- ✅ Refund capability for makers
- ✅ Program Derived Address (PDA) based escrow accounts
- ✅ Full test coverage

## Program Instructions

### 1. `make` - Create an Escrow

Creates a new escrow where the maker deposits tokens of mint A and specifies how many tokens of mint B they want to receive.

**Parameters:**
- `seed: u64` - Unique seed for the escrow PDA
- `deposit: u64` - Amount of mint A tokens to deposit
- `receive: u64` - Amount of mint B tokens the maker wants to receive

**Accounts:**
- `maker` - The account creating the escrow
- `mint_a` - The token mint being deposited
- `mint_b` - The token mint the maker wants to receive
- `maker_ata_a` - Maker's associated token account for mint A
- `escrow` - The escrow PDA account
- `vault` - The token account holding the deposited tokens

### 2. `take` - Accept an Escrow

Allows a taker to accept an existing escrow by providing the required amount of mint B tokens to receive mint A tokens.

**Accounts:**
- `taker` - The account accepting the escrow
- `maker` - The original escrow creator
- `mint_a` - The token mint deposited by maker
- `mint_b` - The token mint provided by taker
- `taker_ata_a` - Taker's associated token account for mint A
- `taker_ata_b` - Taker's associated token account for mint B
- `maker_ata_b` - Maker's associated token account for mint B
- `escrow` - The escrow PDA account
- `vault` - The token account holding the deposited tokens

### 3. `refund` - Refund an Escrow

Allows the maker to refund their deposited tokens and close the escrow.

**Accounts:**
- `maker` - The escrow creator
- `mint_a` - The token mint that was deposited
- `maker_ata_a` - Maker's associated token account for mint A
- `escrow` - The escrow PDA account
- `vault` - The token account holding the deposited tokens

## Project Structure

```
solana-escrow/
├── programs/
│   └── solana-escrow/
│       └── src/
│           ├── lib.rs                 # Main program entry point
│           ├── instructions/
│           │   ├── make.rs            # Make instruction implementation
│           │   ├── take.rs            # Take instruction implementation
│           │   ├── refund.rs          # Refund instruction implementation
│           │   └── mod.rs             # Instructions module
│           └── state/
│               └── mod.rs             # Escrow state definition
├── tests/
│   └── solana-escrow.ts               # Test suite
├── Anchor.toml                        # Anchor configuration
└── Cargo.toml                         # Rust workspace configuration
```

## Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (latest stable version)
- [Solana CLI](https://docs.solana.com/cli/install-solana-cli-tools) (v1.18+)
- [Anchor Framework](https://www.anchor-lang.com/docs/installation) (v0.32.0)
- [Node.js](https://nodejs.org/) and [Yarn](https://yarnpkg.com/)

## Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/meowyx/solana-escrow.git
   cd solana-escrow
   ```

2. **Install dependencies:**
   ```bash
   yarn install
   ```

3. **Build the program:**
   ```bash
   anchor build
   ```

4. **Run tests:**
   ```bash
    surfpool start
    anchor test --skip-local-validator
   ```




### Using Surfpool (Optional)

This repository includes [Surfpool](https://surfpool.run) runbooks for deployment automation.

1. **Install Surfpool:**
   ```bash
   # macOS (Homebrew)
   brew install txtx/taps/surfpool
   ```

2. **Start Surfnet with auto-deployment:**
   ```bash
   surfpool start --watch
   ```

3. **Execute deployment runbook:**
   ```bash
   surfpool run deployment
   ```

## Testing

The test suite (`tests/solana-escrow.ts`) includes comprehensive tests for:

- **Make and Refund flow:** Creates an escrow, verifies deposit, and tests refund functionality
- **Make and Take flow:** Creates an escrow, accepts it as a taker, and verifies token exchange





## Technology Stack

- **Rust** - Core program language
- **Anchor Framework** (v0.32.0) - Solana development framework
- **TypeScript** - Test suite and client interactions
- **SPL Token Program** - Token operations
- **Solana Web3.js** - Blockchain interactions

## Security Considerations

- Always verify the program ID before interacting with the program
- Ensure escrow accounts are properly closed after transactions
- Validate token amounts and mint addresses in your client applications
- Review the program logic before deploying to mainnet

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License.

## Links

- **Repository:** https://github.com/meowyx/solana-escrow
- **Anchor Documentation:** https://www.anchor-lang.com/
- **Solana Documentation:** https://docs.solana.com/

## Acknowledgments

Built with [Anchor](https://www.anchor-lang.com/) framework for Solana blockchain development.


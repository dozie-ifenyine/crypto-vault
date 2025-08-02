# CryptoVault Pro 🏦

## Next-Generation Collateral Lending Ecosystem on Stacks

[![Clarity](https://img.shields.io/badge/Clarity-2.1-blue.svg)](https://clarity-lang.org/)
[![Stacks](https://img.shields.io/badge/Stacks-Blockchain-orange.svg)](https://stacks.co/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 🚀 Overview

CryptoVault Pro is an enterprise-grade cryptocurrency lending protocol built on the Stacks blockchain. It provides institutional-quality lending infrastructure that enables users to unlock liquidity from their digital assets through overcollateralized loans while preserving long-term investment strategies.

### Key Features

- **🔒 Overcollateralized Lending**: Secure loan origination with 150% minimum collateral ratio
- **⚡ Autonomous Liquidation Engine**: Intelligent monitoring with 120% liquidation threshold
- **📊 Multi-Asset Support**: Currently supports BTC and STX collateral
- **🛡️ Battle-Tested Security**: Comprehensive validation and error handling
- **📈 Real-Time Analytics**: Platform metrics and portfolio management
- **🎯 Precision Math**: Block-based compound interest calculations
- **🔄 Dynamic Risk Management**: Adjustable parameters for market volatility

## 🏗️ Architecture

### Core Components

1. **Protocol State Management**
   - Platform initialization and operational status
   - Dynamic risk parameters with real-time adjustment
   - Comprehensive analytics and performance metrics

2. **Intelligent Calculation Engine**
   - Advanced collateral-to-loan ratio calculator
   - Compound interest calculator with block-based precision
   - Automated liquidation trigger detection

3. **Security & Validation Layer**
   - Multi-layer validation for all operations
   - Oracle price feed integrity validation
   - Comprehensive loan ID and asset validation

4. **Analytics & Data Access Layer**
   - Real-time platform metrics
   - User portfolio aggregation
   - Comprehensive loan data retrieval

## 🔧 Installation & Setup

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) - Stacks development environment
- [Node.js](https://nodejs.org/) v16+ - For testing and development tools
- [Git](https://git-scm.com/) - Version control

### Quick Start

1. **Clone the repository**

   ```bash
   git clone https://github.com/dozie-ifenyine/crypto-vault.git
   cd crypto-vault
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Run contract validation**

   ```bash
   clarinet check
   ```

4. **Execute test suite**

   ```bash
   npm test
   ```

## 📋 Contract Interface

### Public Functions

#### Platform Management

```clarity
(initialize-platform)
```

Initialize the lending platform (owner-only).

#### Collateral & Loan Operations

```clarity
(deposit-collateral (amount uint))
```

Deposit collateral to the platform.

```clarity
(request-loan (collateral uint) (loan-amount uint))
```

Request a loan against deposited collateral.

```clarity
(repay-loan (loan-id uint) (amount uint))
```

Repay an active loan and release collateral.

#### Governance Functions

```clarity
(update-collateral-ratio (new-ratio uint))
```

Adjust minimum collateral ratio (owner-only).

```clarity
(update-liquidation-threshold (new-threshold uint))
```

Update liquidation threshold (owner-only).

```clarity
(update-price-feed (asset (string-ascii 3)) (new-price uint))
```

Update oracle price feeds (owner-only).

### Read-Only Functions

```clarity
(get-loan-details (loan-id uint))
(get-user-loans (user principal))
(get-platform-stats)
(get-valid-assets)
```

## 🔍 Usage Examples

### Basic Loan Flow

1. **Initialize Platform** (Owner only)

   ```clarity
   (contract-call? .crypto-vault initialize-platform)
   ```

2. **Set Price Feed** (Owner only)

   ```clarity
   (contract-call? .crypto-vault update-price-feed "BTC" u5000000) ;; $50,000
   ```

3. **Deposit Collateral**

   ```clarity
   (contract-call? .crypto-vault deposit-collateral u100000000) ;; 1 BTC
   ```

4. **Request Loan**

   ```clarity
   (contract-call? .crypto-vault request-loan u100000000 u3000000) ;; 1 BTC collateral, $30,000 loan
   ```

5. **Repay Loan**

   ```clarity
   (contract-call? .crypto-vault repay-loan u1 u3150000) ;; Loan ID 1, $31,500 (with interest)
   ```

## 🧪 Testing

The project includes comprehensive test coverage using Vitest and Clarinet testing framework.

### Running Tests

```bash
# Run all tests
npm test

# Run contract validation
clarinet check

# Run specific test file
npm test -- crypto-vault.test.ts
```

### Test Coverage

- ✅ Platform initialization
- ✅ Collateral deposit and validation
- ✅ Loan origination and validation
- ✅ Interest calculation accuracy
- ✅ Liquidation trigger conditions
- ✅ Governance function access control
- ✅ Error handling and edge cases

## 📊 Protocol Parameters

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| Minimum Collateral Ratio | 150% | Required overcollateralization |
| Liquidation Threshold | 120% | Automatic liquidation trigger |
| Platform Fee Rate | 1% | Protocol revenue fee |
| Interest Rate | 5% | Annual interest rate |
| Supported Assets | BTC, STX | Collateral asset types |

## 🔐 Security Considerations

### Smart Contract Security

- **Access Control**: Owner-only functions for critical operations
- **Input Validation**: Comprehensive parameter validation
- **Integer Overflow Protection**: Safe arithmetic operations
- **Oracle Manipulation Protection**: Price feed sanity checks
- **Reentrancy Protection**: Atomic state updates

### Risk Management

- **Overcollateralization**: 150% minimum ratio prevents undercollateralized loans
- **Liquidation Engine**: Automated protection against market volatility
- **Price Oracle**: Multi-source validation for accurate pricing
- **Emergency Controls**: Owner functions for protocol adjustments

## 🛣️ Roadmap

### Phase 1 - Foundation ✅

- Core lending protocol
- Basic liquidation engine
- Multi-asset collateral support

### Phase 2 - Enhancement 🚧

- Cross-chain compatibility
- Advanced interest rate models
- Governance token integration

### Phase 3 - Scale 📋

- Institutional features
- High-frequency trading support
- ML-powered risk assessment

## 🤝 Contributing

We welcome contributions from the community! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details.

### Development Workflow

1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure all tests pass
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

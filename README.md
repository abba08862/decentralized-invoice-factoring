# Decentralized Invoice Factoring Platform

A blockchain-based smart contract system for decentralized factoring and invoice financing, built on the Stacks blockchain using Clarity.

## Overview

This platform enables businesses to sell their unpaid invoices to investors at a discount, providing immediate cash flow while offering investors an opportunity to earn returns. The system handles the entire factoring lifecycle from invoice verification to payment collection.

## Core Features

### 🧾 Invoice Management
- **Invoice Registration**: Secure on-chain registration of invoices with metadata
- **Verification System**: Multi-step verification process to ensure invoice authenticity
- **Status Tracking**: Real-time tracking of invoice states throughout the lifecycle

### 💰 Funding & Credit Assessment
- **Credit Scoring**: Algorithmic assessment of debtor creditworthiness
- **Risk-Based Pricing**: Dynamic discount rates based on risk assessment
- **Funding Pool**: Decentralized pool of investors providing liquidity

### 🔄 Payment Processing
- **Collection Tracking**: Automated monitoring of payment due dates
- **Settlement Processing**: Secure distribution of payments to appropriate parties
- **Late Payment Handling**: Automated escalation for overdue payments

### ⚖️ Dispute Resolution
- **Dispute Mechanism**: On-chain dispute raising and tracking
- **Resolution Process**: Structured workflow for dispute resolution
- **Penalty System**: Automated penalties for fraudulent or disputed invoices

## Smart Contract Architecture

### Data Structures

- **Invoices**: Comprehensive invoice data with verification status
- **Credit Profiles**: Debtor credit history and scoring
- **Funding Records**: Investment tracking and returns calculation
- **Dispute Cases**: Dispute management and resolution tracking

### Key Functions

- `register-invoice`: Submit new invoices for factoring
- `verify-invoice`: Verify invoice authenticity and validity
- `assess-credit`: Evaluate debtor creditworthiness
- `fund-invoice`: Provide funding for verified invoices
- `process-payment`: Handle payment collection and distribution
- `raise-dispute`: Initiate dispute resolution process
- `resolve-dispute`: Complete dispute resolution with outcomes

## Technology Stack

- **Blockchain**: Stacks (Bitcoin Layer 2)
- **Smart Contracts**: Clarity
- **Development**: Clarinet
- **Testing**: Vitest + Clarinet SDK
- **Language**: TypeScript for tests

## Getting Started

### Prerequisites

- [Clarinet](https://docs.hiro.so/clarinet) - Clarity smart contract development tool
- [Node.js](https://nodejs.org/) - For running tests
- [Git](https://git-scm.com/) - Version control

### Installation

1. Clone the repository:
```bash
git clone https://github.com/abba08862/decentralized-invoice-factoring.git
cd decentralized-invoice-factoring
```

2. Install dependencies:
```bash
npm install
```

3. Run syntax check:
```bash
clarinet check
```

4. Run tests:
```bash
npm test
```

### Development

#### Adding New Contracts

```bash
clarinet contract new <contract-name>
```

#### Running Tests

```bash
# Run all tests
npm test

# Check contract syntax
npm run check
```

## Contract Details

### Invoice Lifecycle

1. **Registration**: Business submits invoice with debtor details
2. **Verification**: System validates invoice authenticity
3. **Credit Assessment**: Evaluate debtor's creditworthiness
4. **Funding**: Investors provide advance payment at discount
5. **Collection**: Monitor and process payments from debtors
6. **Settlement**: Distribute payments to investors and business

### Risk Management

- Credit scoring algorithm based on payment history
- Dynamic discount rates reflecting risk levels
- Dispute resolution mechanism for problematic invoices
- Penalty system to discourage fraudulent submissions

## Security Considerations

- **Access Controls**: Function-level permissions and validation
- **Data Integrity**: Immutable audit trail for all transactions
- **Error Handling**: Comprehensive error codes and recovery mechanisms
- **Input Validation**: Strict validation of all user inputs

## Testing

Comprehensive test suite covering:
- Invoice registration and verification flows
- Credit assessment scenarios
- Funding and payment processing
- Dispute resolution mechanisms
- Edge cases and error conditions

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Run the test suite
6. Submit a pull request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For questions or support, please open an issue in the GitHub repository.

---

**Note**: This is a demonstration project for educational purposes. Always conduct thorough security audits before deploying smart contracts to production environments.

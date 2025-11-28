#  Contract address
0xEbf15a0Ce30A2e9247401683631B0ceb80C040be


https://coston2-explorer.flare.network/address/0xEbf15a0Ce30A2e9247401683631B0ceb80C040be
<img width="1919" height="945" alt="image" src="https://github.com/user-attachments/assets/e02130d8-95f6-4d80-bd19-7136ef4a104e" />



# 🏛️ Decentralized Inheritance Vault

> A secure, trustless mechanism for digital asset inheritance on the Ethereum Virtual Machine (EVM).

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Solidity](https://img.shields.io/badge/Solidity-%5E0.8.0-363636?logo=solidity)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Wagmi](https://img.shields.io/badge/Wagmi-2.x-grey)

## 📖 Overview

The **Decentralized Inheritance Vault** solves the critical issue of digital asset succession. Traditional wills are slow, expensive, and rely on human intermediaries. This project utilizes Smart Contracts to allow users to create "Digital Wills" that automatically lock funds and allow designated beneficiaries to claim them based on pre-defined logic.

This repository contains the **Next.js Frontend integration** interacting with a deployed Solidity smart contract.

## ✨ Key Features

- **Trustless Creation:** Users can deposit ETH and designate a beneficiary wallet address instantly.
- **Immutable Record:** Once a will is created on-chain, the logic cannot be altered by third parties.
- **Direct Claiming:** Beneficiaries can claim their inheritance directly through the dApp without requiring legal approval.
- **Real-time Analytics:** View total contract value (TVL) and personal will statistics.

---

## 🛠 Technical Architecture

### Smart Contract Integration

The application interacts with a deployed contract at `0xEbf15a0Ce30A2e9247401683631B0ceb80C040be`.

**Core Functions:**

1.  `createWill(address _recipient)`: Accepts ETH (`msg.value`) and maps it to the recipient.
2.  `claimWill(address _owner, uint256 _index)`: Allows the beneficiary to unlock funds.
3.  `getContractBalance()`: Monitors the vault's solvency.

### Frontend Stack

- **Framework:** Next.js (App Router)
- **Blockchain Hooks:** `wagmi` (React Hooks for Ethereum)
- **Utilities:** `viem` (TypeScript Interface for Ethereum)
- **Styling:** Tailwind CSS

---

## 🚀 Getting Started

### Prerequisites

- Node.js (v18+)
- A Web3 Wallet (Metamask, Rainbow, etc.)

### Installation

1.  **Clone the repository:**

    ```bash
    git clone [https://github.com/your-username/inheritance-vault.git](https://github.com/your-username/inheritance-vault.git)
    cd inheritance-vault
    ```

2.  **Install dependencies:**

    ```bash
    npm install
    # or
    yarn install
    ```

3.  **Configure Environment:**
    Ensure your `wagmi` config is set up for the chain where the contract is deployed.

4.  **Run Development Server:**
    ```bash
    npm run dev
    ```

---

## 📱 Usage Guide

### 1. Connecting

Click the wallet connect button (handled by your Web3Provider) to authenticate. The interface is gated and will not show data until a wallet is connected.

### 2. Creating a Will (Depositor)

1.  Navigate to the **Create New Will** section.
2.  Enter the **Beneficiary Address** (Who gets the funds?).
3.  Enter the **Amount** in ETH.
4.  Confirm the transaction in your wallet. The funds are now locked in the smart contract.

### 3. Claiming Funds (Beneficiary)

1.  Navigate to the **Claim Inheritance** section.
2.  Enter the **Estate Owner Address** (The address of the person who left you the money).
3.  Enter the **Will Index** (Usually `0` if it is their first will).
4.  Click **Execute Claim**. The smart contract verifies your address matches the designated recipient and transfers funds.

---

## ⚠️ Disclaimer

This project is for educational and demonstration purposes. Please audit all smart contracts and frontend code before using real assets on mainnet. The authors are not responsible for funds lost due to improper usage or contract vulnerabilities.

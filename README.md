# ⚡️ Flare FAssets Settings Reader

A simple, beginner-friendly Solidity smart contract designed to interact with the **Flare Network**. This contract demonstrates how to fetch live operational parameters (settings) for **FAssets** (specifically FXRP) directly from the blockchain.

![Solidity](https://img.shields.io/badge/Solidity-%5E0.8.25-363636?style=for-the-badge&logo=solidity)
![Network](https://img.shields.io/badge/Network-Flare_Coston2-E2215A?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

## 📖 Project Description

The **FAssets** system on the Flare Network allows tokens from other blockchains (like XRP, BTC, or DOGE) to be used in smart contracts. This system has specific rules and settings that determine how assets are handled.

This project is a **"Reader Contract"**. It doesn't move money or change data; instead, it acts like a pair of binoculars. It looks up the official Flare Contract Registry, finds the manager for FXRP, and reads the current rules regarding "Lot Sizes" and "Decimals."

It is perfect for beginners learning how to:
1.  Interact with existing protocols (Inter-contract communication).
2.  Read data from the Flare Network's official contracts.
3.  Understand FAsset operational parameters.

---

## 🛠 What it does

When you call the `getLotSize()` function, the contract performs a 3-step lookup chain automatically:

1.  **Connects to the Registry:** It contacts the `ContractRegistry` to find the current address of the Asset Manager.
2.  **Locates the Manager:** It specifically looks for the `AssetManagerFXRP` (The manager handling XRP on Flare).
3.  **Fetches Data:** It retrieves two specific settings:
    * **`lotSizeAMG`**: The minimum bundle size required to mint or redeem the asset.
    * **`assetDecimals`**: The mathematical precision used for the asset (similar to how cents are the decimals of a dollar).

---

## ✨ Features

* **Zero-Config Deployment:** No input arguments are needed to deploy the contract.
* **Live Data:** Fetches real-time configuration from the Flare Coston2 testnet.
* **Gas Efficient:** Uses `view` functions, meaning reading the data is free after deployment (if called externally).
* **Inter-Contract Communication:** Demonstrates how to import and use Interfaces (`IAssetManager`) to talk to other contracts.

---

## 🚀 Smart Contract Code

```solidity
//paste your code

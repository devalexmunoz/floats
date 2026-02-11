# Floats 🛟

**The Social Liquidity Layer for Real-World Spending.**

> _Built for the **Flow Consumer DeFi Challenge** (PL Genesis Hackathon)._

## ⚡️ Executive Summary

**Floats** is the community growth engine for local business.

We use DeFi to replace ad spend with social liquidity. This allows communities to fund local businesses in real-time without the limits of traditional banking. By making the blockchain invisible, we bring the efficiency of **programmable money** to everyday local commerce.

## 🔴 The Problem

Global chains use massive budgets and proprietary apps to drive traffic at scale. Local businesses rely on authentic community connection, but lack the digital infrastructure to convert that support into measurable foot traffic.

Because they cannot operationalize their community, local shops are forced to "rent attention" on global ad platforms. This is a massive inefficiency: capital that should be circulating in the local economy is instead wasted on algorithms that deliver diminishing returns.

## 🟢 The Solution

Floats turns passive sentiment into active foot traffic through three core primitives:

### 1. The Community Tab (The Fund)

Instead of donating, sponsors and neighbors deposit funds into a **Merchant-Scoped Pool** on Flow.

- **Yield Optimization:** Idle funds don't sleep. They are routed to Flow-native DeFi protocols to generate yield, which subsidizes the merchant's transaction fees.

### 2. Programmable Envelopes (The Permission)

We don't move money to user wallets; we move **permissions**. When a user claims a "Float," they receive an **Authorization Envelope** (a Cadence Resource).

- **Merchant Locked:** Can only be spent at a specific Terminal ID.
- **Time-Boxed:** Expires automatically if not used, returning funds to the pool.
- **Atomic:** One-time use. Destroyed upon redemption.

### 3. JIT Bridge (The Spend)

The user taps their phone at the register via standard Apple/Google Pay. Our bridge validates the on-chain envelope, authorizes the fiat transaction, and settles it instantly.

## ✨ Consumer DeFi Features

**Built for Mass Adoption.**
We make the blockchain invisible. Users get the benefits of DeFi (Yield & Transparency) without the headaches of wallets and keys.

- **Walletless Onboarding:** Users sign up with **familiar social logins** or email.
- **Hybrid Custody:** We leverage Flow's account abstraction to manage keys securely in the background while users retain true asset ownership.
- **Sponsored Gas:** All user interactions are sponsored via `Payer` accounts. Users never think about gas, fees, or tokens.

## 🛠 Tech Stack

- **Blockchain:** Flow (Cadence Smart Contracts)
- **Frontend:** Vue.js
- **State Management:** Pinia
- **Auth:** Walletless onboarding via Hybrid Custody
- **DeFi Integration:** Flow-native yield protocols
- **Infrastructure:** Custom JIT (Just-In-Time) Funding Bridge

## 👥 The Team

- **Omar Muñoz**
- **Alex Muñoz**
- **Salvador Morales**

---

_This repository is currently under active development for the PL Genesis Hackathon (Flow Consumer DeFi Challenge)._

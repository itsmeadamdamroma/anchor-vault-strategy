# ⚓ Ranger Earn — Anchor Vault Strategy
<p align="center">
  <img src="https://img.shields.io/badge/Blockchain-Solana-14F195?style=for-the-badge&logo=solana&logoColor=white" />
  <img src="https://img.shields.io/badge/Framework-Anchor%200.30.1-000000?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Language-Rust-CE412B?style=for-the-badge&logo=rust&logoColor=white" />
  <img src="https://img.shields.io/badge/Status-Private-blue?style=for-the-badge" />
</p>

> **Notice for Jury:** This repository is kept private for intellectual property protection during the hackathon evaluation phase, but access has been securely granted to evaluating members.

## 📖 Overview
The **Anchor Vault Strategy** is a fully functional, highly secure, and optimized smart contract designed for the Solana ecosystem. Built to integrate seamlessly with **Ranger Earn**, it manages deposits, mints LP yield-bearing shares, and safeguards treasury reserves using collateralized lending mechanisms.

The architecture strictly adheres to zero-leverage bounds and enforces proper math for fractional share minting/burning to completely eliminate rounding-error value leaks.

## 🏗️ Core Architecture & Features

This vault uses an SPL-Token compliant share dynamic, providing deep integration with Solana DeFi primitives.

- **`initialize`**: Initializes the secure vault state and establishes the PDA (Program Derived Address) authorities for the underlying asset token and the yield-bearing share token.
- **`deposit`**: Accepts underlying tokens (e.g. USDC) and algorithmically mints the exact proportion of Vault Shares based on the current `total_shares / total_tokens` ratio.
- **`withdraw`**: Validates the user's share balance, securely burns the redeemed shares, and executes a CPI (Cross-Program Invocation) transfer to return the underlying initial deposit plus any accrued yield from the strategy pool.
- **`emergency_pause/unpause`** _(Admin)_: Circuit breakers that freeze deposits and withdrawals during detected market irregularities or Oracle instability.

## 🛡️ Security & Math Precision

- **Zero Zero-Value exploiting:** Defends against early depositor attacks and inflation attacks by using strict checked math (`checked_mul`, `checked_div`, `checked_add`, `checked_sub`).
- **CPI Validations:** All cross-program token transfers enforce PDA signer seeds to guarantee only the authorized program logic can move capital out of the vault token account.
- **State Validation:** Checks that the vault is `is_active = true` before allowing entry or exit of capital.

## 🚀 Integration with Ranger Earn

This codebase exports the critical parsing instructions via the `ranger_vault_strategy.json` IDL descriptor, which binds directly with the **Ranger Earn SDK** for institutional-grade dashboard monitoring, reporting, and front-end integration. 

## 🛠️ Build & Test

Ensure you have Rust, Solana CLI, and Anchor CLI (`0.30.1`) installed.

```bash
# Build the program
anchor build

# Run the test suite (requires local validator)
anchor test
```

## ⚖️ License
Internal Use Only / Hackathon Submission. All Rights Reserved.

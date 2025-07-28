# Reputation System

The Zcash Bus Station uses zk-SNARKs to let users prove past bus participations anonymously, earning badges like “Veteran Rider” while encouraging loyalty to this instance. The system preserves privacy and integrates with the decentralized, no-central-storage design.

## Overview
- **Purpose**: Prove that a user participated in `n` successful buses (ZEC-to-RUNE swaps) without revealing transaction details.
- **Privacy**: Uses zk-SNARKs to hide the user’s viewing key, transaction IDs, and addresses.
- **Stickiness**: Proofs are tied to a unique circuit, making them incompatible with copycat instances.
- **Badges**: Displayed on the website based on participation count:
  - `n ≥ 1`: New Rider
  - `n ≥ 3`: Regular Rider
  - `n ≥ 5`: Veteran Rider

## How It Works
1. **User Identifier**:
   - Users create a commitment `C = hash(viewing_key || salt)`, where `viewing_key` is their Zcash shielded address viewing key, and `salt` is a random value.
   - The commitment is computed client-side and remains private.

2. **Proof Generation**:
   - Users collect transaction IDs (txids) of their ZEC sends to bus addresses (from their wallet or lightwalletd).
   - They generate a zk-SNARK proof using a circuit that verifies:
     - `C = hash(viewing_key || salt)`.
     - `n` txids sent ZEC to valid bus addresses (via memo decryption).
     - (Optional) RUNE was received via THORChain.
   - Inputs:
     - **Private**: viewing key, salt, txids, bus addresses.
     - **Public**: commitment `C`, number of buses `n`, public bus addresses.
   - Tools: `circom` (circuit), `snarkjs` (proof generation).

3. **Proof Submission**:
   - Users submit the proof and public signals to the website via a form or API.
   - The website verifies the proof client-side using the public verification key.

4. **Badge Display**:
   - Verified proofs grant badges based on `n`.
   - Badges are displayed on the website, tied to the user’s commitment `C`.

## Setup for Developers
1. **Install Dependencies**:
   ```bash
   npm install snarkjs circomlibjs
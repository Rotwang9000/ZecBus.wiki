Welcome to the ZecBus wiki!

# Zcash Bus Station Wiki
Welcome to the Zcash Bus Station Wiki! This project coordinates anonymous ZEC-to-RUNE swaps using shielded transactions and decentralized caching. Explore the following pages:
- [System Architecture](System-Architecture)
- [User Guide](User-Guide)
- [Developer Guide](Developer-Guide)
- [Reputation System](Reputation-System)
- [FAQ](FAQ)
- [Roadmap](Roadmap)
- [Community](Community)

#### **Wiki Structure**
1. **Home**: Overview of the project and quick links to key pages.
2. **System Architecture**: Technical details of how the Bus Station works, including blockchain interaction, caching, and reputation.
3. **User Guide**: Instructions for joining buses, generating memos, and checking reputation.
4. **Developer Guide**: Setup instructions, code structure, and contribution guidelines.
5. **Reputation System**: In-depth explanation of zk-SNARKs for reputation and how to generate proofs.
6. **FAQ**: Common questions about privacy, fees, and bus mechanics.
7. **Roadmap**: Planned features and development milestones.
8. **Community**: How to join discussions, report bugs, or propose features.

#### **Wiki Page: System Architecture**

```markdown
# System Architecture

The Zcash Bus Station is a decentralized, privacy-focused tool for coordinating ZEC-to-RUNE swaps. This page describes its technical architecture, emphasizing no central storage, IPFS caching, and zk-SNARK reputation.

## Overview
- **Purpose**: Coordinate anonymous ZEC-to-RUNE swaps via Maya Protocol or THORChain, obscuring transaction trails by pooling users into "buses."
- **Key Principles**:
  - No central data storage: All data is read from the Zcash blockchain or IPFS cache.
  - Open-source: Code is transparent and auditable.
  - Privacy-preserving: Shielded transactions and encrypted memos protect user data.
  - Sticky reputation: zk-SNARKs reward loyal users while maintaining anonymity.

## Components

### 1. Zcash Transaction Submission
- **Mechanism**: Users send ZEC (with a minimum fee, e.g., 0.01 ZEC) to a bus’s shielded Zcash address.
- **Memo Format**: Colon-separated string (`amount:min_passengers:target_address`), e.g., `100:5:thor1...`, encrypted with the bus’s public key. Fits within Zcash’s 512-byte memo limit.
- **Validation**: A checksum (e.g., first 4 bytes of SHA-256 hash) ensures correct parsing.
- **Fee**: Covers hosting or Zcash development; logged on-chain for transparency.

### 2. Flexible Buses
- **Definition**: Buses are groups of users swapping ZEC to RUNE, with varying minimum passenger counts (e.g., 3, 5, 10) for flexibility.
- **Attributes**:
  - Unique shielded address per bus.
  - Minimum passenger count and total ZEC.
  - 24-hour swap window when filled; 48-hour refund timeout if unfilled.
- **Creation**: Users propose buses via memos or the website, specifying min passengers.

### 3. Decentralized Caching
- **Problem**: Scanning the Zcash blockchain for shielded transactions is resource-intensive.
- **Solution**: Cache bus state (parsed memos) on IPFS:
  - Clients query the blockchain (via lightwalletd) to parse memos into a JSON object, e.g., `{bus_id: 123, passengers: 3, total_zec: 60}`.
  - JSON is signed and pinned to IPFS with a content identifier (CID).
  - CID is broadcast via an IPFS pubsub channel (e.g., `zcash-bus-123`).
  - Clients fetch cached state from IPFS, falling back to blockchain if outdated (>10 blocks).
- **Benefits**: Reduces blockchain queries, maintains decentralization.
- **Tools**: `ipfs-http-client` for pinning; pubsub for CID distribution.

### 4. Website and Tools
- **Website**: Hosted on IPFS, uses client-side JavaScript to parse memos and display bus status (e.g., "Bus #123: 3/5 passengers, 60/100 ZEC").
- **Memo Generator**: Web form to create valid memos with checksums.
- **CLI Tool**: Automates transaction submission and monitoring.
- **Data Flow**: Queries lightwalletd or IPFS; no server-side storage.

### 5. Swap Execution
- **Process**: When a bus fills, ZEC is sent to Maya/THORChain, converted to RUNE, and distributed to target addresses (from memos).
- **Timing**: 24-hour swap window to obscure transaction links.
- **Refunds**: Unfilled buses refund ZEC to a user-specified shielded address after 48 hours.

### 6. zk-SNARK Reputation System
- **Purpose**: Prove past bus participations anonymously, encouraging loyalty.
- **Mechanism**:
  - Users generate a commitment `C = hash(viewing_key || salt)`.
  - Submit a zk-SNARK proof of `n` successful buses (e.g., `n ≥ 3`) using private inputs (viewing key, txids) and public inputs (bus addresses, `C`, `n`).
  - Circuit is unique to this instance, making proofs incompatible with copycats.
- **Badges**: Displayed on the website (e.g., “Veteran Rider” for `n ≥ 5`).
- **Tools**: `circom` for circuit; `snarkjs` for proof generation/verification.

## Security and Privacy
- **Shielded Addresses**: Unique per bus to prevent cross-bus linkage.
- **Encrypted Memos**: Protect swap details from external observers.
- **Client-Side Processing**: No data stored centrally; all parsing is local.
- **Audits**: Open-source code encourages community verification.

## Future Improvements
- Wallet integration (e.g., YWallet) for seamless memo creation.
- DHT-based caching for greater decentralization.
- Dynamic bus thresholds via user voting.
- Cross-chain atomic swaps to eliminate intermediaries.

---
*Last updated: July 28, 2025*
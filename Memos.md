# Zcash Bus Station Wiki
Welcome to the Zcash Bus Station Wiki! This project coordinates anonymous ZEC-to-RUNE swaps using shielded transactions and decentralized caching. Explore the following pages:
- [System Architecture](System-Architecture)
- [Memo Format](Memo-Format)
- [User Guide](User-Guide)
- [Developer Guide](Developer-Guide)
- [Reputation System](Reputation-System)
- [FAQ](FAQ)
- [Roadmap](Roadmap)
- [Community](Community)

# Memo Format

The Zcash Bus Station uses a colon-separated memo format in Zcash shielded transactions to specify swap details for ZEC-to-RUNE swaps. This page describes the format, its validation rules, and how to generate memos.

## Overview
- Purpose: Encode swap details (amount, minimum passengers) to coordinate ZEC-to-RUNE swaps.
- Format: Colon-separated string (version:amount:min_passengers:checksum) encrypted with the bus’s public key.
- Constraints: Fits within Zcash’s 512-byte memo limit (UTF-8 encoded).
- Privacy: Encrypted to protect details; excludes target address to prevent tracking.
- Tools: Website memo generator and CLI tool for easy creation.

## Format
version:amount:min_passengers:checksum

## Fields
1. version (2 bytes): Format version (e.g., 01 for version 1).
2. amount (8 bytes): ZEC amount to swap, in multiples of 10, padded with zeros (e.g., 00000100 for 100 ZEC).
3. min_passengers (2 bytes): Minimum number of bus participants (e.g., 05 for 5).
4. checksum (8 bytes): First 8 characters of SHA-256 hash of version:amount:min_passengers.

## Example
01:00000100:05:4a1b2c3d
- Size: ~20 bytes, well under the 512-byte limit.
- Encryption: Memo is encrypted with the bus’s public key (available on the website).
- Breakdown:
  - 01: Version 1.
  - 00000100: 100 ZEC.
  - 05: Minimum 5 passengers.
  - 4a1b2c3d: First 8 characters of SHA-256 hash of 01:00000100:05.

## Validation Rules
- Version: Must be 01.
- Amount: Must be a multiple of 10 (e.g., 10, 100, 1000).
- Min Passengers: Must be between 1 and 99.
- Checksum: Must match the first 8 characters of SHA-256(version:amount:min_passengers).

## Generating a Memo
### Using the Website
1. Visit the Zcash Bus Station website (IPFS-hosted).
2. Go to the “Memo Generator” form.
3. Enter:
   - Amount (e.g., 100 ZEC).
   - Minimum passengers (e.g., 5).
4. Click “Generate” to get the memo string or QR code.
5. Copy the memo into your Zcash wallet (e.g., YWallet) and send ZEC (with a 0.01 ZEC fee) to the bus’s shielded address.

### Using the CLI
npm install zecbus-cli
zecbus-cli generate-memo --amount 100 --min-passengers 5
Output: 01:00000100:05:4a1b2c3d

### Encryption
- The memo is encrypted with the bus’s public key (displayed on the website or via CLI).
- Use a Zcash wallet supporting shielded transactions to send the encrypted memo.

## Parsing Memos
- The website or CLI queries the Zcash blockchain (via lightwalletd) to fetch memos sent to a bus’s shielded address.
- Memos are decrypted using the bus’s viewing key, validated, and aggregated into bus state (cached on IPFS).
- Invalid memos (e.g., wrong checksum, invalid amount) are rejected with error messages.

## Swap Process
- The Bus Station coordinates timing but does not handle swaps. When a bus fills (meets min passengers), the website signals a 24-hour swap window.
- Users manually send their ZEC to Maya Protocol or THORChain to swap for RUNE, choosing their own target address.
- The website provides instructions or a pre-filled THORChain swap command (e.g., thorchain swap ZEC:RUNE:100:thor1...).

## Security and Privacy
- No Target Address: Excluding the RUNE address prevents linking ZEC and RUNE transactions, enhancing privacy.
- Encryption: Memos are encrypted in shielded transactions, visible only to the bus’s viewing key holder.
- Checksum: Prevents parsing errors or malicious memos.
- No Central Storage: Memo data is read from the blockchain or IPFS cache, not stored centrally.
- Audits: The memo parser is open-source for community verification.

## Future Improvements
- Add a bus_type field (e.g., S for small, M for medium) for more flexible buses.
- Integrate with wallets for automatic memo generation.
- Support refund address in memo for failed buses.
- Enhance checksum with stronger algorithms if needed.

## Last updated
July 28, 2025

# Memo Format (README Section)

## Memo Format
Users specify swap details in a colon-separated memo (version:amount:min_passengers:checksum). See the [Memo Format Wiki](https://github.com/Rotwang9000/ZecBus/wiki/Memo-Format) for details.

---

### Next Steps

1. Add Wiki Page
   - Create the Memo Format page in your GitHub Wiki at https://github.com/Rotwang9000/ZecBus/wiki/Memo-Format with the content above.
   - Update the Home page to include the link if not already done.
   - Let me know if you need help with Wiki syntax or Git commands.

2. Implement Memo Parser
   - Add the memo parser content to your repo (src/client/memoParser.js) and test with sample memos.
   - I can provide a test script or integrate it with lightwalletd for blockchain queries.

3. Memo Generator
   - Build a web-based memo generator (HTML form + JavaScript) or CLI command to create memos like 01:00000100:05:4a1b2c3d. Example function:
     function generateMemo(amount, minPassengers) {
         const version = '01';
         const amountStr = amount.toString().padStart(8, '0');
         const minPassStr = minPassengers.toString().padStart(2, '0');
         const checksum = createHash('sha256')
             .update(`${version}:${amountStr}:${minPassStr}`)
             .digest('hex')
             .slice(0, 8);
         return `${version}:${amountStr}:${minPassStr}:${checksum}`;
     }
   - I can expand this into a full web form or CLI script if desired.

4. Expand Other Wiki Pages
   - Prioritize User Guide (to explain memo generation and swap instructions) or Developer Guide (for parser setup). I can draft one of these.

5. Reputation System
   - Update the zk-SNARK circuit to use the new memo format for verifying transactions. I can revise the circuit from my previous response.

What would you like to prioritize next? For example:
- Draft a web-based memo generator (HTML/JavaScript).
- Write a test script for the memo parser.
- Expand the User Guide or Developer Guide Wiki page.
- Update the zk-SNARK circuit for the new memo format.

Please confirm your preference or provide additional details (e.g., tech stack for the website, specific wallet integration like YWallet).
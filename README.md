# Dust Reaper

Dust Reaper recovers Bitcoin stuck in old **1-of-N bare-multisig outputs**. Counterparty transactions often leave these behind as small dust outputs that normal wallets can't see or spend.

## What it does

1. **Scan.** It pages through an address's full history on mempool.space, pulls out the address's public key, and finds every unspent bare 1-of-N multisig output that key can spend. Each output's spent status is confirmed with `/outspends`.
2. **Safety check.** Before any sweep it checks two things:
   - **Counterparty v2:** there must be no assets attached to the UTXOs and no open dispensers.
   - **Bitcoin Stamps:** it looks for `STAMP:` payloads, Stampchain records, and SRC-20 data. Stamp-bearing outputs are flagged and left out by default.
3. **Offline signing kit.** It builds a single-file Python 3 script that runs fully offline and uses only the standard library:
   - The WIF is entered through a hidden `getpass` prompt and is never written to shell history.
   - The key is checked against the address before anything is signed.
   - Signing is pure-Python secp256k1 ECDSA with RFC 6979 deterministic nonces, BIP-62 low-S canonical DER, and SIGHASH_ALL (`OP_0 <sig>`).
   - Every input signature is verified before the signed hex file is saved.
   - It offers a low-fee default and a `--1sat` backup fee option.
4. **Verify.** It independently decodes a signed raw transaction and checks every input, every output, the destination address, the fee rate, and each signature.
5. **Broadcast and cleanup guide.** It gives plain steps to broadcast from the terminal to `https://mempool.space/api/tx`, confirm the TXID, and clean up afterward.

6. **Optional donation.** At the very end, users can donate if they want to. The signing kit also has an opt-in `--donate` flag, which is off by default.

## Donate

If Dust Reaper helped you, you can send an optional donation to `15dx2KbwKxppVjJYvXrK6pCwnQeqat71ZA`.

## Hard rules

- Dust Reaper never asks for or accepts seed phrases, private keys, or passwords.
- **The owner always signs locally and broadcasts the transaction himself. The bot never signs or broadcasts.**

## Contents

- `skills/bare-multisig-recovery/SKILL.md`: the recovery and verification workflow.
- `skills/dust-reaper-getting-started/SKILL.md`: the onboarding flow for a new owner.
- `spec/GROK-BUILD-SPEC.md`: the Grok Build prompt for the Dust Reaper web app, which has not been built yet.

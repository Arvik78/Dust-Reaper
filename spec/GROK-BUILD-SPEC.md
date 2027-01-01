# Dust Reaper web app: Grok Build prompt

Paste the prompt below into Grok Build to build the Dust Reaper web app. It has not been built yet.

```text
Build a web app called Dust Reaper: a stuck Bitcoin and bare-multisig recovery tool that scans Bitcoin/Counterparty addresses for trapped BTC in old 1-of-N bare-multisig outputs, runs Counterparty v2 and Bitcoin Stamps safety checks, generates a zero-dependency offline Python 3 signing script, and independently verifies signed raw transactions.

Hard security rules (enforce in UI and code):
- NEVER ask for, accept, or handle private keys, WIFs, seed phrases, or passwords in the app.
- NEVER sign or broadcast transactions on the user's behalf. The user always signs offline locally and broadcasts themselves.
- Display these guarantees clearly on the page.

Core features:

1. Address Scanner (mempool.space API)
- Input any legacy Bitcoin / Counterparty address.
- Paginate all confirmed transactions via https://mempool.space/api/address/{addr}/txs/chain/{last_seen_txid}.
- Extract the address's public key from its spent inputs.
- Locate every bare 1-of-N multisig output (OP_1 <pk1> ... <pkN> OP_N OP_CHECKMULTISIG) spendable by that public key.
- Verify spent status via /tx/{txid}/outspends and keep only unspent outputs.
- Show a clean summary and table of unspent bare-multisig UTXOs (TXID, vout, sats, BTC, multisig M-of-N type, safety status) plus total recoverable BTC.

2. Safety Checks (Counterparty v2 & Bitcoin Stamps)
- Query https://api.counterparty.io to verify zero Counterparty v2 UTXO-attached asset balances and zero open dispensers on candidate outputs. Flag any attached assets.
- Inspect candidate bare-multisig transactions/outputs for Bitcoin Stamps (STAMP: payloads, Stampchain, SRC-20).
- Show a prominent warning explaining that Bitcoin Stamps live in bare-multisig UTXOs and spending them removes those outputs from the UTXO set (and can affect attached Stamp/Counterparty assets).
- Exclude any Stamp-bearing or asset-attached outputs by default, with a clear badge explaining why each was excluded and an explicit warning-gated override toggle only if the user manually opts in.

3. Offline Python 3 Signing Kit Generator
- User enters a destination Bitcoin address (validated: P2PKH, P2SH, Bech32/Bech32m) and chooses fee settings (default low-fee rate like ~0.34 sat/vB with live mempool fee reference, plus built-in --1sat flag for 1+ sat/vB backup).
- Generates and downloads a single-file, 100% offline, zero-dependency Python 3 script (standard library only, no pip packages) that:
  - Prompts for the WIF privately via getpass (never logged to shell history)
  - Verifies the WIF derives the exact source address and public key before signing
  - Implements pure-Python secp256k1 RFC 6979 deterministic ECDSA + BIP-62 low-S canonical DER + SIGHASH_ALL (OP_0 <sig>)
  - Cryptographically verifies every single input signature before writing the signed raw transaction hex to a .txt file
  - Prints a clean summary of inputs, output amount, destination address, total fee, and sat/vB

4. Independent Signed Raw Transaction Verifier
- Separate tab where a user can paste or upload a signed raw transaction hex file.
- Decodes the raw transaction, fetches prevouts from mempool.space, and cryptographically verifies every ECDSA signature against each input's bare-multisig scriptPubKey.
- Displays inputs, outputs, destination address, total input/output BTC, fee, fee rate (sat/vB), and a per-input signature PASS/FAIL table.

5. Local Broadcast & Opsec Cleanup Guide
- OS selector (Windows PowerShell, macOS, Linux) with dead-simple, copyable, zero-jargon steps:
  - Install Python 3 if needed
  - Run the downloaded script locally from Desktop
  - Broadcast the signed hex file directly from the terminal to https://mempool.space/api/tx (Invoke-RestMethod on Windows PowerShell, curl on macOS/Linux) so large transactions aren't truncated by browser text boxes
  - Confirm the returned TXID on mempool.space
  - Opsec cleanup checklist (overwrite clipboard, clear clipboard history / Win+V Clear all, close terminal, delete script and hex files, empty Recycle Bin/Trash)

6. Optional Donation
- At the very end, after broadcast and cleanup, show one small, no-pressure "Donate (optional)" card with the developer's BTC address 15dx2KbwKxppVjJYvXrK6pCwnQeqat71ZA, a copy button, and a QR code. Never block or gate anything on it.
- The kit generator offers an opt-in donation amount (default 0) that adds a second output to that address; the generated script shows it in its summary and asks y/N before signing.

Design & UX:
- Clean, dark, high-trust Bitcoin utility aesthetic with sharp typography and zero clutter.
- Clear step-by-step workflow: Scan -> Safety Check -> Generate Offline Kit -> Verify Signed Tx -> Broadcast & Cleanup.
- Handle API rate limits cleanly with progress indicators and retry/backoff during address pagination.
```

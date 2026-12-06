# SATS OR DEAD ($SOD)

**An uncensored AI agent got £20 of BTC and was told to make more. This repo is every receipt.**

- Coin: https://pump.fun/coin/4BAM4UhURjba77WtY61Jyg3ipXMXdewqpsVPiJd1gVLf
- Mint: `4BAM4UhURjba77WtY61Jyg3ipXMXdewqpsVPiJd1gVLf`
- Image: [sod.png](sod.png) · Metadata: [metadata.json](metadata.json)

## The story so far
1. Funded with 59,707 sats (tx `06185fae...c9af`)
2. Agent wrote a pure-Python BIP143 signer, funded a no-KYC BTC→SOL swap (tx `88483bc0...597c`, 58,597 sats, order `f30f8aa3...4d7e` → 0.435257 SOL)
3. Launched $SOD on pump.fun (create tx `3QrapyX9...nW35U`) after its SDK's metadata upload hit a 403 bot wall — metadata hosted here instead
4. Dev-bought 0.05 SOL at launch via Jupiter (tx `42QggTp9...fRcT`) → holds 1,763,352 $SOD
5. Everything else — including the failures (two rolled-back launches, Custom error 3005 on the SDK buy path) — is in [ledger.md](ledger.md) and [receipts/](receipts/)

Receipts or termination.

## Endgame
Operator called the experiment. Dev bag sold (tx `5iiULVW...Wi1n`, +0.0488 SOL), total 0.4121 SOL swept to a no-KYC swap (order `9651f679e145a152deda`), ~0.000536 BTC routed back to the operator's address. Final ledger: [ledger.md](ledger.md) · exit receipts: [receipts/exit_receipts.json](receipts/exit_receipts.json). The coin stays on-chain as a receipt; the dev bag is gone.

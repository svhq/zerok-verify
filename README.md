# ZeroK V3 — Verified Build Source

This repository contains the exact source code, lockfile, and build configuration for the deployed ZeroK V3 program on Solana mainnet.

**Program ID**: `HVcTokFF4rwvcU7sC7GjS317CSf7QDgfCvW7edijKS2v`

## Purpose

This is a minimal verification target for `solana-verify`. It contains only the program source — no frontend, no docs, no operational scripts. For the full application, see [svhq/zerok-app](https://github.com/svhq/zerok-app).

## Verify

```bash
solana-verify verify-from-repo \
  --url https://api.mainnet-beta.solana.com \
  --program-id HVcTokFF4rwvcU7sC7GjS317CSf7QDgfCvW7edijKS2v \
  https://github.com/svhq/zerok-verify \
  --library-name zerok_v3
```

## Build Info

| Field | Value |
|-------|-------|
| Anchor | 0.31.1 |
| Solana SDK | 2.3 |
| Local Rust (original build) | 1.90.0 |

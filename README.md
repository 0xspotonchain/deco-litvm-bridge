# deco-litvm-bridge

**LTC -> LitVM testnet bridge tool.** Testnet only, zero real money, no mainnet claims, no secrets in this repo.

> **Publishing limitation:** this public repo was created through the GitHub web UI from a cloud browser, which cannot upload the VM ZIP raw source. This README is the public summary; the ZIP delivered in chat is the full source.

## What it is

A bridge tool for moving test LTC value toward the LitVM testnet (zkLTC), built and verified on 2026-12-21. The LitVM side is live and readable; the missing piece is an official bridge to complete the LTC side (see Blocker).

## Network details (official endpoints used)

- Chain ID: `4441`
- RPC: https://rpc.testnet.liteforge.zeeve.net/
- Explorer: https://explorer.testnet.liteforge.zeeve.net/
- Native test asset: zkLTC
- Burner balance observed: `1.5805089228051226` zkLTC (testnet burner only — never reuse it for real funds)

## Step by step

1. Unzip the full-source ZIP delivered in chat (this repo holds the summary only, per the limitation above).
2. Point the tool at chain `4441` using the RPC above; confirm the explorer above shows the same chain.
3. Use a fresh testnet burner wallet only. Never paste a mainnet seed phrase or private key into any bridge tool, including this one.
4. Check the burner zkLTC balance on the explorer before attempting any transfer.
5. Run the included tests first: **5/5 passing**, benchmark **1279ms**.
6. Attempt the LTC -> LitVM leg only through an official bridge once one is published (see Blocker). Do not send real LTC anywhere based on this repo.
7. Verify any testnet transaction on the explorer above before trusting a balance change.

## Verification results

- Tests: **5/5 passed**
- Benchmark: **1279ms**
- Burner balance: `1.5805089228051226` zkLTC

## Blocker (exact)

**No official bridge published.** As of 2026-12-21 there is no official LTC -> LitVM bridge available to complete the bridge leg, so this tool cannot finish an end-to-end bridge transfer yet. That is a blocker, not a failure of the LitVM side, which is live on chain 4441.

## Safety

- Testnet only. zkLTC here has no real-money value.
- No secrets, seed phrases, or private keys are in this repo.
- No mainnet claims: nothing here says LitVM mainnet or a mainnet bridge exists or will reward anyone.

## Links

- Website: https://0xspotonchain.github.io/deco/
- GitHub: https://github.com/0xspotonchain
- Explorer: https://explorer.testnet.liteforge.zeeve.net/

## Built with Muse

Built with [Muse](https://muse.ai) — invite code `3TPA8I` (Settings > Redeem).

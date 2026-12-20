# deco-litvm-bridge

**LTC -> LitVM testnet bridge tool.** Testnet only, zero real money, no mainnet claims, no secrets in this repo. LTC testnet balance **0.018985 total** (0.008985 confirmed + 0.01 unconfirmed) after new 0.01 faucet claim, tx `68f31368851717764d31e186b67d2c553ac49a9b18e58926b18261c543639503`, next claim 02:50 GMT+7.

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


## Deployed — unofficial own test harness (2026-12-21)

> **Unofficial:** this is our own test harness deployed on the LitVM testnet. It is not an official bridge. Testnet only, zero real money.

- Chain: `4441`
- TestLTC: [`0xBF4659756d2e5BF3883766150A2EDb1bE8cAd8D4`](https://explorer.testnet.liteforge.zeeve.net/address/0xBF4659756d2e5BF3883766150A2EDb1bE8cAd8D4)
- Bridge: [`0x7AC931E6DDE9E52849B834cB0a38c011626d7920`](https://explorer.testnet.liteforge.zeeve.net/address/0x7AC931E6DDE9E52849B834cB0a38c011626d7920)


## Update 2026-12-21 — tLTC faucet + bridge contracts

- tLTC faucet: **0.01 tLTC** received.
- Faucet tx: `3e4b660659269f43e6af64d065c0675e432cf85b1c1984e981faab02edff30d7`
- tLTC address: `tltc1q8d7h5zpnv967zt4kxk9j4quxr2mfflcu93ughx`
- Bridge contracts (LitVM testnet chain `4441`, unofficial own test harness, not an official bridge):
  - TestLTC: [`0xBF4659756d2e5BF3883766150A2EDb1bE8cAd8D4`](https://explorer.testnet.liteforge.zeeve.net/address/0xBF4659756d2e5BF3883766150A2EDb1bE8cAd8D4)
  - Bridge: [`0x7AC931E6DDE9E52849B834cB0a38c011626d7920`](https://explorer.testnet.liteforge.zeeve.net/address/0x7AC931E6DDE9E52849B834cB0a38c011626d7920)
- Testnet only, zero real money. Built with [Muse](https://muse.ai) — code `3TPA8I`. Website: https://0xspotonchain.github.io/deco/
- First tx: https://explorer.testnet.liteforge.zeeve.net/tx/0x4a44a5a91da1895cc23791b3bbe97b72b55bf8aa8ad5f69d2200677340665867
- Last tx: https://explorer.testnet.liteforge.zeeve.net/tx/0xe42e60a7ab58dd94d11949dc88bad2d1dad34f97b8eb08f151cb72e01e0e8dc3
- Gas total: `2362255`
- tLTC balance: `0.007`
- tLTC supply: `0.007`
- Replay protection: replay attempt reverted
- Tests: **7/7 passing**

Built with [Muse](https://muse.ai) — code `3TPA8I`.


## UI — GitHub Pages (2026-12-21)

- Live UI: https://0xspotonchain.github.io/deco-litvm-bridge/ui/
- Source: [`ui/index.html`](ui/index.html) — modular static summary page, inline CSS/JS only (no build step, no tracking).
- LTC testnet module: paste a `tltc1...` address, local validation (mainnet `ltc1...` rejected), public balance read from the Bitcore API (`api.bitcore.io/api/LTC/testnet/address/...`).
- Escrow module: escrow `tltc1q7pd84epxnz47d2wj5rkdydn4zh377p8vsgqw4j`, copy button and `litecoin:tltc1q7pd84epxnz47d2wj5rkdydn4zh377p8vsgqw4j` URI with optional amount.
- LitVM module: injected-wallet connect with chain **4441** guard (switch/add network, refuse wrong chain, send no transactions).
- Contracts & tx links: TestLTC `0xBF4659756d2e5BF3883766150A2EDb1bE8cAd8D4`, Bridge `0x7AC931E6DDE9E52849B834cB0a38c011626d7920`, first/last tx on the explorer.
- Tests: **12/12 passing**.
- **Unofficial**, testnet only, zero real money. **Never enter a seed phrase or private key** — the UI never asks for one.
- Built with [Muse](https://muse.ai) — code `3TPA8I`.


## Update 2026-12-21 — real LTC testnet leg (lock → mint)

- **Real LTC testnet lock: 0.001 tLTC** — confirmed in block `5158865`.
- Lock tx: [`849186bd00506b020630fe1285684bcdb2701b9f4d25d9ea34284b2337fbaa00`](https://litecoinspace.org/testnet/tx/849186bd00506b020630fe1285684bcdb2701b9f4d25d9ea34284b2337fbaa00)
- Escrow: `tltc1q7pd84epxnz47d2wj5rkdydn4zh377p8vsgqw4j`
- Mint tx (LitVM Liteforge testnet): [`0xa28967c700021b58206ef19b752ad2428cc7c068bc88c0db914cb9d1404f7f36`](https://explorer.testnet.liteforge.zeeve.net/tx/0xa28967c700021b58206ef19b752ad2428cc7c068bc88c0db914cb9d1404f7f36) — gas `88225`
- tLTC: `0.007` → `0.008`
- Faucet: hourly scheduled (new claim below; next claim 02:50 GMT+7).
- Unofficial own test harness, testnet only, zero real money.
- Built with [Muse](https://muse.ai) — code `3TPA8I`.


## Update 2026-12-21 — LTC faucet new claim

- **New LTC testnet faucet claim: 0.01** received (unconfirmed).
- Claim tx: `68f31368851717764d31e186b67d2c553ac49a9b18e58926b18261c543639503`
- Balance: **0.018985 total** (0.008985 confirmed + 0.01 unconfirmed) + escrow 0.001.
- Faucet: hourly scheduled; **next claim 02:50 GMT+7**.
- Unofficial own test harness, testnet only, zero real money.
- Built with [Muse](https://muse.ai) — code `3TPA8I`.

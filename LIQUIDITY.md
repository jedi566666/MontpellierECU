# Liquidity

Liquidity enables exchanges between MTP and other assets. It can be limited, fragmented or volatile.

## Principles

- Do not confuse displayed price with guaranteed realizable value.
- Verify the network, pair address, token contract and DEX before swapping.
- Expect slippage when liquidity is low.
- Never assume that a pool will remain available or unchanged.
- Public communication should describe liquidity factually and avoid claims of guaranteed stability.

Pool information may change. Use MTP Live and recognized blockchain explorers to verify current data before any transaction.

## 2026-12-11 · Base 8453

**FR** 26 identifiants de pool sur Base. Sur 24 h, six ont au moins un échange selon un indexeur, quatre selon la série retenue. Par champ disponible, priorité à GeckoTerminal, puis DexScreener, puis DexPaprika. Le sous-total des 25 pools valorisées atteint 56,93 USD. Le volume atteint 7,01 USD pour 17 échanges de pool. Une transaction peut traverser plusieurs pools.

**EN** 26 distinct Base pool IDs. Over 24 hours, six show a swap on at least one indexer and four in the selected series. Each field uses the first available value from GeckoTerminal, DexScreener, then DexPaprika. The 25 valued pools total USD 56.93. Volume totals USD 7.01 across 17 pool swaps. One transaction can touch several pools.

**OC** 26 identificants de pool sus Base. Sus 24 oras, sièis mòstran un escambi segon almens un indexador e quatre dins la seria retenguda. Per cada camp, prenèm la primièra valor disponibla de GeckoTerminal, puèi de DexScreener, puèi de DexPaprika. Las 25 pools avaloradas totalizan 56,93 USD. Lo volum atenh 7,01 USD per 17 escambis dins las pools. Una transaccion pòt passar per mantuna pool.

| MTP/USDT · Uniswap v4 | USD/MTP | USD · liquidity |
|---|---:|---:|
| GeckoTerminal | 0.0004994815093 | 8.6983 |
| DexScreener | 0.0002016 | 3.52 |
| DexPaprika | — | 0.00001298 |

[Sources UTC · JSON](data/market-snapshot.json) · [Pools](data/pools.json)

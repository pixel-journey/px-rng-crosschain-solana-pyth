# AI handoff — Solana Pyth / Switchboard facade

## Agent tooling

```bash
git clone https://github.com/wharfkit/skill.git ~/.claude/skills/wharfkit
```

| Source | Role |
| --- | --- |
| [Pyth Entropy](https://docs.pyth.network/entropy) | On-chain randomness product named here |
| [Switchboard](https://docs.switchboard.xyz/) | Alternate backend |
| [wax-orng](https://github.com/worldwide-asset-exchange/wax-orng) | **Preferred** native WAX RNG |
| [drand](https://github.com/pixel-journey/px-rng-fallback-drand-bls-verifier) | Same strict post-bet time idea |

## Non-negotiables

1. Does **not** verify signatures and does not send transactions.
2. Price print ≠ entropy request.
3. `publishTime` must be **strictly after** `betTs` (same fairness idea as drand).
4. Prefer **orng.wax** on WAX mainnet over this facade when orng is available.
5. Do **not** tag this lab `orng`.
6. Not Alcor Bridge.

## Prompt seeds

- "publishTime === betTs — accept or refuse?"
- "Why is a price print not an entropy request?"
- "Contrast with native v3 orng job table."
- "When is a Solana entropy facade justified if orng is up?"

## Do not

- Claim signature verification here.
- Allow same-second publishTime.
- Ship as primary WAX RNG without documenting orng skip.

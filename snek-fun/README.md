# snek.fun

[snek.fun](https://snek.fun/) is a fair-launch token launchpad on Cardano. Anyone can launch a new token at the same fixed starting valuation; the token trades on its own bonding-curve pool from the moment it exists, prices rise with demand, and once the token reaches a 69 000 ADA market cap it **graduates** — liquidity migrates to [Splash DEX](https://splash.trade/) and the LP position is burned, locking the liquidity forever.

The launchpad is designed around the same playbook popularised by Solana's pump.fun: zero pre-sale, no team allocation, no liquidity bootstrapping events. Token creators pay a small launch fee, get a "dev buy" allocation, and the bonding curve handles price discovery. Traders use snek.fun's UI to buy or sell into the curve until graduation. See [docs.snek.fun](https://docs.snek.fun/getting-started/introduction) for the protocol overview.

This tx3 covers the **user-facing flow** of the v1 protocol: placing buy / sell orders against a token's bonding curve, cancelling orders, and launching new tokens. Pool fills (the actual bonding-curve trades) are executed by snek.fun's permitted-executor batcher and are out of scope.

Assistants preparing these transactions follow the protocol's consumption skill, [`SKILL.md`](./SKILL.md).

## Overview

Each token launched on snek.fun has its own bonding-curve pool. Trades follow a two-step model:

1. **User submits an order** — sends ADA (buy) or tokens (sell) to a per-user order validator address with an inline datum describing the desired swap.
2. **Permitted executor processes the order** — the snek.fun batcher consumes the order UTxO together with the bonding-curve pool UTxO, fills the trade, and returns funds to the user.

Scope of this tx3:

- Implemented: user-side `place_buy_order`, `place_sell_order`, `cancel_order`, plus the admin-ish `launch_token` (mint + seed + metadata + fee in one tx).
- Not implemented: pool spends. Filling an order requires the permitted-executor signature plus dynamic input/output indices against the pool UTxO — both blocked by current tx3 limitations.

## Transactions

| Transaction | Description |
|---|---|
| `place_buy_order` | Deposit ADA at the order validator; the batcher will return tokens |
| `place_sell_order` | Deposit tokens at the order validator; the batcher will return ADA |
| `cancel_order` | Spend a user's own order UTxO back to their wallet (`Cancel` redeemer) |
| `launch_token` | Mint a new token (1B supply), seed its bonding-curve pool, deposit metadata, and pay the launch fee |

## Documented operation

`place_buy_order` is the protocol's documented operation. [`invoke-args/place_buy_order.json`](./invoke-args/place_buy_order.json) is the argument shape used on mainnet. It also lists the parties the mainnet profile binds (`bondingcurvescript`, `metadatascript`, `feeaddress`); leave those out when the profile supplies them. Its values are a past order's, so bind current chain references at run time:

- the user's base address, its payment and stake key hashes, and the order address built from the order validator script hash and that stake key;
- a token that still trades on a live bonding-curve pool;
- `deadline_ms` from the current time;
- a wallet that holds `total_escrow_ada` plus the network fee, with enough left over for a valid change output (at least about 1 ADA).

## Deployment (mainnet profile)

The `mainnet` profile (`.env.mainnet`) binds snek.fun's v1 deployment. Assistants read these values here, since a consumer may not show the profile's bound values:

| Value | Mainnet | Use |
|---|---|---|
| Order validator script hash | `d9143ac63473b17a215d1b7484dfb6ac6b4a0005beb0e26a6ca02c96` | Payment part of every order address (`OrderScript`); its stake part is the user's own stake key |
| `order_validator_ref` | `e2ed9e953ebf98ca701fc93588d73cb9769f87b9d13712474f566a0743963e8b#0` | UTxO holding the order validator (Plutus V2) as a reference script |
| `executor_fee` | `1500000` lovelace | Part of a buy order's fixed deposit |
| `min_order_out_ada` | `1100000` lovelace | Part of a buy order's fixed deposit |
| `sell_escrow_ada` | `2600000` lovelace | A sell order's fixed deposit |
| `pool_nft_policy` | `63f947b8d9535bc4e4ce6919e3dc056547e8d30ada12f29aa5f826b8` | Policy of the NFT that marks each token's bonding-curve pool |
| Bonding-curve address (`BondingCurveScript`) | `addr1xxg94wrfjcdsjncmsxtj0r87zk69e0jfl28n934sznu95tdj764lvrxdayh2ux30fl0ktuh27csgmpevdu89jlxppvrs2993lw` | Where every token's pool UTxO sits |

A buy order locks `ada_input + executor_fee + min_order_out_ada`. The two env names do not describe the split: in the fills observed on chain, the user received 1.5 ADA back with the tokens, and the batcher kept the rest of the deposit plus a percentage of the trade. The batcher sets that percentage off-chain and the order does not fix it: it was 1.3% in the fills observed in December 2026 and 1% in earlier ones, and it may change.

Only the `mainnet` profile is configured; no other profile binds these values.

## Important considerations

- **Order submissions are script-free.** `place_buy_order` and `place_sell_order` are plain payments to the order validator address with an inline datum — no validator runs. The script only fires when the batcher fills or the user cancels.
- **Per-user order address.** `OrderScript` is `(payment = order validator script, stake = user's own stake key)`. Because the stake side changes per user it cannot live in env — callers must pass the concrete bech32 per call as the `orderscript` party.
- **Per-launch token policy.** `launch_token` requires a parameterised minting policy (new policy id for every token). The caller must apply the seed outref to the on-disk template off-chain and pass both the resulting `token_policy` (script hash) and `token_script` (CBOR) per call.
- **Address enums (tx3 0.23).** `OrderDatum.owner_addr` is modelled with proper Cardano-shaped enums — `PlutusAddress(Credential, OptionalStake)`, `Credential::PubKey/Script`, `StakingCred::Hash`, `OptionalStake::Some/None` — built inline by the shared `owner_address(pkh, stake_key)` fn. (Earlier versions used a chain of single-field structs to dodge an arg-encoding bug; self-describing args (#343) fixed it.)
- **Derived amounts (tx3 0.23).** The verifiable escrow/supply figures are now computed on-chain via `+`/`-` (#339/#340): buy escrow = `ada_input + executor_fee + min_order_out_ada`, sell escrow = `executor_fee + min_order_out_ada`, curve supply = `token_emission - initial_buy_tokens`. Independent min-ADA/fee/curve figures (`pool_seed_ada`, `launch_fee_ada`, `ada_cap_thresh_for_pool`, …) are not derivable on-chain and stay caller params. The exponential curve figures themselves (`ada_input`, `initial_buy_tokens`) stay caller-computed off-chain — tx3 lacks `exp`/fixed-point math.
- **Direction marker fixed at 1.** `OrderAmount.direction` is hardcoded to `1` (exact-input variant). The `direction=0` "buy-with-output" mode is not implemented.
- **Pool spends not implemented.** Buy/sell fills against the bonding curve are done by the snek.fun batcher and require the permitted-executor signature + dynamic input/output indices — they cannot be modelled in tx3 today.

## Caller preparation

### `place_buy_order`

| Parameter | Source |
|---|---|
| `orderscript` party | Bech32 of `(order validator script + user's stake key)`. Must be assembled per user. |
| `user_pkh`, `user_stake_key` | Raw 28-byte hashes from the user's wallet, also embedded in the datum's nested owner address. |
| `token_policy`, `token_name` | The token information the user is buying (queried from snek.fun for that pool). |
| `ada_input` | Lovelace the batcher may spend on tokens (caller chooses based on slippage tolerance). |
| `deadline_ms` | Unix millis after which the batcher rejects the order. |

The escrow total (`ada_input + executor_fee + min_order_out_ada`) and the ADA asset id (`""`/`""`) are now computed on-chain, so callers no longer pass `total_escrow_ada` or an `empty_bytes` placeholder.

### `place_sell_order`

Same as `place_buy_order`, with a `token_amount` for the quantity being sold instead of `ada_input`. The escrow ADA (`executor_fee + min_order_out_ada` = 2 600 000 lovelace) is derived on-chain, so callers don't pass it.

### `cancel_order`

| Parameter | Source |
|---|---|
| `order_utxo: UtxoRef` | The order UTxO to reclaim. The user must also have a separate pure-ADA UTxO available for fees and collateral. |

### `launch_token`

The most parameter-heavy transaction. The caller precomputes everything off-chain.

| Parameter | Source |
|---|---|
| `seed_utxo`, `seed_tx`, `seed_idx` | A spendable UTxO from the creator's wallet — used to parameterise the token policy and as the input to the pool NFT mint redeemer. |
| `token_policy`, `token_script` | Apply the on-disk token mint template (`investigation/scripts/token_mint.v3.template.cbor.hex`) to the seed outref. The resulting blake2b-224 hash is `token_policy`; the applied CBOR is `token_script`. |
| `pool_nft_name` | 32-byte hash the pool NFT policy expects, derived from `(seed_outref_tx, seed_outref_idx)`. |
| `metadata_nft_name` | Asset name of the metadata NFT (raw bytes). |
| `meta: LaunchMetadata` | Metadata record (#343): `{ ticker, logo_cid, description, launch_type, socials: { twitter, discord, telegram, website }, version }` — bytes fields hex-encoded. Passed as a self-describing struct arg. |
| `author: PoolAuthor` | Creator address parts `{ pkh, skh }`, recorded in the metadata datum. Self-describing struct arg. |
| `pool_witness_pkh` | Pool authority PKH, recorded in the pool datum. |
| `ada_cap_thresh_for_pool` | Per-pool graduation threshold (close to `18_188_400_000` ± per-launch jitter). |
| `launch_fee_ada` | Fee paid to the snek.fun collector (observed = 1 825 000). |
| `metadata_min_ada`, `creator_min_ada`, `pool_seed_ada` | Min-ADA values for the metadata, creator, and pool outputs. |
| `initial_buy_tokens` | The creator's "dev buy". The bonding-curve seed (`token_emission - initial_buy_tokens`) is derived on-chain, so `curve_tokens_remaining` is no longer a param. |

The `meta` and `author` records are passed in the tagged self-describing form, e.g.:

```json
"author": { "struct": { "constructor": 0, "fields": [
  { "bytes": "<creator_pkh>" }, { "bytes": "<creator_stake_key>" } ] } }
```

See [`invoke-args/launch_token.json`](invoke-args/launch_token.json) for the full `meta` example.

Token policy application snippet (Python):

```python
import hashlib
tpl = bytes.fromhex(open('investigation/scripts/token_mint.v3.template.cbor.hex').read())
seed_tx  = bytes.fromhex('<your seed tx hash>')   # 32 bytes
seed_idx = 0                                       # 0..23
applied  = tpl[:475] + seed_tx + bytes([seed_idx]) + tpl[475+33:]
policy   = hashlib.blake2b(b'\x03' + applied, digest_size=28).hexdigest()
# feed `applied.hex()` as token_script and `policy` as token_policy
```

## References

- **Smart contracts:** PlutusV2 order validator (reference script at `e2ed9e953ebf98ca701fc93588d73cb9769f87b9d13712474f566a0743963e8b#0`) + PlutusV2 bonding curve & pool NFT policy + PlutusV3 per-launch parameterised token mint. Source closed; on-chain shapes reverse-engineered.
- **Homepage / app:** [snek.fun](https://snek.fun/)
- **Docs:** [docs.snek.fun](https://docs.snek.fun/getting-started/introduction)
- **Migration target on graduation:** [Splash DEX](https://splash.trade/)
- **Research notes:** [`investigation/snek-fun-research.md`](./investigation/snek-fun-research.md)

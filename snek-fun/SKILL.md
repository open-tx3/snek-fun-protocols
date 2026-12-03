---
name: snek-fun
description: Prepares unsigned snek.fun transactions that place an order to buy or sell a launched token on its bonding curve, cancel the user's own unfilled order, or launch a new token; use when the user wants to buy or sell a snek.fun token, get back the funds of an order that was not filled, or launch a token on snek.fun.
license: Apache-2.0
revision: 1
dependencies:
  - id: wallet-address
    description: The user's own base address (a payment key and a stake key) on the deployment's network, copied from their wallet. It becomes the User party, and its two key hashes fill user_pkh and user_stake_key, or creator_pkh and creator_stake_key for a launch.
    required_for: [place_buy_order, place_sell_order, cancel_order, launch_token]
  - id: order-address
    description: The user's order address on the deployment's network, whose payment part is the order validator script (the script held in the deployment's order_validator_ref UTxO) and whose stake part is the user's own stake key. Built from those two hashes, or copied from the user's earlier snek.fun order and checked against them. It becomes the OrderScript party.
    required_for: [place_buy_order, place_sell_order]
  - id: token-pool
    description: The token's live bonding-curve pool, read from a chain explorer or the token's snek.fun page at the time of preparation. A UTxO at the deployment's bonding-curve address holding a pool NFT under the deployment's pool_nft_policy, whose datum names the token's policy id and asset name as its base asset.
    required_for: [place_buy_order, place_sell_order]
  - id: token-balance
    description: How many base units of the token the user's wallet holds, read from their wallet or a chain explorer.
    required_for: [place_sell_order]
  - id: open-order
    description: The user's unfilled order, as the transaction hash and output index of its UTxO at their order address, with its decoded datum, read from a chain explorer or the user's snek.fun order history.
    required_for: [cancel_order]
  - id: current-time
    description: The current time as POSIX milliseconds, read from the consumer, the chain tip or the user.
    required_for: [place_buy_order, place_sell_order]
  - id: launch-parameters
    description: The complete per-launch parameter set (seed UTxO, the parameterised token minting script and its policy id, the pool NFT name, the pool witness key hash, the pool's graduation threshold and every pre-summed ADA and token amount), produced by snek.fun's launch tooling for this exact seed.
    required_for: [launch_token]
---
# snek.fun

## Purpose

snek.fun is a fair-launch token launchpad on Cardano. Every token launched
on it trades on its own bonding-curve pool, where the price rises as tokens
are bought, until the token graduates: its liquidity moves to a DEX and the
pool stops trading. Users do not trade with the pool directly. They lock a
request at their own order address, and snek.fun's batcher (the permitted
executor) later fills it against the pool and pays the result to the user.

The transactions you prepare place, cancel or launch; fills happen later,
outside this protocol:

- `place_buy_order`: lock ADA in an order so the batcher buys a token for the user.
- `place_sell_order`: lock tokens, with a fixed amount of ADA, in an order so the batcher sells them for ADA.
- `cancel_order`: return the user's own unfilled order to their wallet.
- `launch_token`: mint a new token and its metadata NFT, seed its bonding-curve pool, publish its metadata and pay the launch fee.

## Before you start

1. Pick the transaction from what the user asks:
   - "buy", "ape into", "get some" of a token → `place_buy_order`.
   - "sell", "dump", "take profit" on a token → `place_sell_order`.
   - "cancel my order", "my order was not filled", "get my ADA back from
     an order" → `cancel_order`.
   - "launch", "create", "mint" a new token → `launch_token`; read step 6
     first.
2. Identify the token by its policy id and asset name. Many tokens share a
   ticker, so a ticker or a name alone is not enough: confirm the policy id
   with the user. Never pick a token for the user, and give no advice on
   whether to buy or sell.
3. For a buy or a sell, check that the token still trades on its bonding
   curve (dependency `token-pool`). If you find no live pool for it, the
   token has graduated or was not launched here: say so and stop, because
   the batcher will not fill the order.
4. Check every address the user gives against the deployment's network,
   which the consumer states. If an address belongs to another network, say
   so and stop; never switch networks to fit the address. The user's
   address must be a base address with both a payment key and a stake key:
   the order records both and pays the result back to them. A script
   address, an enterprise address without a stake part, or a stake address
   cannot be used.
5. Before preparing a buy or a sell, tell the user that the order sets no
   price limit: they receive whatever the bonding curve gives when the
   batcher fills it, after snek.fun's fees, and that can be much less than
   the price they see now if others trade first. Prepare it only if they
   accept that.
6. Before preparing `cancel_order` or `launch_token`, tell the user what
   this protocol version cannot do, and prepare one only if they still ask
   for it:
   - `cancel_order` does not list the owner's key as a required signer.
     The cancels of snek.fun orders seen on chain do, so the order
     validator may reject this one when it is submitted. If it is rejected, the user can
     cancel the order in snek.fun's app.
   - `launch_token` mints under two scripts, the new token's and the pool
     NFT's, but carries no collateral input, leaves out the pool NFT's
     script and attaches the token's script under the wrong Plutus
     version. The network will reject it as prepared. Tell the user to
     launch through snek.fun's app.

## Units

- **Lovelace.** Every ADA amount is in lovelace, a whole number:
  1 ADA = 1,000,000 lovelace. Convert what the user says ("69 ADA" is
  `69000000`) and repeat it back in both units before preparing.
- **Token amounts.** `token_amount`, `initial_buy_tokens` and
  `curve_tokens_remaining` count the token's base units. snek.fun's token
  metadata records no decimals, so take the base-unit count from the user's
  wallet or a chain explorer. If the wallet shows the amount with decimals,
  ask the user for the raw base-unit count; never convert with a guessed
  number of decimals.
- **Pre-summed amounts.** The protocol cannot add or multiply its own
  values, so you compute the sums it needs:
  `total_escrow_ada = ada_input + executor_fee + min_order_out_ada`, using
  the deployment's `executor_fee` and `min_order_out_ada`. A launch takes
  its ADA and token amounts already summed in its parameters.
- **Time.** `deadline_ms` is POSIX milliseconds (seconds × 1,000).
- **Hex.** Every `Bytes` argument is hex without a prefix. Key hashes and
  policy ids are 28 bytes (56 hex digits) and transaction hashes 32 bytes
  (64 hex digits). An asset name is the hex of its text: "Dixie" is
  `4469786965`. `empty_bytes` is always the empty string.
- **UTxO references.** `order_utxo` and `seed_utxo` are written
  `<tx hash>#<output index>`.
- The network fee is in lovelace, chosen by the resolver, and appears in
  the summary.

## Argument preparation

Common to `place_buy_order` and `place_sell_order`:

- `User` (party): the user's own address (dependency `wallet-address`). It
  pays the order and receives the change.
- `OrderScript` (party): the user's order address (dependency
  `order-address`). Its payment part must be the order validator script
  held in the deployment's `order_validator_ref` UTxO, and its stake part
  must be the same stake key as `user_stake_key`. Check both parts before
  using it: ADA sent to an address with another payment part is out of
  reach of the batcher and of `cancel_order`.
- `user_pkh`: the payment key hash of the user's address, hex.
- `user_stake_key`: the stake key hash of the user's address, hex. The
  order records both hashes as its owner; the batcher pays the result to
  the address they form, so both must come from `User`.
- `token_policy`, `token_name`: the token's policy id and asset name, hex,
  as the pool's datum names them (dependency `token-pool`).
- `empty_bytes`: the empty string. It encodes ADA's asset id in the order.
- `deadline_ms`: the current time (dependency `current-time`) plus
  300,000 (five minutes). The order's datum calls this field a deadline,
  but the orders snek.fun's own app places carry a time within minutes of
  their placement, and the batcher has filled orders after that time
  passed. Do not present it to the user as an expiry or a protection.

The deployment supplies the order fields `executor_fee` (the batcher's
fee), `min_order_out_ada` (the ADA returned with the result),
`sell_escrow_ada` and `permitted_executor`, the order validator reference
`order_validator_ref`, the curve constants, and the parties
`BondingCurveScript`, `MetadataScript` and `FeeAddress`. Never ask the user
for them. If you cannot read `executor_fee` and `min_order_out_ada` from
the deployment, say so and stop instead of preparing a buy. The resolver
selects the user's UTxOs and computes the fee.

### `place_buy_order`

- `User`, `OrderScript`, `user_pkh`, `user_stake_key`, `token_policy`,
  `token_name`, `empty_bytes`, `deadline_ms`: as above.
- `ada_input`: the lovelace the batcher spends buying the token. Ask the
  user how much ADA they want to spend.
- `total_escrow_ada`: `ada_input + executor_fee + min_order_out_ada`, the
  ADA the order locks. For example, with an `executor_fee` of 1,500,000 and
  a `min_order_out_ada` of 1,100,000, spending 69 ADA locks 71,600,000
  lovelace. Show the user the amount spent, the batcher's fee, the ADA
  returned with the tokens and the total, each in ADA.

The user's address must hold `total_escrow_ada`, the network fee, and
enough ADA to carry back any other tokens their change returns.

### `place_sell_order`

- `User`, `OrderScript`, `user_pkh`, `user_stake_key`, `token_policy`,
  `token_name`, `empty_bytes`, `deadline_ms`: as above.
- `token_amount`: how many base units of the token to sell. Ask the user;
  it must not exceed what their wallet holds (dependency `token-balance`).

The order locks `token_amount` of the token and the deployment's
`sell_escrow_ada`, which covers the batcher's fee and the ADA returned
with the result; you do not pass it. The user's address must hold the
tokens, that ADA and the network fee.

### `cancel_order`

- `order_utxo`: the order's UTxO as `<tx hash>#<index>` (dependency
  `open-order`). Check it is still unspent, that it sits at the user's
  order address, and that its datum's owner key hash (the last field, and
  the payment key in the owner address) is the payment key hash of the
  user's address. If any check fails, say so and stop: an order that was
  filled is gone, and only its owner can cancel it.
- `User` (party): the order owner's own address (dependency
  `wallet-address`). It receives the refund and the change, pays the fee,
  and must hold a separate UTxO with only ADA for collateral.

The deployment supplies the order validator's reference script through
`order_validator_ref`. The order address is not a parameter here.

### `launch_token`

Prepare it only when the user asks after hearing step 6 of "Before you
start". Every value comes from the launch parameters (dependency
`launch-parameters`); never compute, derive or default any of them, and
ask for each one that is missing. The token's minting script is
parameterised by the seed UTxO, so every value below belongs to exactly one
seed.

#### Identity and minting

- `User` (party): the creator's own address (dependency `wallet-address`).
  It pays the launch, holds the seed and receives the creator's tokens and
  the change.
- `seed_utxo`: the seed UTxO at the creator's address, as
  `<tx hash>#<index>`. The transaction spends it.
- `seed_tx`, `seed_idx`: the same seed's transaction hash and output index.
- `token_policy`: the policy id of the token minting script applied to the
  seed.
- `token_script`: that applied script, CBOR in hex.
- `token_name`: the new token's asset name, hex.
- `metadata_nft_name`: the asset name of its metadata NFT under the same
  policy, hex.
- `pool_nft_name`: the pool NFT's asset name for this seed, hex.

#### Metadata

- `ticker`, `description`, `logo_cid` (the logo's IPFS CID), `twitter`,
  `discord`, `telegram`, `website`: the hex of their text; an unused social
  is the empty string. Ask the user for the text and confirm it.
- `launch_type`: the launch type from the parameters.
- `metadata_version`: the metadata version from the parameters.

#### Pool

- `creator_pkh`, `creator_stake_key`: the payment and stake key hashes of
  the creator's address.
- `pool_witness_pkh`: the pool's witness key hash.
- `ada_cap_thresh_for_pool`: the pool's graduation threshold, in lovelace.

#### Amounts

- `launch_fee_ada`: the launch fee, in lovelace.
- `metadata_min_ada`, `creator_min_ada`: the ADA carried by the metadata
  output and the creator's token output, in lovelace.
- `pool_seed_ada`: the ADA that seeds the pool, in lovelace.
- `initial_buy_tokens`: the tokens the creator receives, in base units.
- `curve_tokens_remaining`: the tokens deposited at the pool, in base
  units. With `initial_buy_tokens` it must add up to the deployment's
  `token_emission`.
- `empty_bytes`: the empty string.

The deployment supplies the pool NFT policy, the curve constants, the
permitted executor, the factory witness and the parties
`BondingCurveScript`, `MetadataScript` and `FeeAddress`.

## External dependencies

- `wallet-address`: the user's own base address. You cannot see their
  wallet. When they cannot give it, say: "I can't see your wallet, so I
  need your address to prepare this. Copy it from your wallet's receive
  screen; it must be an address with a stake key on this network."
- `order-address`: the user's order address. When you can neither build it
  nor check it, say: "I need your snek.fun order address, which pairs the
  order script with your own stake key, and I can't build or check it
  here. Please share the address of one of your earlier snek.fun orders so
  I can check it before using it."
- `token-pool`: the token's live pool. When you cannot read it, say: "I
  can't confirm this token still trades on its snek.fun bonding curve.
  Please share the token's snek.fun page or its policy id so I can check
  before preparing an order."
- `token-balance`: how many tokens the user holds. When you cannot read
  it, say: "I can't see how many of this token you hold. Please check your
  wallet and tell me the amount in base units."
- `open-order`: the user's unfilled order. When you cannot read it, say:
  "I need the order you want to cancel. Please share its transaction hash
  and output index from your snek.fun order history or a chain explorer."
- `current-time`: the current time. When you cannot read it, say: "I need
  the current time to fill in the order. Please tell me the current date
  and time with its time zone."
- `launch-parameters`: the full launch parameter set. When it is
  incomplete, say: "Launching a token needs every parameter from snek.fun's
  launch tooling for your chosen seed, and I can't derive them. Please
  provide the missing values: <list>."

If preparation fails because inputs cannot be found or funds are short,
say: "Your address doesn't hold enough ADA (or tokens) for this
transaction plus the network fee, or its funds aren't visible to the
resolver yet."

## After preparation

The consumer returns an unsigned transaction and a summary decoded from
those exact bytes. Tell the user what it shows:

- For `place_buy_order`: one output to the user's order address carrying
  `total_escrow_ada`, with an inline datum recording the user's key hashes
  as owner, ADA as the input asset, the token as the output asset, the
  amount to spend, the ADA returned, the batcher's fee and key, and the
  time; a change output back to the user; the network fee. No script runs
  and nothing is minted.
- For `place_sell_order`: the same, with the tokens and `sell_escrow_ada`
  in the order output, the token as the input asset and ADA as the output
  asset.
- For `cancel_order`: the order UTxO spent with the cancel redeemer, the
  order validator's reference script as a reference input, a collateral
  input from the user's address, the order's whole value refunded to the
  user, the change and the network fee.
- For `launch_token`: the seed among the inputs, the pool NFT, the token
  supply and the metadata NFT minted, the metadata output, the launch fee,
  the pool output with the pool NFT and the curve's tokens, the creator's
  tokens and the change.

The summary proves what these bytes would do if signed and submitted now.
It does not prove the batcher will fill the order, at what price, or that
the token is the one the user meant. Before signing, the user must check in
their wallet that it is on the deployment's network and that the change
returns to their own address, and:

- for a buy or a sell, that the order goes to their own order address
  (the order script with their own stake key) and carries the ADA and
  tokens they agreed to;
- for `cancel_order`, that the refund goes to their own address and the
  collateral is their own UTxO;
- for `launch_token`, that every output carries the agreed amounts.

Say plainly that nothing has been signed or submitted. The user imports the
transaction into a wallet that signs unsigned transactions, reviews it,
then signs and submits it. If the wallet reports an input as already spent,
prepare it again. Until it is submitted nothing moves; after it, an order
waits for the batcher. An order still unfilled after a while can be
cancelled with `cancel_order`.

## Do not

- Do not invent or guess any value: an address, a key hash, a policy id,
  an asset name, a UTxO reference, an amount or a launch parameter. Ask, or
  read it from the source this skill names.
- Do not reuse a value from another user, another token or an example.
- Do not say the order was filled, the tokens were bought or sold, the
  token was launched, or the transaction was signed, submitted or
  completed. You prepared an unsigned transaction; the user's wallet signs
  and submits it, and the batcher fills an order later.
- Do not choose a network silently or prepare for an address on another
  network. If the network is unclear, ask.
- Do not pick a token or an amount for the user, quote an expected price
  or amount received, or give trading advice.
- Do not prepare an order for a token without a live bonding-curve pool.
- Do not build an order address with any stake key but the user's own, or
  with any payment part but the order validator script.
- Do not present `deadline_ms` as an expiry or a protection.
- Do not prepare `cancel_order` or `launch_token` without first telling
  the user what step 6 of "Before you start" says.
- Do not ask for a seed phrase, mnemonic or private key, and refuse one if
  offered.

# CYPHRDEX — AMM, CYPHR Staking and the Old → New CYPHR Exchange on XPR Network

CYPHRDEX is a non-custodial exchange for CYPHR on XPR Network, built by the Cypher Gang team and live on mainnet since
4 December 2026. Four contracts work together: the new CYPHR token, a constant-product AMM, CYPHR staking (long stakes
lower the AMM fee), and a one-way exchange from the old CYPHR to the new one.

## Quick Reference

| Item | Value |
|------|-------|
| AMM contract | `cyphrdex` |
| Staking contract | `cyphrstaking` |
| Exchange old → new CYPHR | `cyphrmigrate` |
| New CYPHR | `CYPHR@cyphrcoin`, `8,CYPHR` |
| Old CYPHR | `CYPHR@tokencreate`, `8,CYPHR`. Accepted only by `cyphrmigrate` |
| XPR | `XPR@eosio.token`, `4,XPR` |
| Pools (Dec 2026) | pool `1`: CYPHR (side A) / XPR (side B). More pairs will be added over time: always read `pools` and `tokens` |
| Alcor pool of the new CYPHR | `swap.alcor` pool `12099`, CYPHR/XPR, 0.3% (see `alcor-dex.md`) |
| Treasury (half of every swap fee) | `cyphrvault` |
| Frontend | https://cyphrdex.com (`/swap`, `/dex`, `/stake`, `/migrate`) |

`cyphrcoin` has its `owner` and `active` set to `eosio.null`: nobody can change its code or issue more. Code changes on
`cyphrdex`, `cyphrstaking` and `cyphrmigrate` need 4 of 5 signers and a 48-hour delay.

> ⚠️ **Two tokens named CYPHR.** The old and the new CYPHR share the symbol and the precision. Key every balance, edge
> and price by `symbol@contract`. The contracts accept only the CYPHR they expect.

CYPHR has 8 decimal places: `1.00000000 CYPHR` = raw `100000000`. XPR has 4: `1.0000 XPR` = raw `10000`. Memos and
table fields use **raw integer units**. Take the precision of other tokens from `cyphrdex::tokens.sym`.

---

## Reading On-Chain State

All reads are standard `get_table_rows` calls. `uint64` fields can arrive as numbers or strings: parse both, and use
BigInt for any product of two amounts.

| Contract | Table | Scope | What it holds |
|----------|-------|-------|---------------|
| `cyphrdex` | `pools` | `cyphrdex` | `id`, `token_a`, `token_b` (token ids), `reserve_a`, `reserve_b`, `total_shares`, `state` (`1` = active) |
| `cyphrdex` | `tokens` | `cyphrdex` | `id`, `contract`, `sym` (e.g. `"8,CYPHR"`) |
| `cyphrdex` | `config` | `cyphrdex` | `paused_until` (`0` = not paused), `t1`/`t2`/`t3` (fee tiers), `block_limit_bp`, `hour_limit_bp` |
| `cyphrdex` | `shares` | pool id | LP positions: `owner`, `amount` (shares), `locked_until`, `fee_owed_a`/`fee_owed_b` |
| `cyphrdex` | `deposits` | user | Liquidity deposits waiting for `addliq` |
| `cyphrdex` | `claims` | user | Amounts ready to `claim`, per `token_id` |
| `cyphrstaking` | `tiers` | `cyphrstaking` | Lock periods: `id`, `duration_sec`, `multiplier_bp`, `accepting` |
| `cyphrstaking` | `stakes` | user | Positions: `id`, `state` (`0` pending, `1` active, `2` cooldown), `amount`, `unlock_at`, `available_at` |
| `cyphrstaking` | `stakers` | `cyphrstaking` | One row per user: `long_amount`, `long_until` (fee tier input) |
| `cyphrstaking` | `config` | `cyphrstaking` | `paused_until`, `cooldown_sec` |
| `cyphrmigrate` | `pin` | `cyphrmigrate` | `mode` (`0` normal, `1` capped, `2` stopped until `stop_until`, capped after) |
| `cyphrmigrate` | `config` | `cyphrmigrate` | `tx_cap`, `daily_cap` (apply in capped mode) |

### Query Pools

```bash
curl -s -X POST https://proton.eosusa.io/v1/chain/get_table_rows \
  -d '{"code":"cyphrdex","scope":"cyphrdex","table":"pools","limit":100,"json":true}'
curl -s -X POST https://proton.eosusa.io/v1/chain/get_table_rows \
  -d '{"code":"cyphrdex","scope":"cyphrdex","table":"tokens","limit":100,"json":true}'
```

- Quote from `reserve_a` and `reserve_b` only. The LP half of each fee is kept outside the reserves.
- In a pool with CYPHR, CYPHR is always side A.
- Ids are assigned in order and never reused. Do not hard-code anything except pool `1`.

### Query an LP Position

```bash
curl -s -X POST https://proton.eosusa.io/v1/chain/get_table_rows \
  -d '{"code":"cyphrdex","scope":"1","table":"shares","lower_bound":"myaccount","upper_bound":"myaccount","json":true}'
```

### Swap Events

Each swap step emits an inline `cyphrdex::logswap` with
`owner, pool_id, quantity_in, quantity_out, fee, protocol_fee, fee_bp, reserve_a, reserve_b` (reserves after the step):

```bash
curl -s "https://proton.eosusa.io/v2/history/get_actions?account=cyphrdex&filter=cyphrdex:logswap&sort=desc&limit=20"
```

---

## DEX Swaps

> **Write budget applies.** Every action below is a chain write. Default ceiling 6 transactions per minute per account,
> one in flight, exponential backoff on failure. See
> [`safety-guidelines.md` → Network Etiquette](safety-guidelines.md#network-etiquette-do-not-spam-the-chain).

### Memo-Based Swap

Transfer the input token to `cyphrdex` with memo:

```
swap:<pool1>[,<pool2>[,<pool3>]]:<min_out>:<SYM>@<contract>:<deadline>
```

| Field | Rule |
|-------|------|
| pools | 1 to 3 distinct pool ids. Each pool must take the token arriving at it |
| `min_out` | Raw units of the output token, integer > 0 |
| `SYM@contract` | The route's output token, e.g. `XPR@eosio.token` or `CYPHR@cyphrcoin` |
| `deadline` | Unix seconds, required. Refused once the block time is past it |

The output goes to the sender in the same transaction. The sender needs a balance row for the output token: add
`<token>::open` to the same transaction the first time.

```bash
# Buy CYPHR with 100 XPR on pool 1: at least 4,200 CYPHR, valid for 2 minutes
proton transaction:push '{"actions":[
 {"account":"cyphrcoin","name":"open","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"owner":"myaccount","symbol":"8,CYPHR","ram_payer":"myaccount"}},
 {"account":"eosio.token","name":"transfer","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"from":"myaccount","to":"cyphrdex","quantity":"100.0000 XPR","memo":"swap:1:420000000000:CYPHR@cyphrcoin:<now+120>"}}]}'

# Sell 1,000 CYPHR for at least 21 XPR
proton action cyphrcoin transfer \
  '["myaccount","cyphrdex","1000.00000000 CYPHR","swap:1:210000:XPR@eosio.token:<now+120>"]' \
  myaccount@active
```

### Output Calculation (Constant Product)

The fee is taken from the input of every step, at the **sender's** fee tier. Nothing is deducted from the output.

```typescript
// Raw integer units throughout
function swapStep(amountIn: bigint, reserveIn: bigint, reserveOut: bigint, feeBp: bigint): bigint {
  let fee = (amountIn * feeBp + 9999n) / 10000n;   // rounded up
  if (fee < 2n) fee = 2n;                            // minimum fee: 2 raw units
  if (amountIn <= fee) throw new Error('swap amount does not cover the fee');
  const inEff = amountIn - fee;
  return (inEff * reserveOut) / (reserveIn + inEff); // rounded down
}
// Selling side A: reserveIn = reserve_a, reserveOut = reserve_b. Buying side A: the reverse.
// Multi-pool: feed each step's output into the next step.
```

Test vectors from real mainnet swaps at 200 bp:

| Reserves before (CYPHR raw / XPR raw) | In | Out |
|---|---|---|
| `8761150074307300` / `20000000000` | `100.0000 XPR` | `4292.75319150 CYPHR` |
| `8760720798988150` / `20000980000` | `1000.00000000 CYPHR` | `22.3734 XPR` |

### Fee Tiers

The fee depends on how much new CYPHR the sender holds in unexpired `cyphrstaking` locks of at least 365 days:

| CYPHR in 365-day locks | Fee |
|---|---|
| below `t1` (10,000,000) | 2% (`200`) |
| from `t1` (10,000,000) | 1% (`100`) |
| from `t2` (25,000,000) | 0.75% (`75`) |
| from `t3` (50,000,000) | 0.5% (`50`) |

Half of every fee goes to `cyphrvault`, half to liquidity providers.

To find your tier, read your `cyphrstaking::stakers` row and use
`locked = now < long_until ? long_amount : 0`. The `fee_bp` in your own last `logswap` shows the tier actually applied.
When `long_until` passes, the DEX counts **0** for the whole `long_amount` until someone calls
`cyphrstaking::refreshlong(owner)`, which recounts the locks that remain. Anyone can call it.

### Price Limits

| Limit | Value | Refusal |
|-------|-------|---------|
| Per block, against the pool price at the start of the block | 10% (`block_limit_bp` 1000) | `price moves more than the block limit` |
| Per hour, against an anchor price refreshed every 60 minutes | 50% (`hour_limit_bp` 5000) | `price moves more than the hourly limit` |

- A trade that moves the price back toward the reference price is always allowed.
- Under the 10% block limit one block can take about 4.88% of the input reserve. Split larger orders across blocks.
- `0` in `config` means the default value.

### Check Before Sending

1. `config.paused_until` is `0` or in the past.
2. Every pool on the route has `state` = `1`.
3. Simulate with `compute_transaction`. A refused swap reverts the whole transaction; your slippage limit belongs in
   the last step's `min_out`.

---

## Liquidity Provision

Pools and accepted tokens are listed by the CYPHRDEX team; there is no permissionless pool creation. The first
liquidity of a new pool comes from its creator.

### Add Liquidity

One transaction: announce the maximums with `addprep`, deposit both sides with memo `deposit:<pool_id>`, then `addliq`.

```bash
proton transaction:push '{"actions":[
 {"account":"cyphrdex","name":"addprep","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"owner":"myaccount","pool_id":1,"max_a":"44000.00000000 CYPHR","max_b":"1000.0000 XPR"}},
 {"account":"cyphrcoin","name":"transfer","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"from":"myaccount","to":"cyphrdex","quantity":"44000.00000000 CYPHR","memo":"deposit:1"}},
 {"account":"eosio.token","name":"transfer","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"from":"myaccount","to":"cyphrdex","quantity":"1000.0000 XPR","memo":"deposit:1"}},
 {"account":"cyphrdex","name":"addliq","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"owner":"myaccount","pool_id":1,"min_shares":<min>,"deadline":<now+120>}}]}'
```

- Shares minted: `min(a × total_shares / reserve_a, b × total_shares / reserve_b)`. The surplus of either side is sent
  back in the same transaction.
- One deposit per account and pool. `canceldep(owner, pool_id)` moves it to `claims` at any time. After 24 hours anyone
  can call `refunddep(owner, pool_id)`, which sends it straight back to the owner.

### Earn and Collect Fees

The LP half of each fee accrues per share outside the reserves; it does not compound. `collect(owner, pool_id)` moves
the earned fees to `claims` without touching the liquidity.

### Remove Liquidity

`removeliq(owner, pool_id, shares, min_a, min_b, deadline)` burns shares for their part of both reserves and moves the
amounts and any earned fees to `claims`. `claim(owner, token_id)` then pays each token. All three fit in one transaction:

```bash
proton transaction:push '{"actions":[
 {"account":"cyphrdex","name":"removeliq","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"owner":"myaccount","pool_id":1,"shares":<shares>,"min_a":<min_a>,"min_b":<min_b>,"deadline":<now+120>}},
 {"account":"cyphrdex","name":"claim","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"owner":"myaccount","token_id":<token_a_id>}},
 {"account":"cyphrdex","name":"claim","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"owner":"myaccount","token_id":<token_b_id>}}]}'
```

- `removeliq`, `collect`, `claim`, `canceldep` and `refunddep` work at all times, including while the DEX is paused.
- `lockliq(owner, pool_id, until)` is an optional, voluntary lock of your own shares, for example to prove locked
  liquidity. It can only be extended, at most 10 years ahead. `removeliq` refuses locked shares.

---

## CYPHR Staking

Stake new CYPHR for a lock period and earn new CYPHR from scheduled emissions. Rewards float: they are shared by weight
(`amount × multiplier`) and capped at 10% a year per unit of weight.

### Tiers (read `cyphrstaking::tiers`)

| Tier id | Lock | Multiplier | Max APR |
|---|---|---|---|
| `0` | flexible | 0.5× | 5% |
| `1` | 30 days | 1× | 10% |
| `2` | 90 days | 1.25× | 12.5% |
| `3` | 180 days | 1.5× | 15% |
| `4` | 270 days | 2× | 20% |
| `5` | 365 days | 2.5× | 25%; also counts for the DEX fee tiers |

### Stake

`prepare`, then a transfer with memo `stake`, in one transaction:

```bash
proton transaction:push '{"actions":[
 {"account":"cyphrstaking","name":"prepare","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"owner":"myaccount","tier_id":5,"quantity":"1000.00000000 CYPHR"}},
 {"account":"cyphrcoin","name":"transfer","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"from":"myaccount","to":"cyphrstaking","quantity":"1000.00000000 CYPHR","memo":"stake"}}]}'
```

- The transfer must equal the prepared quantity and arrive within 10 minutes. A prepared stake without its transfer is
  dropped with `cancel(owner)`, or replaced by the next `prepare` after 10 minutes.
- Each stake is a separate position with its own lock, up to 200 per account.

### Claim, Unstake, Withdraw

| Action | When | Effect |
|--------|------|--------|
| `claim(owner, stake_id)` | any time | pays the reward earned so far |
| `unstake(owner, stake_id)` | after `unlock_at` | starts the cooldown (`config.cooldown_sec`, 24 h at launch); no rewards during cooldown |
| `withdraw(owner, stake_id)` | after `available_at` | pays the stake and any remaining reward |
| `exit(owner, stake_id)` | after `unlock_at` | emergency path: like `unstake`, but gives up rewards earned since the last claim |

- A pause stops new stakes and reward accrual. It never blocks `claim`, `unstake`, `exit` or `withdraw`.
- After a lock ends, anyone can call `kick(owner, stake_id)`, which moves the position to the flexible multiplier.

---

## Old → New CYPHR Exchange

Transfer old `CYPHR@tokencreate` to `cyphrmigrate`, any memo. The same amount of `CYPHR@cyphrcoin` arrives in the same
transaction, with no fee. The old tokens go to `token.burn`; there is no way back.

```bash
proton transaction:push '{"actions":[
 {"account":"cyphrcoin","name":"open","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"owner":"myaccount","symbol":"8,CYPHR","ram_payer":"myaccount"}},
 {"account":"tokencreate","name":"transfer","authorization":[{"actor":"myaccount","permission":"active"}],
  "data":{"from":"myaccount","to":"cyphrmigrate","quantity":"1000.00000000 CYPHR","memo":"upgrade"}}]}'
```

Before sending, check:

| Check | Where |
|-------|-------|
| Not stopped: `mode` ≠ `2`, or `stop_until` is in the past | `cyphrmigrate::pin` |
| When `mode` ≠ `0` (capped), the amount fits `tx_cap` and the UTC day's `daily_cap` | `cyphrmigrate::config`, `window` |
| The exchange holds at least that much new CYPHR | `cyphrcoin::accounts`, scope `cyphrmigrate` |

**In a multi-step transaction** (for example, upgrade and then swap the new CYPHR on `cyphrdex`), the exchange is a 1:1,
one-way step from `CYPHR@tokencreate` to `CYPHR@cyphrcoin`. It has no `min_out`, so put your slippage limit on a later
step. Optional check in the same transaction:
`cyphrmigrate::verify(user, quantity)` fails unless that transaction really swapped `quantity` for `user`.

---

## Protocol Parameters

| Parameter | Value |
|-----------|-------|
| Swap fee | 2% / 1% / 0.75% / 0.5% by the sender's 365-day stake |
| Fee split | 50% liquidity providers, 50% treasury `cyphrvault` |
| Minimum fee | 2 raw units of the input token |
| Max pools per swap | 3 |
| Price limit per block / per hour | 10% / 50% |
| Initial pool liquidity locked | 1,000 shares |
| Deposit refund by anyone | after 24 hours |
| Voluntary LP lock | up to 10 years |
| Staking tiers | flexible, 30, 90, 180, 270, 365 days |
| Staking reward cap | 10% a year × multiplier (max 25%) |
| Unstake cooldown | 24 hours at launch (`cyphrstaking::config.cooldown_sec`) |
| Staking positions per account | 200 |
| Old → new CYPHR | 1:1, no fee, one way |

---

## Error Handling

| Error | Cause | Resolution |
|-------|-------|-----------|
| `output is below min_out` | Price moved past your limit | Re-quote and retry |
| `price moves more than the block limit` / `… hourly limit` | Trade too large for the price limits | Split across blocks |
| `swap deadline has passed` / `deadline has passed` | Stale transaction | Use a fresh deadline |
| `open a <SYM>@<contract> balance first` | No balance row for the output token | Add `<token>::open` |
| `token is not accepted` | Wrong token, e.g. old CYPHR or a fake with the same symbol | Use the exact `symbol@contract` |
| `route step does not take this token` / `route output does not match min_out token` | Wrong pool order or output token | Fix the route |
| `swap amount does not cover the fee` | Input too small | Increase the amount |
| `unknown memo: …` / `memo must be plain ASCII` | Malformed memo | Use the formats above |
| `dex is paused` | Trading paused until `config.paused_until` | Wait; withdrawals still work |
| `pool is not active` | Pool has no liquidity yet | Use another pool |
| `token code changed: …` / `token balance below what the dex owes: …` | A token in the pool changed or misbehaved; the pool is withdraw-only | Do not trade it; withdrawals still work |
| `no deposit for this pool: call addprep first` | Deposit without `addprep` | Start with `addprep` |
| `fewer shares than min_shares` | Pool price moved | Re-quote |
| `shares are locked` | Voluntary `lockliq` still running | Wait for `locked_until` |
| `staking is paused` | New stakes paused | Wait; claims and withdrawals still work |
| `amount does not match prepare` | Transfer differs from `prepare` | Send exactly the prepared quantity |
| `stake is still locked` / `cooldown has not ended` | Too early | Wait for `unlock_at` / `available_at` |
| `a pending stake exists: transfer it or cancel it first` | Earlier `prepare` without a transfer | `cancel(owner)` or wait 10 minutes |
| `call cyphrcoin::open first` | No new CYPHR balance row | Add `cyphrcoin::open` |
| `exchange reserve is too low, try later` | Exchange out of new CYPHR | Try later |
| `exchange is stopped by the guardian` | Exchange stopped until `pin.stop_until` | Wait |
| `cautious mode: …` | Over the capped-mode limit | Smaller amount, or after 00:00 UTC |
| `old token supply data changed - exchange stopped` | Old token's supply data changed | Wait for review |
| `only CYPHR@tokencreate is accepted` | Wrong token sent to the exchange | Send old CYPHR only |
| Insufficient RAM | Account storage limit | Buy RAM via the resources portal |

---

## Resources

- **Frontend:** https://cyphrdex.com
- **Explorer:** https://explorer.xprnetwork.org/account/cyphrdex (likewise `cyphrstaking`, `cyphrmigrate`, `cyphrcoin`)
- **Contracts:** AssemblyScript with `proton-tsc`. Read the ABI with `get_abi` before building actions not shown here.

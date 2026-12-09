---
description: >-
  A primary + backup price feed selector for protocols that use Tellor data on
  EVM chains.
hidden: true
icon: staff
---

# Shepherd

This guide is for integrators who want to deploy and consume Shepherd. It is based on the finalized contracts at usingtellor@7ed2f92 (<a href="https://github.com/tellor-io/usingtellor/commit/7ed2f92eca1c3501f09e071ec60a31b2c05d9615" target="_blank">https://github.com/tellor-io/usingtellor/commit/7ed2f92eca1c3501f09e071ec60a31b2c05d9615</a>). For exhaustive edge cases and audit notes, see the in-repo Shepherd guide (<a href="https://github.com/tellor-io/usingtellor/blob/7ed2f92eca1c3501f09e071ec60a31b2c05d9615/docs/SHEPHERD.md" target="_blank">https://github.com/tellor-io/usingtellor/blob/7ed2f92eca1c3501f09e071ec60a31b2c05d9615/docs/SHEPHERD.md</a>).

Start here: why this exists

If you are building a lending market, vault, perps market, or any contract that needs a price, you usually want two things:

1. A price that comes from a system you trust (here: Tellor).
2. A way to keep serving (or safely refuse) prices when something goes wrong—stale data, a bad path, an operational incident—without your protocol inventing a number.

Tellor already gets data onto EVM chains through a bridge → bank → reader path (explained below). What many protocols still need is a stable “oracle address” their contracts can call, with:

* A primary way to read the price
* A backup way to read the price
* Clear rules for when the feed switches or refuses to answer
* Admin tools that are delayed and explicit—not silent auto-magic

Shepherd is that layer.

Think of Shepherd as a switch in front of two price sources:

* It always has one selected source (primary or backup).
* When your protocol asks for the current price, Shepherd asks only the selected source.
* If that source’s data is unusable (too old, zero, bad timestamp, etc.), Shepherd refuses the read instead of guessing.
* Moving from primary → backup (or back) is not automatic. Someone must request the switch and wait out a delay, under rules that check both sources.
* Shepherd never writes its own price. It only selects or refuses.

That design is intentional: fewer silent failures, more explicit operational control.

How this fits into the Tellor stack

You do not need to be a Tellor expert, but it helps to know the layers under Shepherd.

Tellor Layer (consensus on reports)\
→ attestations / validator set\
→ TellorDataBridge (verifies “this really came from Tellor”)\
→ TellorDataBank (stores admitted reports for query IDs)\
→ Price sources, e.g. TellorSpotSource / TellorTwapSource (read the bank for a fixed query + rules)\
→ TellorShepherd (picks which source is “live”, or refuses)\
→ Your protocol (lending, vault, adapter such as Morpho/Euler)

\
In plain language:

1. Reporters put data on Tellor Layer.
2. Someone relays attestations to your EVM chain.
3. The DataBridge checks the signatures against the known validator set.
4. The DataBank keeps a history of accepted reports for each query (e.g. ETH/USD).
5. A source contract knows _how_ to turn bank history into “the current price” (latest spot, or a TWAP window, with delays and precision).
6. Shepherd holds two of those sources and decides which one your app is allowed to use right now.

If the bridge/bank are not on your chain yet, start with <a href="https://docs.tellor.io/tellor/using-tellor-data/integrate-tellor-on-a-new-chain" target="_blank">Integrate Tellor on a New Chain</a> and <a href="https://docs.tellor.io/tellor/using-tellor-data/relay-data-to-evm-chains" target="_blank">Relay Data to EVM Chains</a>. If you only need a simple direct bank read and your risk is small, see <a href="https://docs.tellor.io/tellor/using-tellor-data/simple-integrating-existing-feeds" target="_blank">(Simple) Integrating Existing Feeds</a>. Shepherd is the next step when you want primary/backup selection and explicit refusal in front of those reads.

### What you will deploy (the short list)

For one feed (example: ETH/USD), a full user-side deployment usually looks like:

| Piece          | What it is                           | Who deploys it?                                                                                                                                                          |
| -------------- | ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| DataBridge     | Verifies Tellor attestations         | You, Tellor, or someone already on the chain — see <a href="https://docs.tellor.io/tellor/using-tellor-data/contracts-reference" target="_blank">Contracts Reference</a> |
| DataBank       | Stores relayed reports               | Same as above, or you                                                                                                                                                    |
| Primary source | e.g. TWAP reader on the bank         | You (typical)                                                                                                                                                            |
| Backup source  | e.g. Spot reader on the same bank    | You (typical)                                                                                                                                                            |
| Shepherd       | Selector in front of the two sources | You                                                                                                                                                                      |
| Your consumer  | Your market / adapter                | You                                                                                                                                                                      |

You can reuse an existing bridge and bank when they already serve your chain and query. Shepherd and its sources are almost always yours to configure, because delays, thresholds, and admin are product decisions.

\{% hint style="warning" %\} Sample numbers in deploy snippets (delays, thresholds, ages) are examples only. They are not a production risk recommendation. Choose values that match how often you relay, how stale a price your protocol can tolerate, and how you want challenge/recovery to behave. \{% endhint %\}

### Mental model: primary, backup, and “refuse”

Shepherd has:

* Two slots: `primarySource` and `backupSource`
* One mode: currently serving PRIMARY or BACKUP
* One admin (and optional pausers if you enable pause)

When your contract calls `getCurrentValue()` or `latestRoundData()`:

1. Shepherd looks at the selected source only.
2. It asks that source for price + timestamp.
3. If the answer is usable (nonzero price, sensible timestamp, not older than `maxDataAge`, and the source call didn’t fail), it returns the data.
4. If not, it reverts / refuses. It does not try the other source on the same call.

Switching sources is a separate flow:

* Challenge = move PRIMARY → BACKUP (e.g. primary looks broken or the two prices disagree beyond a threshold).
* Recovery = move BACKUP → PRIMARY (e.g. primary looks healthy again).

Anyone can request those switches, but:

* Both sources must be callable callable for the check.
* Rules about “usable” vs “deviating” must pass.
* A delay must elapse before execute.
* There is no silent auto-failover inside a user read.

That is the core product tradeoff: more operational clarity, less “mystery fallback.”

### Prerequisites before you deploy Shepherd

Work through this list once:

1. Chain & tooling — EVM chain, RPC, funded deployer, Hardhat (or equivalent). Node 22 matches the validated workflow for this commit.
2. Data path — DataBridge initialized; DataBank able to receive reports for your query ID.
3. Query — You know the Tellor query (e.g. SpotPrice eth/usd) and the `queryId` bytes32 your sources will use.
4. Precision — You pick a decimal precision (0–77). Both sources must use the same value.
5. Admin — A multisig or operational address that will own delayed config changes and unpause. Treat this as high trust.
6. Package — Contracts from the finalized commit:

bash

```
npm install github:tellor-io/usingtellor#7ed2f92eca1c3501f09e071ec60a31b2c05d9615
```

Solidity import example:

solidity

```
import { ITellorShepherd } from "usingtellor/contracts/interfaces/ITellorShepherd.sol";
```

Build reference for this checkout: Solidity 0.8.19, optimizer 200 runs, EVM Paris. Confirm that matches what your chain and tooling expect.

### Step-by-step: deploy a feed

The following assumes `bank` is already a live `TellorDataBank` address on your chain. If not, deploy/initialize bridge and bank first (see the integrate / relay docs above).

#### Step 1 — Choose primary and backup behavior

Common pattern:

* Primary: `TellorTwapSource` (smoother, windowed)
* Backup: `TellorSpotSource` (simpler latest-style read)

Both point at the same bank and usually the same query ID and same precision. They can differ in timing parameters (relay-read delay, TWAP window).

You are responsible for making sure both sources mean the same economic thing (e.g. USD per 1 whole ETH). Shepherd does not prove that for you.

#### Step 2 — Deploy the two sources

Illustrative only:

js

```
// bank, queryId, precision, admin already definedconst { ethers } = require("hardhat");
const Twap = await ethers.getContractFactory("TellorTwapSource");const Spot = await ethers.getContractFactory("TellorSpotSource");
// primary: bank, queryId, precision, relayReadDelay (seconds), twapWindow (milliseconds)const primary = await Twap.deploy(bank, queryId, precision, 60, 30000);
// backup: bank, queryId, precision, relayReadDelay (seconds)const backup = await Spot.deploy(bank, queryId, precision, 60);
await primary.waitForDeployment();await backup.waitForDeployment();
```

What those timing knobs mean at a high level:

* Relay-read delay — Sources do not use reports from “right now”; they look at bank data strictly older than this delay. That interacts with how you relay and dispute.
* TWAP window — How wide a history window the TWAP averages over (milliseconds in the constructor above).

Readers return raw data; Shepherd is what refuses stale/zero/bad timestamps for consumers that go through it.

#### Step 3 — Deploy Shepherd (factory recommended)

The factory uses CREATE2 and records provenance. Custom Morpho/Euler-style adapters in this ecosystem often require the Shepherd to come from a trusted factory—check your adapter. Direct construction also works when you do not need that.

js

```
const Factory = await ethers.getContractFactory("TellorShepherdFactory");const factory = await Factory.deploy(); // In production, prefer a known trusted factory if adapters require itawait factory.waitForDeployment();
const config = {  description: "ETH/USD",          // label only — not a proof of the asset  decimals: precision,             // must match both sources  primarySource: primary.target,  backupSource: backup.target,  admin,                           // nonzero; full admin power  minPauseDuration: 120,           // seconds; can be 0  configChangeDelay: 300,          // seconds notice for admin config changes  challengeThresholdBps: 2000,     // e.g. 2000 = 20% style deviation threshold (see guide for exact math)  challengeDelaySeconds: 30,       // wait before PRIMARY → BACKUP can execute  recoveryDelaySeconds: 90,        // wait before BACKUP → PRIMARY can execute  maxDataAge: 3600,                // seconds; older selected data → refuse read  isPausable: true,                // fixed forever at deploy};
const salt = ethers.id("ETH/USD deployment 1");// Same caller must simulate and send: salts are caller-scopedconst address = await factory.createShepherd.staticCall(config, salt);await (await factory.createShepherd(config, salt)).wait();
const shepherd = await ethers.getContractAt("TellorShepherd", address);
```

#### Step 4 — Understand the config knobs (human version)

| Knob                        | Plain-language meaning                                                                         |
| --------------------------- | ---------------------------------------------------------------------------------------------- |
| `description`               | Human label in the contract. Does not verify which asset you wired.                            |
| `decimals`                  | How fine-grained the integer price is. Both sources must agree.                                |
| Sources                     | Two contracts that implement the price-source interface. Must have code and matching decimals. |
| `admin`                     | Who can pause-related admin paths, propose config changes, and unpause.                        |
| `minPauseDuration`          | Minimum time a pause must last before unpause (if pausing is enabled).                         |
| `configChangeDelay`         | How long admin must wait after proposing source/admin/threshold/pause-duration changes.        |
| `challengeThresholdBps`     | How far primary and backup may diverge before a challenge is allowed while both look usable.   |
| Challenge / recovery delays | Mandatory waits before a permissionless switch executes.                                       |
| `maxDataAge`                | If the selected source’s timestamp is older than this, reads fail.                             |
| `isPausable`                | If false, pause cannot be used operationally; fixed at deploy.                                 |

\{% hint style="info" %\} If you remember only one thing: Shepherd will prefer refusing a price over inventing one. Size `maxDataAge` and your relay schedule so that “refuse” is rare under normal operation, but still safe under failure. \{% endhint %\}

#### Step 5 — Keep data flowing

Shepherd does not relay. If the bank stops getting fresh reports, sources eventually go stale and Shepherd starts refusing reads on the selected source. Run or rely on a relayer appropriate to your chain (see relay docs). Align:

* How often reports are relayed
* Source relay-read delays
* DataBank admission / age settings
* Shepherd `maxDataAge`

so healthy data stays readable.

### Using Shepherd from your contract

#### The two read styles

1\. Native unsigned read — `getCurrentValue()`

* Returns `(price, timestampMs)`
* Timestamp is milliseconds (Tellor-style), not seconds
* Reverts when the selected source is unusable or the instance is paused

2\. Chainlink-shaped latest read — `latestRoundData()`

* Same usability checks underneath
* Returns a signed price and `updatedAt` in seconds (`timestampMs / 1000`)
* Round metadata fields are zero sentinels; this is a latest subset, not full historical Chainlink parity
* Extremely large prices can overflow the signed path even if the unsigned path would work

#### Minimal consumer example

solidity

```
pragma solidity 0.8.19;
import { ITellorShepherd } from "usingtellor/contracts/interfaces/ITellorShepherd.sol";
contract MyMarket {    ITellorShepherd public immutable shepherd;
    constructor(address _shepherd) {        shepherd = ITellorShepherd(_shepherd);    }
    /// @notice Returns raw price and Tellor timestamp in milliseconds.    /// @dev Reverts if Shepherd refuses (pause, stale, zero, bad timestamp, source failure).    function readPrice() public view returns (uint256 price, uint256 timestampMs) {        (price, timestampMs) = shepherd.getCurrentValue();    }
    function exampleUse() external view returns (uint256) {        (uint256 price, ) = readPrice();        // Apply YOUR rules next: collateral factors, internal staleness, scaling, etc.        return price;    }}
```

Integration habits that save pain:

* Handle reverts; do not assume the oracle always returns.
* Decide whether your protocol should pause liquidations / borrows when the oracle refuses.
* Do not double-count freshness carelessly: Shepherd already enforces `maxDataAge`; your adapter may add another limit (e.g. Euler-style max staleness).
* Match decimal assumptions in your math to Shepherd/`decimals` and your token decimals.

#### Lending-adapter style examples (illustrative)

Morpho V2–style composition of two Shepherds (collateral/USD and loan/USD):

js

```
const morphoOracle = await MorphoChainlinkOracleV2.deploy(  ethers.ZeroAddress, 1, collateralShepherd.target, ethers.ZeroAddress, 18,  ethers.ZeroAddress, 1, loanShepherd.target, ethers.ZeroAddress, 6);
```

Euler-style single feed with an extra staleness parameter:

js

```
const eulerOracle = await ChainlinkOracle.deploy(  baseAsset,  quoteAsset,  shepherd.target,  3600 // consumer-side max staleness (seconds) — example only);
```

Custom adapters may require trusted-factory Shepherds and extra checks. Always follow the adapter repo you actually deploy.

### Operating Shepherd after deploy

#### Permissionless challenge / recovery

These are public functions. Rough story:

| Action            | Intent                        | High-level requirement                                            |
| ----------------- | ----------------------------- | ----------------------------------------------------------------- |
| Request challenge | Start PRIMARY → BACKUP        | Backup usable; primary unusable or prices disagree past threshold |
| Execute challenge | Finish the switch after delay | Same class of checks; full `challengeDelaySeconds` elapsed        |
| Request recovery  | Start BACKUP → PRIMARY        | Primary usable; backup unusable or prices agree                   |
| Execute recovery  | Finish recovery after delay   | Same class of checks; full `recoveryDelaySeconds` elapsed         |
| Cancel            | Drop a pending request        | Allowed when that direction is no longer eligible                 |

Important details for operators:

* Both source calls must succeed for assessment. A reverting source blocks the switch logic (mode stays put).
* “Unusable” means bad returned data (zero / timestamp / age), not “call reverted.”
* Delays are checked at request and execution; they are not a continuous on-chain movie of the condition.
* Pending switches do not by themselves stop normal reads of the current selection.

#### Pause (if `isPausable` was true at deploy)

* Admin and addresses you register as pausers can pause quickly.
* Only the current admin can unpause.
* Unpause requires you to pass the mode and source addresses you expect:\
  `unpause(expectedMode, expectedPrimary, expectedBackup)`.\
  If reality differs at execution, it reverts. That is a safety guard so you do not unpause into a selection you did not review.
* Minimum pause time is `minPauseDuration`.
* Pending source replacements block unpause; some other pending admin proposals do not.

If you deployed with `isPausable = false`, pause is not an operational tool.

#### Delayed admin changes

Only the current admin can propose, cancel, or execute:

* Replace primary/backup sources
* Transfer admin
* Change `minPauseDuration`
* Change `challengeThresholdBps`

All use `configChangeDelay`. You cannot overwrite a pending proposal; cancel and re-propose to restart the timer. Source replacement can happen while paused or live, rechecks code/decimals, and clears pending challenge/recovery state on execute.

\{% hint style="warning" %\} Admin is powerful. A wrong or inert admin address can permanently impair governance of that Shepherd. Prefer a multisig and runbooks for pause, source rotation, and unpause. \{% endhint %\}

### Suggested path for a first integration

1. Read this page once for the mental model.
2. Confirm bridge + bank + relay on your target chain (or deploy them).
3. Deploy spot/TWAP sources on a testnet bank with a known query.
4. Deploy a Shepherd with short delays for testing (still not production values).
5. Point a tiny consumer contract at it; call `getCurrentValue` / `latestRoundData` while data is healthy.
6. Intentionally stop relays or age past `maxDataAge` and confirm refusal behavior.
7. Practice challenge / recovery and admin source replacement on testnet.
8. Only then choose production delays, thresholds, admin, and adapter wiring.
9. Document who can pause, who watches staleness, and how you rotate sources.

### Where to go next

| Need                                               | Resource                                                                                                                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Full transition math, edge cases, reader semantics | <a href="https://github.com/tellor-io/usingtellor/blob/7ed2f92eca1c3501f09e071ec60a31b2c05d9615/docs/SHEPHERD.md" target="_blank">SHEPHERD.md at 7ed2f92</a> |
| Validation / release notes                         | <a href="https://github.com/tellor-io/usingtellor/blob/7ed2f92eca1c3501f09e071ec60a31b2c05d9615/docs/AUDIT-HANDOFF.md" target="_blank">AUDIT-HANDOFF.md</a>  |
| Deployed bridge/bank addresses                     | <a href="https://docs.tellor.io/tellor/using-tellor-data/contracts-reference" target="_blank">Contracts Reference</a>                                        |
| Simple bank read without Shepherd                  | <a href="https://docs.tellor.io/tellor/using-tellor-data/simple-integrating-existing-feeds" target="_blank">(Simple) Integrating Existing Feeds</a>          |
| Verify attestations yourself                       | <a href="https://docs.tellor.io/tellor/using-tellor-data/integrating-tellor-data" target="_blank">(Advanced) Integrating Tellor Data</a>                     |
| Pull path (same-tx verification)                   | <a href="https://docs.tellor.io/tellor/using-tellor-data/pull-oracle" target="_blank">Pull Oracle</a>                                                        |
| New chain bootstrap                                | <a href="https://docs.tellor.io/tellor/using-tellor-data/integrate-tellor-on-a-new-chain" target="_blank">Integrate Tellor on a New Chain</a>                |

Shepherd is the piece that turns “we have Tellor data on this chain” into “our protocol has a deliberate primary/backup price surface with explicit refusal and explicit switching.” Deploy the sources and Shepherd carefully; keep the bank fed; handle refused reads as a first-class protocol state.

```
```

<br>

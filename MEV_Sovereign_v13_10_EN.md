# MEV Sovereign — Unified Engineering Specification 13.10
**English edition · Multi-chain EVM atomic arbitrage · Arbitrum One reference**  
Base specification dated 7 November 2026. Includes the funding policy and the integration-route observation of 8 November 2026. This edition consolidates repeated explanations and retains the source section and requirement identifiers. The Arabic master is the reference for resolving translation discrepancies.

**Engineering status.** The core is specified for implementation. Twelve official source snapshots were pinned. Limited library and fixture tests are recorded in §§23–24. The production executor has no demonstrated end-to-end integration, independent audit or live profitability result. A read-only chain observation is recorded in §1. An acceptance test described in this document is a requirement until its result is attached to the exact software revision.

> Revision dated 14 November 2026 — the 13.9 review findings are addressed in their owning sections. Status SPEC_UPDATED. Historical test results and executor implementation status are unchanged. Dependency pins, deployments and acceptance-test execution remain build deliverables.

## 1. Objective, scope and design decisions

Borrow one asset, swap through two to four pools, repay the lender and transfer the permitted surplus in one atomic transaction. GMX supplies read-only market signals. Liquidations, persistent debt, GMX orders and JIT liquidity provision fall outside the execution scope. Use existing price differences without deception or deliberately targeting third parties. Make trading decisions off-chain and enforce spending, repayment and recipient restrictions on-chain. Fail closed on uncertainty. Security and loss-limit trips require human review.

The primary contract is QuadArbExecutor. Venue adapters cover validated deployments of V2/V3 and Camelot. Tokens are graph vertices and pools supply directed edges. Keep an externally configured, versioned registry. Choose the funding source before final simulation. Uniswap V3 flash is disabled pending separate adapter acceptance. A swap callback and a flash callback have different settlement rules. Treat 40/110/250 ms age thresholds and a 45 ms latency budget as measurement hypotheses. Enable bidding only after verifying the ordering policy actually deployed and validating the cost model.

### Multi-chain execution scope

**Owner decision, 14 November 2026.** Build the specified system as one coordinated release for three EVM networks, namely Arbitrum One (42161), Base (8453) and Optimism / OP Mainnet (10). Begin preparation for the initial Arbitrum One and Base rollout immediately, with Optimism infrastructure prepared in parallel. Develop the network profiles, adapters, routing, sizing, simulation, executor, monitoring and specified supporting modules in parallel against shared versioned interfaces. B01–B08 describe deliverables and integration dependencies. Historical deferrals apply to activation and acceptance; independent component development can proceed concurrently. Qualify each component before enabling it. Each atomic cycle executes entirely within one network.

**Opportunity-specific loan size.** For each opportunity, compare feasible lender, route and amount combinations on one snapshot. Bound the search by eligible lender liquidity, asset caps, executable pool depth, risk limits and decision time. Use the integer net-return objective and search guarantees in §25, including price impact, fees, gas and repayment. Re-simulate the selected exact amount before signing. A loan cap is an upper bound. If no amount clears the economic and contract profit floors, skip the opportunity. Acceptance: vary pool depth or funding capacity to produce different selected amounts, verify cap enforcement and reject a case where every feasible size is unprofitable. Test on all three profiles.

The core supports concurrent EVM networks. Arbitrum One is the first integration reference. Each network has a versioned profile specifying chain_id, executor and lender deployments, native gas asset, fee and finality models, state source and data-health policies. Qualify each deployment and asset before activation. Each loan, swap cycle and repayment completes in one transaction on one chain. Cross-chain price differences may be recorded as observations only.

**Assets, venues and pools.** Identify assets by (chain_id, token_address) and pools by (chain_id, pool_address). Record each venue deployment, version, factory, pricing adapter and fee rule. Distinguish native, wrapped and bridged assets. Maintain an independent directed graph per network. Preserve parallel pools for the same pair even within one venue. Discover two- to four-hop cycles within or across venues on the same chain. Tokens may repeat, pools may not. Close in the exact borrowed asset.

**State and budgets.** Each network has independent feed cursors, snapshots, rollback history and fee limits. Bind lender, pools, simulation, signed decision and executor to the same chain. Lease nonces by chain and wallet. Account for gas in native units. Convert losses and reservations conservatively to an explicitly configured common risk unit before atomically enforcing the aggregate cross-chain cap. Reject when valuation is unavailable. Later references to Nitro and Arbitrum fees apply to the Arbitrum profile. Apply the funding register, including Sharia review, independently to each deployment and asset.

**Build acceptance.** B01/B02 deliver network profiles and chain-scoped identifiers. B03/B06 verify state, signing and reconciliation isolation. B04/B05 verify execution and cycle discovery. Add the following cases to G1/G2. Track configuration, fork evidence and live admission separately by network, venue, pool and lender.

| ID | Acceptance condition |
|---|---|
| MC01 | Same-symbol tokens on two networks have different decimals. Accounting uses the correct asset identity and units. |
| MC02 | Identical contract address on two chains. Registry keys, caches, snapshots and simulation certificates remain independent. |
| MC03 | Preserve parallel pools for one pair across two venues and two fee tiers. Match each pool's quote to its own reference on identical state. |
| MC04 | Discover valid two-, three- and four-hop cycles, including three assets across two venues. Reject repeated pools. |
| MC05 | Reject a foreign-chain lender, hop, state reference or signing domain before signing. |
| MC06 | A gap or reorg on one network invalidates affected certificates. The other continues when its dependencies are independent. |
| MC07 | Exercise two different fee models. Count execution and data charges once and verify conversion to the common risk unit. |
| MC08 | Same wallet and nonce on two networks. Leases reconcile independently and concurrent attempts respect the aggregate cap. |
| MC09 | Multi-chain integration requires a full cycle on the actual executor on pinned forks of all three target EVM networks. Record block number/hash, lender and asset deployment, venue and pools on each. |
| MC10 | On each network proposed for admission, from identical initial state accept the measured surplus as the profit floor and revert at one raw unit higher. Verify repayment, balances and allowances. |

Status: build requirements. The recorded Arbitrum observation below is read-only evidence for that network. Document an independent integration route on both Base and Optimism using that network's deployments and a pinned block. Live broadcast on each network remains subject to its activation gates.

### Mandatory network profiles — 13.10

B02 delivers one NetworkProfile type with three independent instances. Fields include chainId, genesisHash, trustedCheckpoint, nodeClient/commit/imageDigest, executionSpecId, activationSchedule, stateTransport, cursorSchema, orderingPolicy, feeModelId, receiptSchema, finalityPolicy and deploymentRegistryDigest. B01 derives versions and deployment hashes from evidence. Unsupported execution versions or precompiles reject simulation.

| Network | Node and state | Fees and acceptance |
|---|---|---|
| Arbitrum One 42161 | Pinned Nitro, versioned feed plus consistent state execution/reads; ordered data is not advance visibility | Independent Arbitrum adapter, no duplicated data fee, receipt reconciliation |
| Base 8453 | Pinned Base client with canonical block/state transport matching deployed version; no Nitro parser reuse | Independent versioned Base adapter for execution, data and any additional active network charges |
| OP Mainnet 10 | Compatible derivation/execution clients matching deployed version; track unsafe/safe/finalized and rollback | Independent OP Mainnet adapter including operator fee where applicable under the activated regime |

CostQuote binds chainId, feeModelId, activation reference, StateRef, txDigest, executionFee, dataFee, operatorFee, defined otherFees, totalFee and validUntil. Non-applicable components require a documented zero; unknown costs reject. Do not assume maxFeePerGas caps every L2 fee component. Reserve a conservative total, reconcile supported receipt components and sender balance changes after separating other flows. Never add components already inside an inclusive estimate. Fee-regime changes invalidate dependent quotes and plans.

The OP Stack specification changes operator-fee arithmetic by execution upgrade; read parameters and apply the activated formula. [Reference](https://specs.optimism.io/protocol/jovian/exec-engine.html). The Base migration page consulted on 14 November 2026 describes Denim replacing Flashblocks with 200ms blocks and newHeads/logs subscriptions. Verify deployed behaviour rather than using retired endpoints. [Migration](https://docs.base.org/upgrades/denim/migrate-from-flashblocks). These references do not establish project-node acceptance.

A network outage isolates that network when other dependencies remain healthy. Loss of shared-signer or aggregate-ledger integrity stops every affected network. Each executor deployment has its own guardian, epoch and pause procedure; pausing one chain cannot pause contracts on another.


### Flash-funding admission register

The same policy applies to primary and fallback funding. Compare costs and liquidity only among admitted paths. The live allowlist is empty. Every entry below is a candidate for technical and documented Sharia review of the specific contract, asset, source of funds and transaction. Additional candidates must pass the same process.

| Candidate | Deployment-specific evidence required |
|---|---|
| Morpho Blue | First candidate for evaluation. The direct flash-loan interface documents a zero fee. Verify deployment, asset, available liquidity and settlement. [Contract reference](https://docs.morpho.org/developers/contracts/blue/) |
| Balancer V2 Vault | Verify availability, the fee configured on-chain and repayment in the borrowed asset. [Reference](https://docs-v2.balancer.fi/reference/contracts/flash-loans.html) |
| Balancer V3 Vault | Use a distinct adapter. Verify vault unlock, asset transfer and settlement of principal within the transaction. [Reference](https://docs.balancer.fi/concepts/vault/flash-loans.html) |
| Euler EVK | Review each vault and its hooks. A hook can impose a flash-loan fee. Exclude any path with such a charge. [Reference](https://docs.euler.finance/curate/vaults/evk/overview/) |
| DODO V2 | Review one-asset borrowing and repayment in kind. Verify any balancing operation and its associated fees. [Reference](https://docs.dodoex.io/en/developer/contracts/dodo-v1-v2/guides/flash-loan) |
| Dolomite | Documentation describes free access for non-isolated markets and also mentions a fee in its repayment explanation. Resolve the actual obligation and rounding from deployed code and settlement. [Reference](https://docs.dolomite.io/developer-documentation/flash-loans) |
| Aave V3 | Exclude the usual positive-premium path. Evaluate flashLoan only with an effective exemption for this executor or a configured zero premium. Opening debt is prohibited. [Reference](https://aave.com/docs/aave-v3/guides/flash-loans) |

Repay exactly the principal, in the same asset and transaction. Project policy requires zero financing-related increase or conditional benefit to the lender or intermediary, including indirect charges. Account for independent gas and swap fees separately. Present those flows to the reviewer. The zero-charge rule is a project restriction. The International Islamic Fiqh Academy resolution addresses actual service expenses in general terms and does not certify these protocols. [Resolution](https://iifa-aifi.org/ar/1642.html)

Record chain, deployed address, implementation/version, asset, liquidity, fee, exemptions, beneficiaries and repayment method. Before live admission, obtain a documented review and a pinned-fork test of exact repayment and rejection of even one extra raw unit. Verify fee conditions before signing and within execution as supported by the interface. Suspend a path on contract or configuration change or loss of verifiability.

### First integration route using deployed contracts

Borrow native USDC from Morpho Blue, swap USDC to WETH at the Uniswap V3 0.05% pool and swap back to USDC at the distinct 0.30% pool. Test the reverse direction as well. Admission depends on a profitable simulation after costs.

| Arbitrum One component | Address |
|---|---|
| Morpho Blue | `0x6c247b1F6182318877311737BaC0844bAa518F5e` |
| USDC | `0xaf88d065e77c8cc2239327c5edb3a432268e5831` |
| WETH | `0x82af49447d8a07e3bd95bd0d56f35241523fbab1` |
| Uniswap V3 Factory | `0x1F98431c8aD98523631AE4a59f267346ea31F984` |
| Pool, fee tier 500 | `0xc6962004f452be9203591991d15f6b388e09e8d0` |
| Pool, fee tier 3000 | `0xc473e2aee3441bf9240be85eb122abb059a3b57c` |

Recorded observation: block **522482434**, hash `0xee601e7b7603b53f0fe6e0cf951a6372b2f20f024c71ad367ddf7d12f9882311`, 2026-11-08 21:49:21 UTC. The hash matched at arb1.arbitrum.io and arbitrum-one-rpc.publicnode.com. At that block, factory getPool returned the two addresses above, fee returned 500 and 3000 respectively, both pools reported positive active liquidity, and USDC.balanceOf(Morpho) returned 375,263.493229 USDC. This observation establishes neither an executable loan offer nor a profitable cycle. Record implementation hashes and versions, then test borrowing, repayment, profit and reversion on the pinned state. [Morpho deployments](https://docs.morpho.org/developers/contracts/addresses/) · [Uniswap deployments](https://developers.uniswap.org/docs/protocols/v3/deployments/v3-arbitrum-deployments)

## 2. Architecture and trust boundaries

Feed ingestion and versioned local state serve the arbitrage detector and read-only GMX observer. Both report to the governor. The governor allocates resources and produces an execution plan. Simulation and risk validation precede signing and submission. Reconciliation updates the durable ledger and circuit breakers. Record each stage, including rejected candidates.

Discovery processes cannot access keys. The signer accepts verified payloads only. Separate cold administration from the execution host. The guardian can pause. Enforce boundaries with process isolation, filesystem permissions and authenticated connections. Validate external protocol versions and sequences. Compare providers at identical block hashes. Providers can share infrastructure. Critical reads use verified local state. Recovery through another source requires a consistent bootstrap before signing resumes.

Track price and ordering risk, network outages, external protocol and provider failures, host compromise and implementation defects. Caps limit exposure under stated assumptions. Use independent monitoring and a bounded hot-wallet gas balance.

## 3. Data dictionary and units

| Entity | Required fields | Validation |
|---|---|---|
| AssetId | chain_id, token_address, decimals, token_policy_version | Address and chain establish identity. Distinguish ETH from WETH. |
| Amount | AssetId, raw_uint256 | Smallest token unit, checked conversions and integer arithmetic. |
| MoneyDelta | AssetId, sign, integer magnitude | Represent losses without underflow. Convert explicitly before combining different assets. |
| StateRef | chain_id, block_number, block_hash, parent_hash, feed_cursor, overlay_digest, config_version | Known base state and ordered derived overlay. Future inclusion state remains unknown. |
| MarketEvent | source_id, sequence, tx_hash, block_ref if available, observed_monotonic_ns, payload_digest | Detect gaps and duplicates. Keep source and local arrival timestamps separate. |
| Quote | pool_id, protocol_version, token_in/out, amount_in/out, fee_model, StateRef, expires_at | Single snapshot, conservative rounding, pool fees included in output. |
| Candidate | candidate_id, strategy_id, trigger_id, affected_resources, StateRef, loan_options, routes | Deterministic ID. Affected resources include pools, funding and simulation capacity. Wallet and nonce reservations are separate. |
| ExecutionPlan | plan_id, executor, sender, nonce, value, calldata_hash, route, lender, repay_asset, loan_amount, min_profit, deadline, gas_limit, fee_caps, policy_hash | Complete before final verification. Only approved destinations and calldata. |
| SimulationVerdict | plan_digest, StateRef, success, revert_reason, balance_deltas, allowances, gas_model, cost_quote_id, trace_digest, validated_at, expiry | Simulator-issued. Reject missing data. Identify unsupported Arbitrum fee components. |
| VerifiedTx | plan_digest, verdict_digest, state_generation, lease_id, budget_reservation, expires_at | Any change to sender, nonce, data or signed fee fields invalidates approval, even below the cap. |
| Outcome | tx_hash, receipt_block_hash, execution_status, actual_fees, recipient_delta, provisional_pnl, finality_status | Track receipt success, profitability and finality independently. Reverse provisional entries after reorg. |

A ValuationQuote records source, timestamp, age, deviation limit and price units. Reject assets without valid valuation. Round revenue down and costs up. Preserve token-denominated realized amounts separately from their estimated ETH value.

## 4. Component interfaces and rejection reasons

Pass StateRef and expiry wherever applicable. Return a typed result or failure. A component must not silently mutate the source state.

| Component | Input → output | Failure behaviour |
|---|---|---|
| FeedIngest | Source configuration and cursor → MarketEvent | Count malformed input. Revoke readiness on a possible state gap, recover with bounded backoff. See §23.4. |
| StateStore | Ordered events and checkpoint → immutable snapshot | Invalidate generation on reorg or missing history. Do not mix snapshots. |
| PoolRegistry | Registry version and chain evidence → allowed pools, tokens, adapters | Quarantine unknown addresses or versions. |
| Quoter | Snapshot, route, input → Quote | Reject unsupported ticks, overflow or insufficient liquidity. |
| ArbDetector | Changed pools and snapshot → candidates | Bound work. Mark timed-out search incomplete. |
| FundingReader | Lender and StateRef → liquidity, costs, repayment terms | Reject stale or unknown terms. |
| SizeOptimizer | Candidate, quoter, cap, deadline → best verified sample | Record search coverage and quality guarantee where one exists. |
| FlashSelector | Repayment asset, amount, snapshot → funding alternatives | Changing lender requires replanning and resimulation. |
| CostEstimator | Final plan and fee regime → CostQuote | Reject unknown costs. |
| Simulator | ExecutionPlan and snapshot → SimulationVerdict | Reject reverts, missing state and unsupported precompiles. |
| RiskGate | Verdict, budgets, policy → VerifiedTx or RejectReason | Reject expiry, suspension or insufficient budget. |
| WalletCoordinator | Strategy and request_id → lease(sender,nonce) | One active lease per wallet in the core. |
| Sender | Signed bytes and request_id → submitted, unknown or rejected | A timeout following broadcast retains the nonce. |
| Reconciler | Hashes and canonical chain → Outcome | Investigate missing receipts, restore pending/unknown state and correct the ledger. |
| Recorder | Events, decisions, versions → durable log/checkpoint | Stop new broadcasts if signing/submission records cannot be persisted. |

Standard reasons: STALE_STATE, FEED_GAP, REORG, UNSUPPORTED_ASSET, BAD_ROUTE, NO_LIQUIDITY, QUOTE_FAILED, SIM_REVERT, INVARIANT_FAILED, COST_UNKNOWN, EV_TOO_LOW, BUDGET_EXCEEDED, NONCE_UNCERTAIN, EXPIRED, CONFIG_CHANGED, PAUSED. Record the candidate ID without secrets.

## 5. Transaction lifecycle and concurrency

1. Record the arriving event. A sequenced transaction has already been ordered.
2. Apply events or a known-order overlay exactly once over a consistent base.
3. Re-evaluate indexed routes affected by price, pool fee, funding liquidity or terms.
4. Rank candidates by conservative expected value, age and evaluation cost. A local capacity reservation cannot reserve on-chain liquidity.
5. Choose size and repayment path. Reserve a wallet, nonce and loss budget before final simulation.
6. Estimate cost, simulate the actual plan and evaluate invariants and profitability.
7. Immediately before signing, check freshness, policy, lease, pause and reservation against valid local state.
8. Persist intent and signed transaction hash/bytes before broadcast. Identical signed bytes can be rebroadcast idempotently.
9. Reconcile acceptance, inclusion, execution and finality.

| State | Allowed transition and constraint |
|---|---|
| OBSERVED | PLANNED, REJECTED or EXPIRED. No signing. |
| PLANNED | VERIFIED on successful simulation or REJECTED. Recheck altered plans. |
| VERIFIED | SIGNED within validity or INVALIDATED. Reorg or policy changes invalidate approval. |
| SIGNED | SUBMITTED, UNKNOWN or REJECTED. A timeout does not release the nonce. |
| SUBMITTED / UNKNOWN | INCLUDED, REPLACED or evidence-based reconciliation. An absent hash alone cannot release risk reserves. |
| INCLUDED_SUCCESS / INCLUDED_REVERT | FINALIZED or REORGED. Receipt success alone cannot establish economic profit. |
| REORGED | Resume observation or replan from canonical state. Revalidate before submission. |
| FINALIZED | Close accounting. Do not replay the plan as a fresh opportunity. |

A replacement uses the same nonce, new fee checks, simulation and a durable replaces link. Cancellation competes for inclusion. Reserve shared pools and constrained funding capacity locally. Concurrent plans that depend on each other's effects require sequential-state simulation. Reserve worst approved pending cost before outcomes arrive.

## 6. Strategy and allocation

Index closed two-to-four-hop routes with distinct pools. Use marginal prices for ranking, then quote actual trade sizes. Use each V2 pool's deployed fee rule. Model V3/Algebra ticks, rounding and liquidity transitions for the exact version. Bound sizing by loan cap, available liquidity, deadline and gas. Re-simulate the best candidate. Accept a prefix only with an executable closing leg back to the repayment asset inside the hop limit.

The governor budgets CPU time, simulations, gas, risk and external requests separately. Select mutually compatible opportunities. A bounded greedy scheduler is acceptable with measured coverage and concurrency limits. Recalculate after a specified number of completed outcomes or monotonic interval. Limit share changes and use hysteresis. Isolation sets live allocation to zero immediately and retains unresolved financial reserves. Give cold strategies bounded research/SHADOW capacity. Normalize scores to dimensionless values; test them out of sample. Zero total score means zero live allocation. Reject infeasible min/max shares. Flash liquidity is borrowed capacity.

Repairers use protocol-specific policies. Retry transport with bounded backoff. Re-read, reprice and resimulate a failed opportunity within a bounded attempt and age budget. Invariant, loss or key-security failures require human review. Isolate all routes that share a failed dependency. Runtime repair cannot rewrite code or alter allowlists.

## 7. Economic accounting and latency

Track token proceeds, financing fees, network cost, failed attempts, valuation references and fixed overhead per attempt. Keep the contract's token surplus separate from operator net P&L. Use either a documented all-inclusive Arbitrum fee estimate or disjoint execution, data and priority components. Count each item once. A quote already net of pool fees needs no second deduction. Raw REVM gas alone cannot price the Arbitrum bill.

The simplified two-outcome model is p_success × net_success − p_failure × failure_cost. Use the richer inclusion, non-inclusion and UNKNOWN model in §20.5. Survival does not determine the chance of winning. Evaluate overlapping opportunities jointly, test lower win probabilities and higher costs, and express volatility as a monetary reserve before adding it to a threshold. Unknown live parameters block the affected path.

Measure arrival → state → candidate → plan → simulation → signed → provider response; report inclusion separately. Measure end-to-end p99 directly, including signing and durable writes. A 125 ms ordering round does not establish an opportunity half-life. Benchmark policies on the same replay, load and safety settings. Record accuracy, missed opportunities, latency, CPU, memory and operating cost. Under backpressure expire candidates without silently dropping state events.

## 8. Executor and permissions

The core QuadArbExecutor is non-upgradeable. Deploy a new version to change it. The operator cannot supply arbitrary calls or delegatecalls. Registry updates follow controlled administration. Permit the expected nested swap callback inside a loan callback while preventing a second top-level execution. Verify the full external call sequence.

| Operation | Authority and constraint |
|---|---|
| executeArb | Authorized operator, unpaused, matching route/config/version, valid deadline, loan cap and profit floor. |
| Expected callback | Expected protocol only; verify armed context, initiator, tokens, deltas, count, stage and payload digest. |
| pause | Guardian or admin. Blocks new entries and advances configEpoch. Already ordered executions may precede the pause. |
| unpause | Admin after recorded review. Pre-pause plans remain invalid. |
| Add pools, tokens or operators; raise caps | Admin with specified delay, verified deployment and pre-change simulation. |
| Revoke operator or lower cap | Admin, promptly under the risk policy. Guardian has pause authority only. |
| sweep | Admin to immutable profitRecipient, outside active execution, emitting an event. Permitted during pause for recovery. |

Validate and snapshot balances, arm contexts, execute swaps and lender-specific settlement, transfer only surplus, clear approvals and contexts, and prove final balances. For pull repayment retain principal, any permitted fee and allowance until the lender finishes pulling. Verify after its outer call returns. Emit plan ID, strategy, asset, amount, profit and beneficiary. Configuration events record previous and new values and policy version.

## 9. Deployment, operation and recovery

Owner-designated gas wallet: `0x226F3D1417429D1FfF28233FAed6AbCFC7dF57d7`. EIP-55 checksum verified. The owner designated `0xEccF54f15baE3Fd01815886600467d9Aef81fBEA` as profitRecipient. Its EIP-55 checksum was verified. The owner confirmed the same gas wallet and profit recipient, in their respective roles, for Arbitrum One (42161), Base (8453) and OP Mainnet (10).

The owner plans to top up the gas wallet manually after the first realized profit. Before the first live submission on each chain, verify sufficient native ETH in the sending wallet for the transaction fee. Future profit cannot fund that initial fee.


Configuration includes schema version, chain, mode, deployment manifest, feed/RPC endpoints, registries, signer references, budgets, time limits, storage paths, enabled modules and alerts. Secrets belong in a secret store. REPLAY has no signing connection. SHADOW uses live data without a broadcast-capable signer and is the default. CANARY and LIVE require explicit authorization and evidence.

Verify the configured chain ID (42161 for the Arbitrum One profile), trusted block, endpoints, runtime and implementation hashes, compiler/optimizer/EVM target, EVM feature support, roles and beneficiary. Configure per-asset loan caps, per-transaction gas cost, daily/pending loss limits, signer balance cap and failure-ratio window. Define state/plan ages, decision budget, RPC/retry deadlines and pending alert age. Enforce token decimals, valuation source/freshness/deviation, journal retention, checkpoints, backups and free-space alerts.

At startup restore unresolved records before leasing any nonce. Reconcile all SIGNED/SUBMITTED/UNKNOWN hashes with chain and nonce evidence. Restore the cursor and snapshot, catch up and validate pricing. Quarantine unresolved submissions. Enforce single leadership at the signing gateway. The runbook covers broadcast stop, independent guardian pause, evidence preservation, operator revocation, balance/allowance inventory, restricted sweep, restoration or redeployment, then SHADOW. Measure detection, stop and recovery in drills.

## 10. Third-party code acceptance

For each dependency record official URL, exact version/commit and hash, licence, relevant audit scope/date, current advisories, owner, local changes, acceptance tests, limitations and replacement plan. Reject hidden destinations, unverifiable audit claims, unsuitable licences or unresolved material vulnerabilities. Reassess modified or newly integrated code.

Test ERC20 and access-control libraries against role boundaries and unusual tokens. Differential-test exact pool math against deployed contracts. Verify Rust ABI round trips, recovered sender, typed transactions and timeout handling. Compare EVM simulation to pinned-fork execution and estimate chain fees separately. Exercise real feed vectors, malformed messages, gaps and replay. Test the actual lender callback, repayment and allowances. Test durable logging through restart and disk exhaustion.

## 11. Execution acceptance scenarios

Each scenario requires evidence from the implementation to which the claim applies. Map E01–E34 to capabilities U01–U50 and invariants H01–H12.

| ID | Exercise and required result |
|---|---|
| E01 | Change decimals or asset units. Reject cross-asset arithmetic without an explicit valuation. |
| E02 | Update state during quoting. Use one snapshot or restart the quote. |
| E03 | Inject a feed gap and replay. Recover deterministically without double application. |
| E04 | Reorg after verification. Invalidate the generation and block signing. |
| E05 | Lose the response after network acceptance. Record UNKNOWN and retain nonce and risk budget. |
| E06 | Restart after signing and before acknowledgement. Recover the hash and reconcile before new work. |
| E07 | Submit competing candidates touching the same resource. Serialize or simulate the actual execution order. |
| E08 | Use a fee quote inclusive of L1 cost. Reconcile to the network receipt without adding L1 twice. |
| E09 | Fail simulation or encounter an unsupported opcode. No VerifiedTx or signature. |
| E10 | Inject stale oracle data or an unhealthy sequencer. Reject dependent routes. |
| E11 | Replace a transaction at higher fees. Enforce total cap, updated reservation and fresh validation. |
| E12 | Compare an invariant failure with an RPC outage. Require human release for the former; bound transport recovery. |
| E13 | Supply an unexpected pool or repeated callback. Revert without unauthorized transfers or armed context. |
| E14 | Try a partial route unable to repay the original asset. Reject even with a positive book value in another asset. |
| E15 | Simulate simultaneous pending losses. Combined reservations stay within pending and daily budgets. |
| E16 | Change code, configuration or source version. Invalidate affected plans and repeat change acceptance. |
| E17 | Reject persistent debt and GMX orders. The GMX reader cannot sign or transfer assets. |
| E18 | Stress apparently profitable SHADOW results for failure costs, overlap, probability of winning and uncertainty. |

## 12. Capability traceability register

| ID | Requirement and acceptance evidence |
|---|---|
| U01 | Governor with independent venue interfaces. Tokens are graph vertices. Allocate gas and loss budgets dynamically within tested hard caps. |
| U02 | Atomic arbitrage and flash funding only. Same-transaction settlement; GMX has signal-only authority. |
| U03 | Camelot is a pricing specialization candidate. Verify pricing and measure the value of GMX signals. Lower competition requires data. |
| U04 | Detect cycles in both directions, at most four hops, without reusing pools. Exact-size quotes establish economics after marginal screening. |
| U05 | Longer cycles are optional offline research; require reviewed contract limits and a new version before activation. |
| U06 | Price each prefix together with its executable closing path, fees and hop count. Choose off-chain and enforce limits in the contract. |
| U07 | Validate V2 sizing assumptions, fees, integer neighbours and rounding. Check V3/Algebra across ticks against an independent reference. |
| U08 | Mirror reserves, ticks, liquidity, bitmap and dynamic fees with block hash and sequence. Reconcile Mint/Burn/Swap/Sync and relevant configuration events. |
| U09 | Version the feed parser. Test batches, nesting, truncation and unknown types, with bounded resources and no panic. Apply §23.4 to readiness. |
| U10 | Run a local Nitro node using a documented state interface. Track transport separately. An ordered feed alone cannot supply reserves or a pending mempool. |
| U11 | Compare background RPC sources on the same block hash. Investigate shared upstreams and alert on disagreement. |
| U12 | Record raw events, arrival times, state, decisions, versions and configuration. Replay deterministically with a virtual clock and fixed seeds. |
| U13 | Snapshot and journal state. Invalidate quotes, simulation and unsent transactions after reorg. Reconcile signed/pending transactions separately. |
| U14 | Measure age from first local observation. Calibrate price, historical survival, volatility and recent-failure features on replay. |
| U15 | Common Repairer interface, protocol-specific policies and governor-specific handling. Retries require fresh state and simulation within time/attempt limits. |
| U16 | Allow bounded probes after transient transport failures. Security and loss-limit isolation require manual recovery. |
| U17 | Reallocate execution resources within surviving caps, raise conservatism where configured and throttle isolated SHADOW workloads. |
| U18 | FlashSource encapsulates fees, callbacks, borrowing and settlement. Test every adapter, including optional V3 flash, independently under §1. |
| U19 | Historical requirement withdrawn in 13.5. No build deliverable. |
| U20 | Historical requirement withdrawn in 13.5. No build deliverable. |
| U21 | Trip on per-route/rolling loss, consecutive failures or failure rate. Gas loss budget and borrowed principal have separate caps. |
| U22 | Combine measured fees, failure risk, volatility, state freshness and calibrated win assumptions in consistent monetary units. Replay against baseline. |
| U23 | Bidder uses historical fee distributions by opportunity class and a total-cost ceiling. Verify active ordering policy before enabling. |
| U24 | Compare Fast Feed against standard feed on latency, survival and net benefit after verified subscription cost. |
| U25 | Advisory survival, execution and return models. Time-ordered validation without leakage; automatic rule fallback. Two years is a data-coverage objective where available. |
| U26 | CEX lead–lag signal only. Account for clocks, spread and availability. Oracle and AMM price updates are distinct. No CEX execution. |
| U27 | Select funding on demand under §19.7. Verify the repayment deadline. |
| U28 | Simulate the target state, calldata, sender, value, nonce and fee envelope. Require a simulator-issued verdict. Invalidate on material change. |
| U29 | Wallet leases and durable signed/submitted/unknown/pending/included/finalized/replaced tracking. Reconcile by hash under failure. |
| U30 | KMS, hardware signer or keystore under a documented threat model. A local keystore can expose key material in process memory. Avoid secret logging. |
| U31 | Separate cold admin, pause-only guardian, immutable profitRecipient and operators. Delay risk-increasing changes and test every selector. |
| U32 | Validate caller, initiator, asset, delta, stage, count and armed context. Verify transient-state lifecycle where used. |
| U33 | Preserve inventory. Calculate actual recipient gain by balance delta; reconcile the operator's gas cost off-chain. |
| U34 | Enforce registry membership of actual pools, tokens and routers, caps, deadline, profit floor, route connectivity and authentic pool provenance. |
| U35 | Review ERC20 transfer library. Test no-return, false, reset approvals, hooks, blacklists and oversized return data. Explicitly reject unsupported behaviour. |
| U36 | Admin-only recovery to fixed beneficiary, outside active execution, with event. Test recovery during pause. |
| U37 | Checked integer arithmetic with explicit units. Match contract reverts to rejected Rust results; use independent wide-integer references and boundary/neighbour tests. |
| U38 | Model each V3/Camelot version and its fee logic. Test both sides of tick boundaries against the applicable on-chain reference. |
| U39 | Profile allocation, pinning, ring buffers and cache alignment. Benchmark lock-free alternatives under realistic load. |
| U40 | Test colocation, DPDK, AF_XDP, FPGA and SmartNIC separately against measured bottlenecks and cost. Private transport confers no ordering guarantee. |
| U41 | Keep reference Solidity for Yul/Huff and compressed calldata. Demonstrate equivalent behaviour, security review and lower actual transaction cost. |
| U42 | Monitor simulated/actual gas and profit, feed lag, nonce, balances and RPC divergence. Use absolute and relative errors near zero. |
| U43 | Drill pause, operator revocation, recovery, key rotation and redeployment. Prevent duplicate active senders on restart. |
| U44 | Version the external registry with chain, addresses and code hashes. Synchronize contract and host lists under change control. |
| U45 | Record provenance, licence, commit/hash, ABI, audit scope and modifications for each dependency. Review the integration independently. |
| U46 | Review historical SC/MP/OC/OP/ST tests, I-1..12 and P1..4. Map applicable properties to current execution and independent evidence. |
| U47 | Seven days and 500 candidate opportunities are provisional observation targets. Measure survival, overlap and uncertainty across regimes. |
| U48 | Multi-region failover enforces a single leader with fencing. Exercise regional outage and record duplication and infrastructure costs. |
| U49 | Start authorized live operation at limited caps. Raise limits only after sufficient actual outcomes agree with simulation and loss remains within budget. |
| U50 | Assign incident response, infrastructure budget, record retention and local compliance obligations before operation. |

## 13. Extensions and acceptance criteria

### Local V3 estimator (v4.1 §18)

A snapshot holds sqrtPriceX96, current tick, active liquidity, tickSpacing, fee state, liquidityNet and bitmap words. Load required words at one block hash. CacheCoverage distinguishes unloaded data from known empty words. A fixed ±2,000-tick window cannot guarantee coverage.

Search the bitmap in swap direction. Choose the nearest applicable tick or price limit, compute input/output/fee and new price with reference rounding, cross initialized ticks using direction-correct liquidity and tick rules, and continue within the work budget. QuoteResult returns amountInConsumed, amountOut, feePaid, sqrtPriceAfter, tickAfter, liquidityAfter, ticksCrossed, remainingInput and stopReason. Reject remainingInput > 0 in schema1. On cache miss fetch missing data at the same state or use the local node's reference quoter on a slow path; recheck freshness. Full transaction simulation is still required. Camelot/Algebra needs a deployment-specific adapter, including plugins and dynamic fees.

- **QV-01:** Require integer-exact parity for outputs, prices, fees and consumption limits on identical state. No default one-wei tolerance.
- **QV-02:** Proposed ≥100,000 cases across both directions, multiple ticks/bitmap words, liquidity gaps, limits and numeric boundaries. Check branch coverage.
- **QV-03:** Report warm/cold p50/p95/p99 by ticks crossed. A warm-cache 200 µs target is experimental.
- **QV-04:** Replay Initialize/Mint/Burn/Swap and relevant configuration events; compare actual state and exercise invalidation and reorg.

### Advisory AI and survival estimates

Version FeatureFrame. Use local observation age, size, liquidity, volatility, costs, route type and source health available at decision time. Return calibrated probabilities, model version, expiry and uncertainty. No calldata generation or execution authority. Separate labels for survival, inclusion, execution success and realized profit. Historical indexer data cannot reconstruct local feed arrival times. SHADOW cannot label a real win on an unsent trade.

Start with RuleBaseline. Consider offline gradient boosting and an ONNX/Rust runtime after checking operation and calibration compatibility. Use separate chronological training, tuning and test windows; record dataset hashes, versions, seeds and metrics. Require an out-of-sample economic improvement, acceptable latency and unchanged safety. ECE/Brier are supporting metrics. Pin and sign the artifact including preprocessing, feature order, units, missing-value rules and calibrator. Keep model loading outside the signer.
- **AP-01:** Verify training/serving feature parity on saved vectors.
- **AP-02:** Compare original and exported model outputs with a justified tolerance and test decision changes near thresholds.
- **AP-03:** Reject NaN, infinity, probabilities outside [0,1], mismatched artifacts and missed deadlines. Use the tested baseline.
- **AP-04:** Track feature/output distributions and calibration when valid labels exist. Calibrate PSI thresholds. Latch the baseline on integrity/drift failures until human review. Handle transient timeouts separately. Measure the entire preprocessing/inference/calibration path against the proposed 1 ms budget.

### CEX and GMX observations

CexSignal identifies asset, pair, venue, bid/ask, source and arrival times, confidence and freshness. Account for spreads and differences in asset identity. Reject stale or disconnected signals without stopping independent routes. Compare identical decisions with/without the signal. Hedging and CEX trading require a separate scope.

GmxObserver reads the requisite markets, oracle state and open interest. Bind samples to StateRef, source, arrival and freshness. **GMX-OBS:** match official readers at the same block, reject inconsistent or stale samples, run replay and SHADOW ablation net of data/compute costs, and prove the observer cannot sign, submit, approve tokens or create orders. Core arbitrage continues without this signal.

### Advanced funding

FundingPlan identifies interface, lender/version, assets and amounts received and owed, fee, callback selector, expected caller, push/pull and approval stages. Authenticate pools against the correct factory/registry and armed context. Reject a route that reuses its funding pool where the protocol locks it. A funding fallback creates a new plan and verdict.

### Fast Feed, hardware and low-level optimization

Benchmark an unchanged baseline and configuration hash. Check actual service terms and message version. Faster ordered data does not imply access to pending transactions. Preserve signed field binding with warm connections and templates. Stress bursts and backpressure. Consider ECC in hardware selection. Consider network acceleration only after profiling. Calldata compression requires bounded decoding and shared encoder vectors.
- **YH-01:** Reference Solidity passes G1/G2. Optimize only a measured hot path; live gates still apply.
- **YH-02:** Differential fuzz output, balance/storage deltas, approvals, events and revert behaviour. Gas is expected to differ.
- **YH-03:** Exercise lengths, offsets, overflow, truncation, invalid enums and security limits against Rust encoding vectors.
- **YH-04:** Obtain an independent review of changed low-level code and a comparable full-fee benchmark. A predeclared 10% target is experimental. Retain reference Solidity if verified savings do not justify failure costs or complexity.

## 14. Security invariants and independent verification

| ID | Property and test obligation |
|---|---|
| H01 | Match callback type, stage and sender. Reject forged caller/initiator, changed data, missing/repeated callbacks and nested top-level execution. |
| H02 | Final repayment-asset balance equals the initial balance after repayment and surplus transfer. Seed nonzero inventory and reject incompatible tokens. |
| H03 | Measure actual beneficiary increase against minProfit. Reconcile gas separately. |
| H04 | Never spend pre-existing inventory, even temporarily. Bound each hop by current operation funds, measure actual deltas, handle repeated tokens, reject unexplained intermediate surplus. |
| H05 | Only permitted route parties, lender and beneficiary receive authorized flows. No operator-provided arbitrary call, delegatecall or recipient substitution. |
| H06 | Expected callbacks work under the reentrancy guard. A second execution cannot enter during the first. |
| H07 | Pull repayment has allowance until collection. Verify zero operating allowance afterwards, including reset-approval tokens. |
| H08 | UNKNOWN retains nonce and budget through provider failure, restart, replacement and reorg. |
| H09 | State, plan and configuration are bound at signing. Changing sender, nonce, value, data, signed fees or state generation rejects the certificate or requires revalidation. |
| H10 | Integer math matches the supported deployment on its declared domain. Check zero, 2^128/2^256 boundaries, abnormal fees and overflow against independent big integers. |
| H11 | Prove same-transaction settlement. Reject unavailable liquidity, premium changes beyond policy and repayment failure. Prevent persistent debt. |
| H12 | Separate execution and administration. Test every selector, revoke/unpause/sweep and a recipient that cannot accept a transfer. |

State proof assumptions for tokens, routers and lenders; document unproved properties, alternative checks and reviewer acceptance. Provisional quality targets: 100% measurable line/branch coverage on critical paths; mutation ≥90% with surviving mutants reviewed; ≥10,000 fuzz runs per CI suite; one million nightly math vectors if practical; 512 invariant runs at depth 200. Ensure valid-path handlers can succeed; check rejected inputs separately. Review relevant warnings and suppressions. Use Slither only for supported contract languages and appropriate tools for Rust and Huff. Exercise abnormal ERC20s, malicious return values, ABI mismatches, ticks, dynamic fees and proxy upgrades. Inspect implementation behind a proxy and quarantine changed deployments.

## 15. Deployment manifest and owner decisions

Pin official addresses, versions, implementations and block evidence per adapter. Register ERC20 policies explicitly; WETH may be included, native ETH pays gas, and core msg.value is zero. The owner supplies gas, rolling/pending loss and signer-balance limits in explicit units. Calibrate probabilities and profit floors out of sample, and latency/freshness/timeouts under load. An unresolved live budget permits SHADOW only. Verify the deployed ordering policy; suspend bidding or submission if its cost cannot be calculated. Distinguish sequenced, included, L1-posted and finalized outcomes. Validate oracle decimals, freshness, deviation, sequencer uptime and recovery grace period. Pin admin, guardian, signer and beneficiary roles. GMX requires versioned Reader addresses, fields and freshness policy.

Select node storage, CPU, memory and networking against the supported release and benchmark them. Separate signer, node and log permissions. Monitor from an independent host, restrict admin interfaces, encrypt backups and test restoration. Stop broadcasting on disk exhaustion, journal corruption or loss of leadership. Apply the relevant oracle's sequencer grace period after recovery. [Chainlink guidance](https://docs.chain.link/data-feeds/l2-sequencer-feeds)

## 16. Build and release gates

| Gate | Exit evidence |
|---|---|
| G0 | Compatible pinned sources and licences, reproducible build, lint/static analysis, verifiable deployment manifest. |
| G1 | Unit, permission, state-machine, E/H, math, fuzz and mutation results for the actual build. |
| G2 | Pinned-block fork with deployed tokens, routers, fee comparison and simulation reconciliation. |
| G3 | Proof of selected invariants or reviewed gaps with compensating verification. |
| G4 | Independent security review of integration and modifications, closed findings and regression results. |
| G5 | Deterministic replay, SHADOW across representative conditions and conservative strategy-level feasibility report. |
| G6 | Complete risk/key configuration, operational drill, explicitly authorized limited deployment and actual/simulated reconciliation before raising caps. |

Early recording and replay can run alongside development. Seven days and 500 observations are preliminary study targets. Report overlapping opportunities and insufficient market coverage. Readiness to **build** requires inputs, outputs, failure behaviour, acceptance tests and ownership of remaining decisions. Readiness to **operate** requires implementation and gate evidence.

## 17. Master v4 review and resolved discrepancies

Bind fees, sender and nonce before final simulation. Journal every stage and persist signed intent before broadcast. Reconcile uncertain nonces by hash and lease/fencing. Require an executable repayment-asset closing path. Validate sizing assumptions against an independent reference. Restrict asset flows to authorized route participants. Clean pull approvals after collection. Treat libraries as integration candidates with version-specific evidence. Authenticate callback origin as well as context. Measure end-to-end latency independently of individual stage percentiles. Stress feasibility estimates for uncertainty, inclusion, costs and overlap. Specify adapters, operation and recovery interfaces. Preserve pre-existing inventory and count fees once. GMX remains signal-only.

## 18. Sources, evidence scope and historical limits

The source edition recorded these references on 2026-11-04. Recheck addresses, versions and deployment assumptions at implementation.
- R1. [Arbitrum gas estimation](https://docs.arbitrum.io/arbitrum-essentials/how-to-estimate-gas). Avoid counting data publication twice.
- R2. [Aave V3 flash loans](https://aave.com/docs/aave-v3/guides/flash-loans). Pull repayment and approvals.
- R3. [OpenZeppelin access control](https://docs.openzeppelin.com/contracts/5.x/access-control). Role and delay patterns.
- R4. [Arbitrum chain information](https://docs.arbitrum.io/chain-info). Network configuration.
- R5. [Uniswap flash callback](https://developers.uniswap.org/docs/protocols/v3/guides/flash-swaps/flash-callback). Origin and settlement.
- R6. [Chainlink sequencer feeds](https://docs.chain.link/data-feeds/l2-sequencer-feeds). Uptime and grace period.
- R7. [GMX Synthetics](https://github.com/gmx-io/gmx-synthetics). Versioned read contracts and types.

Some original v3 sections were unavailable. Historical v11.1 code and the named v12 skeleton supply no verified implementation evidence here. No production key or live submission is recorded. The limited local evidence is itemized in §§23–24.

## 19. Official source register and integration plan

### 19.1 Components

| ID | Official source | Intended use and acceptance boundary |
|---|---|---|
| C01 | [OpenZeppelin Contracts](https://github.com/OpenZeppelin/openzeppelin-contracts) | SafeERC20, roles, pause and callback-compatible reentrancy protection in contracts/security and the executor. Verify tagged release, compiler, EVM and audit scope. |
| C02 | [Uniswap v3-core](https://github.com/Uniswap/v3-core) | Pool interfaces and FullMath, TickMath, SqrtPriceMath, SwapMath references for adapters/uniswap_v3 and math/reference. Differential-test Rust ports and rounding. |
| C03 | [Uniswap v3-periphery](https://github.com/Uniswap/v3-periphery) | Router, quoter and callback-validation patterns in contracts/adapters/uniswap and fork tests. Verify compiler, factory and deployment. |
| C04 | [Aave V3 Origin](https://github.com/aave-dao/aave-v3-origin) | Pool and flash interfaces, fee configuration and reference behaviour for Aave adapters. Call the deployed protocol with matching ABI. |
| C05 | [Aave Address Book](https://github.com/aave-dao/aave-address-book) | Candidate deployment addresses for configuration and startup checks. Verify current implementation and roles at a pinned block. |
| C06 | [Alloy](https://github.com/alloy-rs/alloy) | ABI, RPC, typed transactions and signing in crates/chain and crates/signer. Check dependencies, sender recovery, nonce and encoding. |
| C07 | [REVM](https://github.com/bluealloy/revm) | Rust simulation and snapshot-backed state in crates/simulation. Compare Nitro-specific precompiles and fee behaviour independently. |
| C08 | [Foundry](https://github.com/foundry-rs/foundry) | Forge build/fuzz/invariants and Anvil local/fork testing. Verify chain-specific differences. |
| C09 | [OffchainLabs Nitro](https://github.com/OffchainLabs/nitro) | Node service, feed and recovery reference in infra/node and crates/feed. Review licence and pin release/image digest. |
| C10 | [Balancer V2](https://github.com/balancer/balancer-v2-monorepo) | IVault and IFlashLoanRecipient in the Balancer adapter. Verify fees, liquidity, deployment and current security status. |
| C11 | [Algebra V1.9](https://github.com/cryptoalgebra/AlgebraV1.9), [Camelot AMMv3](https://docs.camelot.exchange/protocol/amm-v3/), [deployment list](https://docs.camelot.exchange/contracts/arbitrum/one-mainnet/) | Match pool, Factory, Quoter, SwapRouter, fee logic, ticks, plugins and per-file licences to the actual generation. Test both directions at one block. |
| C12 | [GMX Synthetics](https://github.com/gmx-io/gmx-synthetics) | Reader interfaces, events and types for crates/observers/gmx. Verify read results and read-only permissions. |
| C13 | [Uniswap v2-core](https://github.com/Uniswap/v2-core) and [v2-periphery](https://github.com/Uniswap/v2-periphery) | Pair/Factory, math and reference tests for V2 adapters. Verify fees and behaviour of each derivative separately. |

Paths above are proposed locations. In the 2026-11-05 source review, the [Aave pull implementation](https://github.com/aave-dao/aave-v3-origin/blob/main/src/contracts/protocol/libraries/logic/FlashLoanLogic.sol) and [Balancer V2 post-callback balance check](https://github.com/balancer/balancer-v2-monorepo/blob/master/pkg/vault/contracts/FlashLoans.sol) require different negative tests. Clearing Aave approval before collection must fail; granting Balancer approval without transferring repayment must fail.

### Source-register completion in 13.10

| ID | Official candidate source | Integration scope |
|---|---|---|
| C14 | [Morpho Blue](https://github.com/morpho-org/morpho-blue) | Morpho flash loan interface, callback and pull-settlement adapter. |
| C15 | [Balancer V3](https://github.com/balancer/balancer-v3-monorepo) | Independent unlock/settlement adapter; do not reuse V2 callback assumptions. |
| C16 | [Euler EVK](https://github.com/euler-xyz/euler-vault-kit) | Per-vault flash interface, hooks, access and fee policy. |
| C17 | [DODO V2](https://github.com/DODOEX/contractV2) | Deployment-specific pool type, callback and exact in-kind settlement. |
| C18 | [Dolomite Margin](https://github.com/dolomite-exchange/dolomite-margin) | Deployed action/account interface and exact settlement with no residual debt. |
| C19 | [Base](https://github.com/base/base) | Network-specific node, state transport, execution and receipt compatibility. |
| C20 | [Optimism](https://github.com/ethereum-optimism/optimism) | OP Mainnet node/derivation and version-matched execution/fee integration. |

C14–C20 are SOURCE_IDENTIFIED only. They are not part of the twelve archived snapshots and have not been pinned or tested by this revision. Apply every lock field in §19.6 and track additional dependencies from the selected version. For each (chainId, sourceId), record deployment, asset, ABI, implementation, fee policy and acceptance status. Missing eligible deployments produce UNSUPPORTED_DEPLOYMENT; never substitute guessed addresses. Availability of every candidate on all three networks is not assumed.

### 19.2 Trust evidence

Map [OpenZeppelin releases](https://docs.openzeppelin.com/contracts/5.x) to their [audit reports](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/audits/README.md). Match [Uniswap V3 audit scopes](https://developers.uniswap.org/docs/protocols/v3/audits), [Aave security reports](https://aave.com/security) and [REVM review references](https://bluealloy.github.io/revm/awesome.html) to selected code. For Alloy/Foundry/Nitro, check advisories, relevant tests and chain compatibility. Verify Balancer assessments, incidents and fixes; match Camelot/Algebra pool/router/plugins and GMX commit/deployment to reviewed scopes. Availability of source does not establish redistribution rights. Check each file's licence for the intended ABI use, copying, modification or redeployment.

### 19.3 Integration procedure

Resolve a release to its full commit, archive hash, licence and dependency lock. Inspect build scripts and run relevant upstream tests in an isolated environment without production secrets. Wrap each dependency in a small adapter that converts to Amount, StateRef and ExecutionPlan and enforces allowlists, fee caps and error policy. Use one shared immutable snapshot and plan digest. Build the project executor against deployed protocols. Progress from upstream tests to adapter tests, pinned fork, replay and SHADOW. Link E/H results to U requirements, attach licence, vulnerability and coverage records, and close G0–G5 before an authorized G6 run.

### 19.4 Reuse boundary

Reuse ERC20 and role primitives, ABI transport/encoding/signing, protocol math, EVM, node, testing tools and loan interfaces. Implement and verify project-specific spending limits, routes, nonce leases, UNKNOWN reconciliation, risk reservations, cycle detection, size selection, fee adapters, snapshot DB, governor, repair/isolation, replay, accounting and atomic settlement. No percentage of code reuse or readiness is claimed.

### 19.5 Example lifecycle

Nitro event → verified PoolMirror update → candidate cycle → liquidity and fee reads → exact quotes → sized repayment path → wallet, nonce and risk reservation → finalized calldata/fees → compatible simulation and Arbitrum fee estimate → risk decision. On approval, sign through the gateway, persist signed bytes/hash and submit. The executor authenticates callbacks, completes swaps, repays and transfers measured surplus. A revert reverses state changes and the operator pays incurred gas. Reconcile receipt and balances provisionally until finality.

### 19.6 Mandatory source lock

For C01–C20 record repo_url, upstream_tag, full_commit, archive_sha256, license_files, selected_modules, compiler/MSRV/EVM_target, dependency_lock_hash, audit_report/commit/scope, advisories_checked_at, deployment_chain/block/address/implementation_hash, tests_command/result/log_hash, owner and approval_status as applicable. Generate SBOM and pin Cargo.lock and Solidity dependencies. Record unused components as DISABLED with reason. Missing pins or incompatible licences/versions block an approved build. Treat upgrades as reviewed changes with regression tests. Foundry and Nitro production pins remain open.

### Funding-adapter acceptance — 13.10

B04 tests the actual executor for each required deployment, keyed by (chainId, sourceId, asset, implementation, configDigest). Each of the seven candidates has its own adapter and named tests. Morpho calls onMorphoFlashLoan, then pulls approved principal after the callback returns; clear approval only after flashLoan returns. [Official flow](https://docs.morpho.org/learn/concepts/flashloans/). Admitted Aave paths require effective exemption and no debt opening. Balancer V2 uses push repayment; V3 must not inherit V2 assumptions. Euler includes hooks, DODO the specific pool type and in-kind settlement, and Dolomite action sequencing and account balances without residual debt. Derive exact ABI and settlement from the deployed version.

| ID | Acceptance for each required adapter |
|---|---|
| FW01 | Positive loan, valid cycle, exact principal repayment without increase, surplus transfer and preserved prior inventory |
| FW02 | Reject direct, repeated, missing, wrong-source/stage/payload callbacks; no swap before exact loan receipt |
| FW03 | Reject short/excess receipt, zero loan and unavailable liquidity without spending prior inventory |
| FW04 | Correct pull/push timing and post-settlement cleanup; insufficient repayment and premature approval cleanup fail; no persistent debt |
| FW05 | Live maxPremium=0; reject any direct fee or positive callback premium, even one raw unit. Review indirect financing charges under §1 before admission |
| FW06 | Changed fees, exemption, hooks, implementation or pause after quote invalidate the plan or cause a reconciled revert |
| FW07 | Model the protocol lock domain, including vaults shared by distinct pools; reject incompatible funding/swap combinations before submission |
| FW08 | Policy-supported reset-approval/no-return tokens, unsupported tokens and rejecting beneficiary; reversion restores balances and approvals |
| FW09 | A profit floor equal to measured surplus passes when it also meets the configured floor; one raw unit higher fails from identical state. Exercise supported two-, three- and four-hop routes |

All FW cases are REQUIRED_NOT_RUN until linked to actual-executor results. A missing eligible deployment is UNSUPPORTED_DEPLOYMENT with evidence, never a passing unexecuted test. Coverage includes a row for every required source/network/asset, including disabled entries. Zero fees do not automatically establish Sharia approval.


### 19.7 On-demand flash funding

Select one eligible source, asset and amount with measured repayment terms and explicit callback context. The financing and repayment finish within the same transaction. Reject plans whose expected proceeds fail costs and the required profit margin. The contract enforces repayment, inventory protection and the token profit floor. Failed included attempts incur fees. The owner clarified “flash” funding in 13.6; persistent interest-bearing debt, maturity reserves and GMX order execution were removed. Test shortage of principal or required repayment, and reject any mode opening ongoing debt. Current funding admission follows §1.

## 20. Design closure review (13.2)

### 20.1 Findings

| ID | Gap and required closure |
|---|---|
| F01 | Trading readiness and deep rollback → generation-bound ReadinessCertificate and full rebootstrap. |
| F02 | Trust across a separate signer and stale leadership → enforce fencing at the signing gateway. |
| F03 | Cross-wallet duplicate economic execution → execution_id and on-chain consumption. |
| F04 | Nested flash and swap callbacks → separate financing and hop contexts with stages/counts. |
| F05 | Unspecified loss/pending units and window → rolling loss and replacement-aware reserves. |
| F06 | Rust/Solidity encoding ambiguity → versioned ABI, bounded decoding and golden vectors. |
| F07 | Torn writes, journal migration and exposure of signed bytes → checksummed recoverable restricted journal. |
| F08 | Missing V2 reference and adapter capability matrix → C13 and deployment-specific acceptance. |

### 20.2 State readiness

Issue ReadinessCertificate only with generation, block hash, feed cursor, registry digest and complete route pool/token/oracle/funding state. Bootstrap consistently and catch up exactly once. V3 requires the bitmap and ticks for the entire quoted path. On cache miss fetch at the same StateRef and reevaluate, or reject. A sequencer feed may require transaction execution or actual state reads to obtain effects. A gap or reorg invalidates the generation and certificates. If the common ancestor is beyond retained history, stop and bootstrap from a trusted reference. Use monotonic time within one boot; record boot_id, chain timestamp, UTC and synchronization status separately.

### 20.3 Signing, leadership and idempotency

SignerGateway is a separately privileged process. Authenticate requests from RiskGate; recompute digest and verify policy, chain_id, executor, selector, value, fees, amount, active lease epoch and expiry before signing. Deny the old sender direct key/KMS access. Fail closed if leadership cannot be established. Reconcile previously signed bytes before failover; they can still be broadcast while their on-chain conditions remain valid.

execution_id identifies the economic execution and survives fee replacement. Distinguish it from plan digest and tx_hash. Domain-separate by chain_id and executor. Set consumed[execution_id] before external calls. A revert rolls it back; success prevents duplicate success through another operator. A new random ID cannot bypass governor resource conflicts. Revalidate and re-reserve after revert. Reconcile pending executions and pause the previous contract before handing authority to a replacement deployment.

### 20.4 Callback contexts and ABI

One flash loan per execution. FinancingContext binds lender, asset, amount, maxPremium and phase. HopContext separately binds pool, deltas, amount limits, index and payload digest. Expected counts are adapter-specific. One context cannot overwrite the other. Reject wrong caller, selector, stage, amount and duplicated/missing callbacks. Test one flash callback containing two valid V3 swap callbacks. Close every context on completion.

Generate Rust bindings from the contract ABI. Bind schema_version, execution_id, config_epoch, funding plan, route, minProfit and deadline. Each hop specifies protocol/pool/tokens/amount policy/minOut and protocol limit. Check encode, decode and hash with common golden vectors. Reject unknown enums, excessive lengths and disconnected routes. Security or economic changes advance configEpoch. Core swaps use ERC20/WETH with msg.value=0. Native wrapping, nonstandard tokens and compressed calldata require separately reviewed support.

### 20.5 Loss ledger

Store amounts in original asset units and evaluate risk in ETH wei using a dated conservative quote. Keep gas deposits, sweeps and donations outside trading P&L. GMX creates no financial exposure. Define:

- LossSpent24h = sum of max(0, −PnL_i) over included attempts in a rolling 24-hour window. Profits do not replenish this budget within the window.
- PendingReserve = sum of approved upper cost bounds for unresolved nonce groups. Within one group take the highest exposure among mutually exclusive replacements. Isolate any nonce outside the system's control.
- Admit only when LossSpent24h + PendingReserve + NewReserve ≤ LossCap24h and gas, strategy and wallet caps pass. Immediately record provisional included losses. Correct after reorg, preserving reserves for transactions that become pending again.

Distinguish included success, included revert and non-inclusion. UNKNOWN remains unresolved. Report net results before and after infrastructure expenses. Valuing tokens in ETH does not sell them. Pre-live win estimates are scenarios. CANARY is an explicitly budgeted experiment; remain in SHADOW without adequate justification.

### 20.6 Durable records and adapter qualification

JournalRecord includes schema_version, event_id, request/execution_id, sequence, boot_id, timestamps and payload checksum. Acknowledge durable intent and signed bytes before broadcast. Stop on failed fsync or inadequate space. Reapply receipts idempotently by tx_hash/block_hash/status. Recover a torn tail at the last verified record without forgetting a possibly broadcast transaction. Restrict access to signed bytes and exclude them from telemetry. Test backup restore, schema migration and compatible rollback. Under log pressure preserve all decision-relevant state.

For each adapter record source pin, ABI/implementation, token policies, exact-input/output capabilities, fee rule, callbacks, push/pull, rounding, pause/upgrade behaviour, read-set, snapshot mechanism, cost model, failure classes and fork coverage. Unsupported capabilities remain disabled.

### 20.7 Additional scenarios

| ID | Exercise and required result |
|---|---|
| E19 | Missing ticks, sequence gap, deep reorg or clock restart. Withhold readiness; recover without inventing state. |
| E20 | Partition leaves stale sender alive. Reject old-epoch signing and reconcile existing signatures before leadership resumes. |
| E21 | Two wallets share execution_id, then replacement/revert/reorg. At most one success on canonical state; revalidate retries and reconcile once. |
| E22 | Loan plus two V3 hops with invalid callbacks or a changed premium. Valid nesting works; reject violations without spending inventory. |
| E23 | Mix gains, losses, UNKNOWN, replacements, donations and day boundaries. Enforce rolling 24-hour budget without double reserves or profit resets. |
| E24 | Change schema, enum, config or msg.value. Require consistent Rust/Solidity rejection, shared vectors and epoch enforcement. |
| E25 | Interrupt writes, corrupt tail, repeat receipt and migrate schema. Recover without forgetting broadcast or double accounting. Stop if trust cannot be restored. |
| E26 | Different V2 fee formula or incompatible ABI/implementation. Quarantine until exact version and capabilities are verified. |

### 20.8 Outstanding decisions and owners

Integration engineering must close dependency compatibility, licensing, pins and adapter tests. Chain integration must verify deployed addresses, implementations and actual ordering policy in a dated manifest. The §1 snapshot narrows the first route only. Implementation engineering must compile interfaces and generate ABI, bindings and shared vectors. The owner chooses budgets; the operator calibrates time, concurrency, resource, storage and economic thresholds. GMX readers and optional AI/CEX/performance work need independent admission evidence. Funding requires deployment and settlement tests plus the review in §1. Production acceptance requires G0–G6 and applicable E/H reports.

## 21. Core interfaces and build packages (13.3)

### 21.1 Contract payload dictionary

Set schema_version=1 and MAX_HOPS=4. Support two to four exact-input swaps, one lender and one borrowed asset. Compile the Solidity definition under contracts/interfaces, then generate Alloy bindings. Preserve field order; compatibility review is mandatory for changes after freezing. Derive selectors from the compiled interface.

| Type | Fields in encoding order | Rules |
|---|---|---|
| ExecutionHeader | uint16 schemaVersion, bytes32 executionId, uint64 configEpoch, uint64 deadline, uint256 minProfit | Version 1, nonzero unused ID, current epoch. Chain seconds: block.timestamp ≤ deadline and deadline − block.timestamp ≤ maxDeadlineAhead. Positive minProfit at least the asset floor. |
| FundingParams | uint32 sourceId, address asset, uint256 amount, uint256 maxPremium | Registered source; one asset; positive amount within cap. No arbitrary lender address. §1 governs live premium eligibility. |
| SwapHop | uint32 adapterId, address pool, address tokenIn, address tokenOut, uint256 minAmountOut, uint160 sqrtPriceLimitX96 | Registered adapter/pool/version, positive minimum output. Zero price limit for V2; correct range and direction for V3/Algebra under the adapter. |
| ArbParams | ExecutionHeader header, FundingParams funding, SwapHop[] hops | Connected path, no repeated pool. First tokenIn and final tokenOut both equal funding.asset. |

executeArb(ArbParams) is nonpayable. Changing a sourceId or adapterId mapping advances configEpoch. No operator-selected generic target/selector or opaque arbitrary-call payload. New fields require a versioned, typed interface.

### 21.2 Amount and balance semantics

First hop receives exactly the verified loan amount. Each later hop spends only the preceding hop's measured output delta. Consume the entire exact input. Reject partial consumption at a price limit, zero output and unexpected intermediate surplus. Never trust router return values without checking balances. Snapshot unique asset addresses once, including when tokens repeat. Settle and transfer only the borrowed asset's eligible surplus. A swap-callback financing mechanism needs its own accepted schema.

### 21.3 Plan, simulator and signer binding

PlanEnvelope includes chainId, executor, sender, nonce, txType, value=0, calldata, gasLimit, maxFeePerGas, maxPriorityFeePerGas, accessList if used, stateRef, configDigest, costQuoteId, expiresAt, leaseId, leaderEpoch and budgetReservationId. Hash all transaction fields using versioned canonical encoding. Reject unknown fields. Unordered JSON is unsuitable. verdictDigest binds the transaction to simulation and off-chain context.

| Interface | Operation and guarantee |
|---|---|
| StateStore | snapshot(requiredResources) → SnapshotHandle or NotReady. Handle pins a generation for the reader. |
| RiskLedger | reserve(chainId, requestId, amount, nonceGroup) → Reservation. Atomic and idempotent. Update on fee change before signing. |
| WalletCoordinator | acquire(chainId, requestId, wallet) → Lease. Distinguish unsigned release from signed reconciliation. |
| Simulator | verify(plan, snapshot) → Verdict. Include execution effects, costs and compatibility limits. |
| SignerGateway | sign(verifiedEnvelope) → SignedRecord. Verify epoch, policy, expiry and digests. Repeated request returns saved result/status; a different plan cannot use the same ID. |
| Sender | broadcast(signedRecord) → Ack/Unknown/Rejected. Preserve bytes and unresolved reservations. |
| Reconciler | apply(chainObservation) → LedgerUpdate. Idempotent reorg correction; elapsed time cannot settle UNKNOWN. |

Check snapshot validity through signing; resimulate on invalidated read-sets. The on-chain deadline bounds age but cannot guarantee execution against the simulated state.

### 21.4 Configuration schema

| Group | Fields | Admission rule |
|---|---|---|
| Identity | schema_version, chain_id, config_digest, deployment_manifest | Pin every contract, source and adapter. Block broadcast on mismatch. |
| Control | mode, broadcast_enabled, enabled_adapters, signer_ref | Default SHADOW, broadcast_enabled=false. SHADOW cannot reach live signing even when credentials exist. |
| Budget | loss_cap_24h_wei, pending_cap_wei, tx_fee_cap_wei, signer_balance_cap_wei, max_loan_by_asset | Required positive limits before CANARY. Zero disables trading. |
| Timing | max_state_age_ms, max_plan_age_ms, max_deadline_ahead_s, rpc_timeout_ms, pending_alert_age_s | Calibrate limits. Pending alert triggers reconciliation rather than automatic release. |
| Resources | max_candidates, max_simulations, queue_capacity, recorder_space_floor_bytes | Verify under load. Backpressure cannot silently drop state events. |
| Data | checkpoint_interval, rollback_history, retention, backup_target, oracle_policies | Version and restore-test. Retain unresolved ledger entries. |
| Acceptance | build_evidence, fork_evidence, review_evidence, shadow_report, operator_approval | Required evidence must resolve to inspectable reports before live operation. |

Draft configurations may use null. Reject unresolved mandatory settings in CANARY/LIVE. SHADOW can run without live keys or live budgets. Gas-wallet top-ups need explicit caps and authorization. Disabling an adapter invalidates unsent dependent plans while reconciliation of earlier submissions continues.

### 21.5 Build order and acceptance

| Package | Delivery and acceptance |
|---|---|
| B01 | Version/licence matrix, compiler/Rust/EVM and dependency locks. Verify compatibility, licences and reproducibility. |
| B02 | Compiled Solidity interfaces, generated ABI/bindings, configuration/message schemas, shared vectors and decode limits. |
| B03 | StateStore, Recorder, Replay, RiskLedger and nonce lifecycle. Exercise E01–E07, E15, E19–E21 and E23–E25 where applicable, including deterministic replay and crash recovery. |
| B04 | Executor and selected funding/swap adapters. Verify H01–H12 and E13/E14/E17/E22/E24/E26, including valid and rejection paths. |
| B05 | Cycle detection, quoting, sizing and read-only GMX. Check known opportunities, stale-state rejection and independent price reference. |
| B06 | Simulator, RiskGate, SignerGateway, Sender and reconciliation. Demonstrate a full pinned-fork run, rejected signing and UNKNOWN/replacement/reorg recovery. |
| B07 | Live-data SHADOW; accuracy, latency, cost and feasibility by strategy. G5 report includes negative results. No automatic promotion. |
| B08 | Independent review, start/stop drill, owner-approved CANARY and applicable G0–G6 evidence. |

Recording may start after B03 while B04/B05 are built. Packages specify deliverables rather than durations or completed work.

### Unified acceptance matrix and chain binding — 13.10

NonceGroup is (chainId, sender, nonce). Lease binds chainId, sender, nonce, leaderEpoch and requestId. Idempotency keys are (chainId, component, requestId); reject reuse with different payloads. Reservation binds chainId, nonceGroup, asset/unit, valuationRef, globalBudgetId, amount and status. Enforce per-network and aggregate caps in one ledger transaction; reject on consistency loss. Do not double-reserve mutually exclusive replacements in one group. MC08 includes identical wallet/nonce on two networks, restart and a lost reservation response.

B02 delivers acceptance-matrix.csv as the executable acceptance register. Fields are requirement_id, package, chain_id, source_id, adapter_id, asset, test_name, build_commit, config_digest, block_number/hash, command, result, log_hash, reviewer and status. Start with REQUIRED_NOT_RUN. N/A requires evidence, reason and review and is not PASS. Mark shared tests explicitly; deployment tests have separate rows. Test counts cannot close gates.

| Package | Required coverage in addition to §21.5 |
|---|---|
| B01 | Used C01–C20 sources, version/licence/compatibility locks and three NetworkProfiles |
| B02 | E24 and MC01/MC02/MC05, ABI/messages, identifier dictionary and unified register |
| B03 | E01–E07, E15, E19–E21, E23/E25/E33 and MC06/MC08 for state, ledger, leadership and recovery |
| B04 | Contract-applicable H01–H12, E13/E14/E17/E22/E24/E26–E32/E34, FW01–FW09 per required adapter, MC04/MC05/MC09/MC10 |
| B05 | U04/U07/U08/U37/U38, QV-01–QV-04, §25 and MC03/MC04 for quotes, route coverage and sizing |
| B06 | E08–E11/E16, E20/E21/E23/E24/E29/E33/E34 and MC05–MC10 for simulation, fees, signing and reconciliation |
| B07 | E18, U47 and G5, independent network measurements and insufficient-data findings |
| B08 | G0–G6, roles/recovery/pause per deployment and independent review of enabled components |

Additional MC cases: MC11 fee-regime/operator-fee changes update costs/reserves and invalidate old quotes; MC12 malformed input that may conceal state change revokes network readiness in both editions; MC13 rejects foreign-chain interface/lease/nonceGroup inputs; MC14 permits shared lock-domain funding/swaps only with demonstrated version support; MC15 shared-dependency integrity loss stops every dependent network and exercises each deployment's pause independently; MC16 CI fails any enabled requirement lacking coverage, results or matching evidence. MC11–MC16 belong to applicable G1/G2 tests and B02/B03/B04/B06/B08 packages.

These changes address the six design-review findings. They do not claim generated ABI files, executed FW/MC tests or newly pinned dependencies. Build evidence remains separately scoped in §§23–24.


### 21.6 Interface freeze

Fields and semantics are specified. Freeze the interface only after generating real files, compiling, producing ABI/bindings and passing round-trip/golden vectors. Record changes prompted by actual incompatibilities or failing tests. The current implementation evidence is in §§23–24.

## 22. v4.1 integration record (13.4)

| Source decision | Treatment |
|---|---|
| v4.1 §18, V3 estimator | §13 QV-01..04, B05, E19/E26; explicit cache coverage, rounding and stop reasons. |
| §19, AI | §13 AP-01..04; feature/export parity, output guards and drift monitoring. ONNX and boosted trees are candidates. |
| §16, GMX | Read-only GMX-OBS, parity and signal-value tests. |
| §20, allocation | §6 adopts hysteresis, update cadence and sparse-data policy; separate resource budgets and dimensionless scores. |
| §23, Yul/Huff | §13 YH-01..04; fixed reference, profiling and differential testing. |
| §§21–22, recovery | §§5–6/20 retain protocol-specific repair and reorg handling. A lone snapshot cannot establish recovery. |
| §17, liquidity provision | Removed from execution scope. On-demand flash funding is specified in §19.7. |
| S1–S12 and balance/allowance rules | Preserve write-ahead journal, simulation of the final transaction and pull repayment before clearing approval. |
| §24 and historical implementation appendix | Historical “used” labels and test counts do not establish integration. See §23.5. |

AI, GMX research and Huff optimization do not block core construction. Each optional component requires its own evidence of incremental benefit after costs.

## 23. Strict consistency review (13.7)

### 23.1 Findings register

| ID | Severity | Required correction |
|---|---|---|
| F09 | High | Remove liquidation account discovery and dependencies from atomic-arbitrage readiness. E27. |
| F10 | Critical | Prohibit even temporary use of pre-existing inventory and bound each hop to operation funds. E28. |
| F11 | High | Require exact final balances for supported assets after returning principal and distributing surplus. E28. |
| F12 | Critical | Express minProfit in raw repayment-asset units and apply a conservatively converted off-chain economic test. E29. |
| F13 | High | Restrict execution to WETH/ERC20. Handle forcibly received native ETH separately. E30. |
| F14 | Critical | Measure the exact loan received before swapping. Verify lender-specific pull/push settlement. E31. |
| F15 | High | Check uint256/int256 conversion and actual V3 deltas. E32. |
| F16 | Critical | Revoke readiness when unknown feed input can hide a state change. E33. |
| F17 | Medium | Separate pinned sources and partial local checks from integration, deployment and audit evidence. |
| F18 | High | A local reservation cannot guarantee external liquidity or freeze implementation/configuration. Recheck and fail closed. E34. |

### 23.2 Exact atomic accounting

Before borrowing, record B0[t] for every unique asset in funding and route. Let q be the asset, A > 0 its principal and F the actual premium bounded by maxPremium. After authenticating the first funding callback, require balance(q) − B0[q] = A. Reject shortages or unexplained excess. This check assumes a supported standard token with an honest balanceOf.

Only A funds hop one. Later hops receive only the measured output of the preceding hop. Bound callback payment to the current hop's input. Keep operation funds separate from B0 throughout, even when tokens repeat. Schema1 requires full exact-input consumption and positive output; partial fills, split inputs and accumulation of intermediate profits need separate support.

Synthetic accounting vector, in one asset's raw units: initial balance 7, principal 100, illustrative fee 1, post-route balance 111. Repaying 101 leaves 10, of which 7 is prior inventory and **3** is transferable surplus. At identical starting state, floor 3 passes and floor 4 reverts. The nonzero fee tests accounting; §1 separately restricts live funding.

Define Broute[q] immediately after the final swap and before repayment. Use checked arithmetic:

```text
S = Broute[q] - B0[q] - A - F
Broute[q] >= B0[q] + A + F + minProfit
```

S is denominated in q after swap and financing fees and before operator gas. Keep A+F and the necessary allowance until a pull lender finishes collection; a push lender receives repayment during its callback. After the lender returns and settlement is verified, clear operating approvals, transfer S to the immutable beneficiary and measure its actual increase ≥ minProfit. The beneficiary must be distinct from the executor, lender and route pools.

At completion require Bfinal[t] = B0[t] for each monitored supported asset. Unexpected surplus in an intermediate asset reverts. Never use prior balances to cover repayment or distribute them as profit. Fee-on-transfer, rebasing and hooked tokens are unsupported by default. Invariants apply to the defined asset and permission set. Do not grant general approvals or execute arbitrary external calls.

### 23.3 Economic profit and numeric bounds

RiskGate chooses the smallest positive raw amount m in q, rounded upward, satisfying both:

```text
V_low(m,q,StateRef) ≥ C_max + ProfitTarget_ETH + RiskBuffer_ETH
m ≥ configuredFloor[q]
```

V_low is monotone, conservatively valued in ETH wei with explicit decimals and price direction. C_max covers costs outside S. Count DA and L2 gas once. Reject stale or unverifiable valuation and reliance solely on manipulable spot prices in the opportunity pool. Require expected S ≥ m. A token profit floor cannot by itself guarantee positive operator P&L.

Use checked additions, subtractions, products and casts with sufficiently wide intermediates and documented mulDiv rounding. A V3 exact input must be in [1, int256.max] before casting. Require the owed delta to be positive, in the expected token and no greater than the hop allocation. Verify the output actually received. Zero/zero callback deltas cannot represent a successful core swap. Bound payload and hop lengths before unbounded copying or allocation. Test zero, int256.max, int256.max+1 and uint256.max.

### 23.4 External failures and recovery

Unknown or truncated input or a gap that could conceal state changes invalidates the state generation and signing readiness. Resume only after contiguous catch-up or verified bootstrap. Ignore unknown data only when the pinned protocol establishes that it cannot affect state. Recheck funding liquidity, eligibility and fees for the plan and simulation. A subsequent change may cause a budgeted revert. No silent lender fallback in signed plans.

Bind adapters to dated chain/address/code/implementation/configuration records. Invalidate on relevant proxy, plugin, fee or pause changes. Background checks cannot preclude an upgrade between simulation and inclusion. Monitor forced native ETH separately from trading funds. If sweepNative exists, restrict it to admin, fixed beneficiary and no active execution; verify success, prevent reentrancy and emit an event. Registry changes with economic/security effect advance on-chain configEpoch. A signed transaction can still circulate after local lease expiry. On-chain epoch, deadline, pause or consumed nonce enforce invalidation.

### 23.5 Source and test evidence

MEV_Official_Sources_13_6.zip contains 12 official snapshots: OpenZeppelin, Uniswap V3 core/periphery, V2 core/periphery, Aave Origin, Aave Address Book, Balancer V2, AlgebraV1.9, GMX Synthetics, Alloy and REVM. sources.lock.json records commits; FILE_SHA256.json and excluded-files.json describe content and omissions. Some large files, outputs and resources were excluded and unresolved submodules were not fetched. Foundry and Nitro are outside this archive.

evidence/validation.json records an OpenZeppelin harness compiled with solc 0.8.30 and 137 local Uniswap V3 math checks using solc 0.7.6 and a local EVM. They cover FullMath and parts of TickMath. They do not close dynamic SwapMath or multi-tick quote verification. Later SwapMath fixture evidence is in §24. The full upstream suites, Cargo/Forge suites, Arbitrum fork and integrated executor were not demonstrated by this evidence. No independent project audit is recorded.

Historical status labels: SOURCE_PINNED for archived snapshots, PARTIAL_LOCAL_VALIDATION for tested components, NOT_INTEGRATED for the system and DEPLOYMENT_UNVERIFIED for the deployment review at this revision. §1 adds a subsequent read-only observation of one route. Neither a pin nor an address observation establishes production approval.

### 23.6 Additional acceptance tests

| ID | Required result |
|---|---|
| E27 | Inspect selectors and dependencies. No liquidation, GMX order or persistent-debt paths; no signer access from observer. |
| E28 | Seed balances, repeat an asset, inject a partial fill and intermediate surplus. Prove no temporary use of inventory and exact final balances on success. |
| E29 | Vary decimals, invert price orientation, compare inclusive/itemized fees and stress rounding. Check minProfit units, no double counting and stale-valuation rejection. |
| E30 | Reject nonzero msg.value. Exclude forced ETH from trading P&L. Reject unauthorized, reentrant or redirected sweep. |
| E31 | Deliver too little/too much loan, spoof caller/initiator or repeat callback. No swap before exact receipt. Pull and push settlement succeed only with correct timing. |
| E32 | Exercise signed/unsigned boundaries, wrong deltas, zero/zero callback and oversized payload. No wraparound or overpayment. |
| E33 | Inject unknown state-affecting input or gap, then recover. Old generation stays invalid; no signing before verified readiness. |
| E34 | Change liquidity, premium, implementation or configuration after quote. Revalidate or reject and account once for an included failed attempt. |

E27–E34 are pending implementation tests. Attach to G1, applicable fork tests in G2, formal scope G3 and independent review G4. Editorial review closes no release gate. References: [Aave loans](https://aave.com/docs/aave-v3/guides/flash-loans), [Arbitrum fee components](https://docs.arbitrum.io/how-arbitrum-works/deep-dives/gas-and-fees), UniswapV3Pool.sol and IUniswapV3SwapCallback.sol at commit e3589b192d0be27e100cd0daaf6c97204fdb1899.

## 24. Acceptance criteria and test-evidence audit (13.8)

Reference archive: MEV_13_7_Strict_Test_Evidence.zip. Total **468** = 137 reference-library checks + 4 reference cases + 320 independent one-step SwapMath comparisons + 7 local FlashFixture scenarios. Thus 461 are mathematical checks and seven exercise the helper cycle. Count the 137 once. Local prices were prepared for the fixture, funding used V3 flash, the fork run did not complete, and market profitability was not measured.

| Acceptance item | What was observed | Still required on actual executor |
|---|---|---|
| E13 | Fixture rejected an unauthorized operator at entry. | Reject callbacks from wrong address/stage; preserve funding context across hops and clear it at completion. Use an EIP-1153-capable EVM if transient storage is used. |
| E14 | Fixture closed a valid two-hop cycle. | Reject a path with paper profit in an intermediate asset that cannot repay, even with pre-existing inventory. |
| E28 | Local balance preservation, partial-fill rejection and surplus threshold checked. | Exercise a repeated asset on a longer route. Track spending during each hop and prove the property on the final executor. |
| E31 | V3 flash settlement observed locally. | For enabled paths, test Aave pull and Balancer push separately. Inspect allowances after the lender returns on a pinned fork. |
| E32 | A limited single-step arithmetic domain was compared. | Check executor casts at int256.max and one above, rejecting invalid deltas without paying. |

Additional boundary cases remain unexecuted in this review:

1. **E20/E24.** Alter any signed fee field after simulation, even below the cap. The old certificate must be rejected; require new simulation and approval for the altered bytes. A changed background estimate alone does not change those bytes.
2. **E24/H12.** A successful pause advances configEpoch. After unpause, reject pre-pause plans even with valid nonce/future deadline. Accept a valid new-epoch plan. Earlier included transactions remain effective.
3. **E24.** Equality at block.timestamp = deadline is accepted by the contract time check; the upper maxDeadlineAhead boundary is inclusive. Test both endpoints and one second beyond each. The engine may independently expire observations using local monotonic milliseconds. Never compare that clock directly with chain timestamp seconds.

## 25. Arbitrage discovery, pricing and sizing algorithms (13.9)

The algorithms below are design choices for atomic routes within the approved registry. Their implementation and comparative benchmarks remain outstanding. GMX is a read-only signal.

### 25.1 Incremental short-route index

Represent directed edges by pool address and swap direction. Preserve parallel pools between the same token pair. Off the critical path, use depth-limited DFS per eligible funding asset to enumerate every closed path with two to four edges. Disallow repeated pools; permit repeated tokens. Emit a route each time it returns to the origin and keep exploring if hops remain. A→B→A→C→A through four distinct pools is a required case. Starting asset and orientation are part of route identity because they determine funding and fee order.

Maintain a reverse index from every dependency to affected routes. Reprice after pool, lender, shared fee or gas-valuation changes. Topology changes require rebuilding/updating the route list and its version. Marginal price may rank candidates. Pruning requires a valid upper bound or an explicit incomplete-coverage result. Benchmark memory and rebuild time as graph density grows. Compare line graph + modified Bellman–Ford on the same graph and execution constraints.

### 25.2 V2 multi-hop sizing with different fees

Assume distinct independent constant-product pools, fixed state and standard balances. For input reserve X, output reserve Y and retained fee factor γ=n/d, continuous hop output is g(x)=nYx/(dX+nx). Initialize A=B=1 and C=0. If composed output is Ax/(B+Cx), append a hop using **all old coefficient values**:

```text
A' = n Y A
B' = d X B
C' = d X C + n A
```

A common positive divisor may reduce all three coefficients. For a closed route, let λ equal 1 plus a linear per-unit flash fee; §1 sets eligible live financing charges to zero. With size-independent gas cost, the continuous profit derivative is AB/(B+Cx)² − λ. For C>0 the interior candidate is x*=(√(AB/λ)−B)/C. Clip it to the admissible interval and test the boundaries. The derivation permits different fees by hop. Near thresholds use wide-integer squared comparisons around the root rather than a floating-point decision.

Evaluate integer execution with the deployed rounding at **each hop**, the actual funding fee and gas. Use the continuous solution as a search seed. Stepped fees, integer rounding and variable gas can change the best executable size.

### 25.3 Integer sizing with a certified optimality gap

Let P(x) be net return in one unit on a fixed state and cost model. Maintain the best executable integer size and its value L. Partition the integer search interval by branch-and-bound. Each interval [a,b] needs a valid upper bound U on profit for every size in it. If output is provably monotone and can be bounded at b, subtract principal a and valid lower bounds for gas and financing fees over the entire interval, in the same unit. For V2 a continuous envelope can tighten the upper bound. Account for actual fee rounding, including downward rounding. Never substitute the last successful quote for an upper bound at an unquotable endpoint or assume an unproved monotonicity property for a dynamic adapter.

Prune when U≤L. At timeout report max(0, maximum open U − L) only if valid bounds cover every remaining interval. The guarantee applies only to that state, model and domain. Without a valid bound report “best size evaluated; gap unknown.” If no sample is executable, submit nothing. Compare the benefit of tightening the gap against the cost of delaying the decision. Grid search or local Newton steps may prioritize samples where appropriate.

### 25.4 V3, Camelot and economic comparison

Match deployed integer rounding across ticks and bitmap words. Test both directions, price limits, gaps and stops before full input consumption. Each Camelot deployment requires its own adapter, fee model and reference. Crossing a tick may change liquidity, derivative and gas; by itself it does not prove multiple profit peaks. A reference quoter validates output at a given size, not global optimality.

Benchmark on identical snapshots, hardware and deadlines:
1. Eligible-route recall against independent exhaustive enumeration on small graphs.
2. Quote error in raw units and chosen-size profit gap versus exhaustive search over small integer domains.
3. End-to-end event-arrival-to-decision p99 and out-of-sample replay expected value after fees and failures. Report unfinished candidates and the fraction without a certificate of optimality.

Convex CFMM routing is a useful research reference for flexible routes. Split flows and fixed-cost formulations have a different feasible set from a single atomic cycle. Compare realized outcomes only under equivalent execution constraints.

References: [V2 mathematics](https://github.com/Uniswap/v2-periphery/blob/master/contracts/libraries/UniswapV2Library.sol), [pinned V3 swap loop](https://github.com/Uniswap/v3-core/blob/e3589b192d0be27e100cd0daaf6c97204fdb1899/contracts/UniswapV3Pool.sol), [University of Zurich line-graph study, 2025](https://www.blockchain.uzh.ch/publication/a-line-graph-based-framework-for-identifying-optimal-routing-paths-in-decentralized-exchanges/), [Angeris et al., CFMM routing](https://web.stanford.edu/~boyd/papers/cfmm_routing.html), [Diamandis et al., decomposition algorithm](https://arxiv.org/abs/2302.04938). Bounded enumeration, dependency indexing, coefficient composition and bound-certification rules are engineering choices or derivations for this specification.

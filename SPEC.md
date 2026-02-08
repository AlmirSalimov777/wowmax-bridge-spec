# WOWMAX Stellar-Ethereum Decentralized Bridge
## Technical Specification v1.0

**Status:** Release Candidate  
**Authors:** WOWMAX Technical Team  
**Last Updated:** January 2026

---

## Table of Contents

0. [Design Goals & Non-Goals](#0-design-goals--non-goals)
1. [Executive Summary](#1-executive-summary)
2. [System Architecture](#2-system-architecture)
3. [Consensus & Finality](#3-consensus--finality)
4. [Cryptographic Primitives](#4-cryptographic-primitives)
5. [Transfer Protocol](#5-transfer-protocol)
6. [Smart Contracts](#6-smart-contracts)
7. [State Machine](#7-state-machine)
8. [Challenge & Dispute Resolution](#8-challenge--dispute-resolution)
9. [Validator Economics](#9-validator-economics)
10. [Keeper Economics](#10-keeper-economics)
11. [Storage & State Management](#11-storage--state-management)
12. [Risk Management](#12-risk-management)
13. [Emergency & Failure Handling](#13-emergency--failure-handling)
14. [Operational Procedures](#14-operational-procedures)
15. [Governance & Upgrades](#15-governance--upgrades)
16. [Security Analysis](#16-security-analysis)
17. [Protocol Constants & Parameters](#17-protocol-constants--parameters)
18. [Implementation Guide](#18-implementation-guide)
19. [Appendices](#19-appendices)

---

## 0. Design Goals & Non-Goals

### 0.1 Design Goals

1. **Decentralization**: No single point of failure; 7-of-10 threshold multisig (individual ECDSA signatures, not cryptographic TSS/MPC)
2. **Security**: Economic security through staking, slashing, and challenge mechanisms
3. **Speed**: Sub-5-minute transfers for small amounts (Tier 1/2)
4. **Verifiability**: All state transitions independently verifiable on-chain
5. **Sustainability**: Self-funding through fees covering validator rewards and storage costs

### 0.2 Explicit Non-Goals

1. **Pure trustless bridge**: We explicitly accept validator-backed security with trust-minimization mechanisms rather than full light-client verification (too expensive on Soroban)
2. **Instant finality**: We wait for Ethereum consensus finality for large transfers
3. **Unlimited throughput**: Deliberate caps for risk management
4. **Multi-chain support**: Initial version supports only Ethereum ↔ Stellar
5. **Arbitrary message passing**: Only token transfers, not general cross-chain calls
6. **Arbitrary ERC-20 support (v1)**: v1 supports only whitelisted Ethereum-native stablecoins (USDC, USDT, DAI) where 1 token ≈ $1 USD. On the Stellar side, the bridge mints wrapped representations (wUSDC, wUSDT, wDAI) — these are **distinct from any native Stellar-issued tokens** (e.g., Circle's native Stellar USDC). This simplifies tier limits without requiring price oracles. Future versions may add oracle support for other tokens.
7. **Price oracles**: No on-chain price feeds in v1; USD-denominated limits apply only to whitelisted Ethereum ERC-20 stablecoins

**CRITICAL DISCLAIMER:**

The bridge does **NOT** guarantee price stability, redemption value, or liquidity of any token. All peg risk, issuer risk (e.g., USDC blacklisting), and market risk remain **entirely with the user**. The bridge transfers tokens as-is; it makes no representations about their value on either chain. Wrapped tokens on Stellar (wUSDC, wUSDT, wDAI) are backed solely by the corresponding ERC-20 tokens locked on Ethereum — they are not redeemable through native Stellar issuers (e.g., Circle).

**NON-CUSTODIAL DESIGN:**

The bridge never takes discretionary custody of user funds. All asset movements are strictly rule-based and governed by signed messages and on-chain logic. No single party (including validators, operators, or governance) can unilaterally move, freeze, or redirect user funds outside of the protocol rules defined in this specification. However, a colluding supermajority of validators (≥7 of 10) could theoretically sign fraudulent transfers — this residual custody risk is mitigated by economic staking, slashing, and the challenge mechanism (see §1.4, §1.7 Trust Assumption #1, and §16 Security Analysis).

**STELLAR TOKEN LANDSCAPE NOTE:**

The Stellar network has its own native stablecoin ecosystem that is distinct from Ethereum's:
- **USDC on Stellar** is issued natively by Circle and is redeemable 1:1 via Circle's infrastructure. It is **NOT** the same asset as the bridge's wrapped wUSDC.
- **USDT on Stellar** was deprecated by Tether and is no longer actively issued or supported on Stellar.
- **DAI** does not exist natively on Stellar in any form.

The bridge mints **wrapped tokens** (wUSDC, wUSDT, wDAI) that represent locked ERC-20 assets on Ethereum. Users and integrators **must not confuse** bridge-minted wrapped tokens with native Stellar-issued assets. Wrapped tokens carry additional risk layers (bridge security, Ethereum smart contract risk) that native Stellar tokens do not.

---

## 1. Executive Summary

### 1.1 Architecture Overview

The Stellar-Ethereum Bridge is a decentralized, validator-backed bridge enabling bidirectional token transfers between Ethereum and Stellar networks. The bridge uses:

- **Threshold Multisig (7-of-10)**: 7-of-10 validators must independently sign each transfer (individual ECDSA signatures collected by relayer, NOT a cryptographic TSS/MPC scheme)
- **Optimistic Processing**: Transfers mint immediately with challenge window
- **Checkpoint Verification**: Periodic full proof verification for security audits
- **Soroban Smart Contracts**: Full bridge logic on Stellar via Soroban

```
┌─────────────────────┐                           ┌─────────────────────┐
│      Ethereum       │                           │       Stellar       │
│   Bridge Contract   │                           │   Soroban Contract  │
└──────────┬──────────┘                           └──────────┬──────────┘
           │                                                 │
           │                                                 │
           │  Lock tokens ─────────────────────────────────► │  Mint tokens
           │               Validators observe & sign         │
           │                                                 │
           │  Release tokens ◄───────────────────────────────│  Burn tokens  
           │               Validators observe & sign         │
           │                                                 │
           │                                                 │
           └────────────────────┬────────────────────────────┘
                                │
                    ┌───────────┴───────────┐
                    │   Validator Network   │
                    │  (10 nodes, 7-of-10)  │
                    └───────────────────────┘
```

### 1.2 Key Properties

| Property | Value |
|----------|-------|
| Trust Model | 7-of-10 validator threshold + economic security |
| Latency (ETH→XLM, Tier 1) | ~2-3 minutes |
| Latency (ETH→XLM, Tier 3) | ~15 minutes |
| Challenge Window | 1 hour |
| Minimum Stake per Validator | 100,000 XLM (must satisfy security formula) |
| Daily Volume Cap | $5,000,000 (ETH→Stellar direction only in v1) |
| Supported Tokens (v1) | ERC-20: USDC, USDT, DAI → Stellar wrapped: wUSDC, wUSDT, wDAI |

### 1.3 Performance Characteristics

**Note:** Values below are order-of-magnitude estimates. Actual performance depends on network conditions, signature count, and current limits.

- **Throughput**: ~1,000 transfers/hour (depends on network congestion)
- **Gas Cost (Ethereum)**: ~150,000–200,000 gas per lock/release
- **Resource Cost (Soroban)**: Order of ~1M CPU instructions per transfer (varies with signature count)
- **Storage Footprint**: O(1) per transfer in hot path

### 1.4 Known Risks & Trade-offs

| Risk | Mitigation | Residual Risk |
|------|------------|---------------|
| Validator collusion (7+) | Economic stake, slashing, challenge period | If >6 validators collude, funds at risk |
| Ethereum reorg | Risk-tiered finality requirements | Tier 1/2 may lose funds on deep reorg |
| Soroban storage limits | O(1) bitmap design, TTL management | State bloat over years |
| Smart contract bugs | Audits, gradual rollout, caps | Unknown vulnerabilities |
| Liveness failure | Censorship penalties, force_relay | Temporary unavailability |
| Stablecoin depeg | Only whitelisted stables, monitoring | Tier limits may be incorrect during depeg; wrapped tokens carry dual risk (underlying ERC-20 + bridge) |

### 1.5 Known Limitations of v1

| Limitation | Description | Future Path |
|------------|-------------|-------------|
| Validator-attested beacon→execution linking | Beacon block root to execution block hash mapping relies on 2/3+ validator attestations, not cryptographic SSZ proofs | v2: Full SSZ Merkle proofs from beacon state |
| No on-chain historical proofs | `verify_finalized_with_proof()` not supported; old transfers (>30 days) require external indexer | v2: MMR accumulator for Merkle membership |
| Stablecoins only | v1 bridges Ethereum ERC-20 stablecoins (USDC/USDT/DAI) as wrapped tokens on Stellar; does not interact with native Stellar USDC | v2: Native Stellar USDC integration, oracle support for arbitrary ERC-20 |
| Directional volume caps | Daily volume limits enforced on ETH→Stellar direction only | v2: Symmetric caps on both directions |
| Governance-style BlockOrphaned | Block orphan detection relies on validator consensus, not trustless proof | v2: SSZ canonical chain proofs |

### 1.6 Security Assumptions

> **SECURITY NOTE: Beacon→Execution Linkage**
>
> For v1, beacon→execution block linkage relies on validator attestations (SignedBlockLink). This does NOT introduce a new trust assumption beyond the existing 7-of-10 threshold, because:
> - Validators already sign the TransferMessage containing source_block_root
> - Incorrect linkage implies validator equivocation against finalized Ethereum state
> - Such equivocation is fully slashable and economically irrational
>
> Full trustless SSZ-based verification (beacon light client on Soroban) is deferred to future versions.

> **SECURITY NOTE: Stablecoin Depeg & Wrapped Token Risk**
>
> Tier limits ($1K/$50K/$500K) are **risk controls, not value guarantees**. They assume whitelisted Ethereum stablecoins (USDC/USDT/DAI) maintain approximate 1:1 USD peg. In depeg scenarios:
> - Tier limits may under/over-estimate actual USD risk exposure
> - Governance may invoke emergency pause to prevent further losses
> - **Users bear full price risk on locked assets** — the bridge does not compensate for depeg losses
>
> **Stellar-specific considerations:**
> - Bridge-minted wrapped tokens (wUSDC, wUSDT, wDAI) are **NOT equivalent** to native Stellar-issued assets
> - Native USDC on Stellar (issued by Circle) carries only Circle issuer risk; bridge wUSDC carries Circle risk **plus** bridge security risk (validator collusion, smart contract bugs)
> - USDT is no longer natively issued on Stellar (deprecated by Tether); bridge wUSDT is the only way to access USDT on Stellar, but it depends entirely on the Ethereum ERC-20 USDT backing
> - DAI does not exist natively on Stellar; bridge wDAI introduces MakerDAO's DAI risk into the Stellar ecosystem
> - A depeg event on Ethereum (e.g., USDC depegging) will directly impact the value of the corresponding wrapped token on Stellar, even if native Stellar USDC remains stable
>
> This is standard for all bridges handling wrapped representations of stablecoins.

> **SECURITY NOTE: Pause Semantics**
>
> - **Soft pause**: Blocks initiation of new transfers (lockTokens, send_to_eth). Does NOT block finalization, challenge, cancel, or release paths.
> - **Hard pause**: Blocks initiation and release paths, but allows challenge/finalization/keeper sweeps to safely resolve in-flight transfers and disputes. Governance remains enabled.
>
> This ensures users can always complete in-flight transfers and challenge fraud even during emergency pause.

> **SECURITY NOTE: Upgrade & Replay Protection**
>
> Messages from previous bridge versions or different bridge instances cannot be replayed because the EIP-712 domain separator includes:
> - `name`: "StellarEthBridge"
> - `version`: "1"
> - `chainId`: Target chain ID
> - `verifyingContract`: Bridge contract address
>
> Any domain mismatch causes signature verification to fail.

> **SECURITY NOTE: Time Sources & Clock Skew**
>
> Time-based conditions use:
> - `block.timestamp` on Ethereum (consensus-validated)
> - `env.ledger().timestamp()` on Soroban (ledger close time)
>
> All time comparisons allow for reasonable clock skew (±30 seconds) between chains. Deadline enforcement uses `<=` / `>` comparisons that are robust to minor timing differences.

**Time Semantics (formal definition):**

All deadlines, challenge windows, and TTL calculations are expressed in:
- **Ethereum**: Unix timestamps (seconds since epoch) via `block.timestamp`
- **Soroban**: Ledger close timestamps (seconds since epoch) via `env.ledger().timestamp()`

Soroban ledger timestamps are assumed to be monotonically increasing and within ±30 seconds of real-world time. Cross-chain deadline comparisons (e.g., "deadline passed on source chain") are evaluated independently on each chain using local time sources. The protocol tolerates up to 60 seconds of cross-chain clock drift without security degradation.

### 1.7 Explicit Trust Assumptions (v1)

The security of v1 relies on the following explicit assumptions:

| # | Assumption | Consequence if Violated |
|---|------------|------------------------|
| 1 | ≤6 of 10 validators collude | If 7+ collude, funds at risk |
| 2 | At least one honest challenger exists | If no challenger, fraudulent transfers finalize |
| 3 | Beacon→execution mapping attested honestly | If all attesters lie, ReceiptMismatch proofs fail |
| 4 | Ethereum finality holds (no 2+ epoch reorg) | If deep reorg, Tier 1/2 may lose funds |
| 5 | Ethereum stablecoins maintain approximate peg | If depeg, tier limits miscalibrated; wrapped tokens on Stellar lose value even if native Stellar USDC unaffected |

These are not weaknesses — they are explicit boundaries of the security model. Future versions will reduce assumptions #3 and #4 via trustless SSZ proofs.

---

## 2. System Architecture

### 2.1 Components

#### 2.1.1 Ethereum Bridge Contract

```solidity
contract StellarBridge {
    // State
    mapping(bytes32 => bool) public processedTransfers;
    mapping(address => bool) public validators;
    uint256 public threshold;
    uint256 public nextNonce;
    
    // Whitelisted Ethereum ERC-20 stablecoins only (v1)
    mapping(address => bool) public supportedTokens;
    
    // Events
    event TokensLocked(
        uint256 indexed nonce,
        address indexed token,
        address indexed sender,
        bytes32 stellarRecipient,
        uint256 amount,
        uint256 feeRequired,
        uint256 tip,
        uint256 deadline
    );
    
    event TokensReleased(
        bytes32 indexed transferId,
        address indexed token,
        address indexed recipient,
        uint256 amount
    );
    
    event LockCancelled(
        uint256 indexed nonce,
        address indexed sender,
        uint256 amount
    );
    
    // Core functions
    function lockTokens(
        address token,
        uint256 amount,
        bytes32 stellarRecipient,
        uint256 deadline
    ) external payable;
    
    function releaseTokens(
        bytes32 transferId,
        address token,
        address recipient,
        uint256 amount,
        bytes[] calldata signatures
    ) external;
    
    function cancelLock(
        uint256 nonce
    ) external;
}
```

#### 2.1.2 Soroban Bridge Contract

```rust
#[contract]
pub struct EthBridge;

#[contractimpl]
impl EthBridge {
    /// Initialize bridge with validator set
    pub fn initialize(
        env: Env,
        validators: Vec<ValidatorInfo>,
        threshold: u32,
        config: BridgeConfig,
    ) -> Result<(), Error>;
    
    /// Process incoming transfer from Ethereum (optimistic)
    pub fn receive_from_eth(
        env: Env,
        proof: TransferProof,
    ) -> Result<(), Error>;
    
    /// Lock tokens for transfer to Ethereum
    pub fn send_to_eth(
        env: Env,
        eth_recipient: BytesN<20>,
        token: Address,
        amount: i128,
    ) -> Result<u64, Error>;
    
    /// Challenge a pending transfer with fraud proof
    pub fn challenge_transfer(
        env: Env,
        transfer_id: BytesN<32>,
        fraud_proof: FraudProof,
    ) -> Result<(), Error>;
    
    /// Finalize transfer after challenge window
    pub fn finalize_pending(
        env: Env,
        transfer_id: BytesN<32>,
    ) -> Result<(), Error>;
}
```

#### 2.1.3 Wrapped Token Contract

The bridge deploys a wrapped token contract on Stellar for each supported Ethereum asset:

> **IMPORTANT: Wrapped vs Native Tokens on Stellar**
>
> These wrapped tokens (wUSDC, wUSDT, wDAI) are **bridge-specific Soroban contracts**, NOT native Stellar-issued assets. In particular:
> - **wUSDC ≠ native Stellar USDC** (Circle-issued). They are separate tokens with separate risk profiles.
> - **wUSDT** has no native Stellar equivalent (Tether deprecated Stellar USDT).
> - **wDAI** has no native Stellar equivalent.
>
> Integrators and UI developers MUST clearly label these as wrapped/bridged tokens to avoid user confusion with native Stellar assets.

```rust
#[contract]
pub struct WrappedToken;

#[contractimpl]
impl WrappedToken {
    /// Only bridge contract can mint
    pub fn mint(env: Env, to: Address, amount: i128) -> Result<(), Error> {
        let bridge = env.storage().instance().get::<_, Address>(&BRIDGE_KEY)?;
        bridge.require_auth();
        // ... mint logic
    }
    
    /// Only bridge contract can burn
    pub fn burn(env: Env, from: Address, amount: i128) -> Result<(), Error> {
        let bridge = env.storage().instance().get::<_, Address>(&BRIDGE_KEY)?;
        bridge.require_auth();
        from.require_auth();  // User must also authorize
        // ... burn logic
    }
}
```

**Trust Boundary**: The wrapped token contract has a single admin (the bridge contract). The bridge contract is the ONLY address that can mint/burn. This creates a clear trust boundary: security of wrapped tokens depends entirely on bridge contract security.

#### 2.1.4 Validator Node

```
Validator Node Components:
├── Ethereum Watcher
│   ├── Monitors BridgeContract events
│   ├── Tracks consensus state (justified/finalized)
│   ├── Verifies event inclusion
│   └── Canonical chain verification (see §3.1.1)
├── Stellar Watcher  
│   ├── Monitors Soroban events
│   └── Tracks transaction finality
├── ECDSA Signer
│   ├── Signs transfers with validator's secp256k1 key
│   └── Key management (NOT key-share — each validator holds full key)
├── State DB
│   ├── Pending transfers
│   ├── Signed messages
│   └── Checkpoint history
└── API Server
    ├── P2P communication with other validators
    └── Relayer interface
```

#### 2.1.5 Relayer

Independent operators that:
1. Collect validator signatures
2. Submit transactions to destination chain
3. Earn fees for successful delivery

### 2.2 Trust Model

```
Security = min(
    Multisig_threshold_security,  // 7-of-10 must be honest
    Economic_security,           // Total stake > potential theft
    Challenge_mechanism,         // At least 1 honest challenger
    Checkpoint_verification      // Periodic full proof audit
)
```

**Assumptions:**
- Fewer than 7 validators are corrupted at any time
- At least 1 honest relayer/challenger monitors the bridge
- Ethereum and Stellar consensus mechanisms function correctly
- Validators maintain their infrastructure and stake

### 2.3 Explicit Assumptions

1. **Network**: Validators have reliable connectivity to both Ethereum and Stellar nodes
2. **Time**: Clock skew between validators < 30 seconds
3. **Ethereum**: PoS finality works as specified (no 51% attacks)
4. **Stellar**: Soroban contracts execute deterministically
5. **Cryptography**: ECDSA/secp256k1 signatures are secure (the only signature scheme used in this protocol)
6. **Stablecoins**: Whitelisted Ethereum ERC-20 stablecoins maintain ~$1 peg (for tier limit accuracy). Note: depeg of an Ethereum stablecoin affects bridge wrapped tokens on Stellar independently of any native Stellar stablecoin market

### 2.4 Threat Model

#### 2.4.1 Threats Mitigated by Risk Tiers

| Threat | Tier 1 (Fast) | Tier 2 (Standard) | Tier 3 (Safe) | Tier 4 (Paranoid) |
|--------|---------------|-------------------|---------------|-------------------|
| Short reorg (1-2 blocks) | ⚠️ Risk accepted | ✅ Mitigated | ✅ Mitigated | ✅ Mitigated |
| Medium reorg (3-32 blocks) | ❌ Not covered | ⚠️ Risk accepted | ✅ Mitigated | ✅ Mitigated |
| Deep reorg (>32 blocks) | ❌ Not covered | ❌ Not covered | ⚠️ Risk accepted | ✅ Mitigated |
| Finality violation | ❌ Not covered | ❌ Not covered | ❌ Not covered | ⚠️ Rare event |

**Covered Threats:**
- Validator equivocation (double-signing) → Slashing
- Validator censorship → Force relay mechanism
- Relayer MEV → Two-step claim system
- Replay attacks → Domain-separated nonce protection
- Challenge griefing → Challenger bond requirement

**Not Covered:**
- >6 validator collusion
- Ethereum/Stellar consensus failure
- Unknown smart contract vulnerabilities
- Stablecoin depeg events (Ethereum-side depeg propagates to wrapped tokens on Stellar)
- User confusion between wrapped bridge tokens and native Stellar assets

---

## 3. Consensus & Finality

### 3.1 Ethereum Finality Model

Ethereum PoS uses checkpoint-based finality:

```
Slot 0    Slot 32   Slot 64   Slot 96
  │         │         │         │
  ▼         ▼         ▼         ▼
┌───┐     ┌───┐     ┌───┐     ┌───┐
│ E │     │ E │     │ E │     │ E │  ← Epoch boundaries
│ 0 │     │ 1 │     │ 2 │     │ 3 │
└───┘     └───┘     └───┘     └───┘
            │         │
            ▼         ▼
         Justified  Justified
            │         │
            └────┬────┘
                 ▼
            E0 Finalized (when E1 and E2 both justified)
```

**Key Concepts:**
- **Epoch**: 32 slots (~6.4 minutes)
- **Justified**: Checkpoint with 2/3+ attestations
- **Finalized**: Justified checkpoint followed by another justified checkpoint

```rust
pub struct EthConsensusState {
    head_slot: u64,
    justified_checkpoint: Checkpoint,
    finalized_checkpoint: Checkpoint,
}

pub struct Checkpoint {
    epoch: u64,
    block_root: BytesN<32>,
}
```

#### 3.1.1 Canonical Chain Verification (Validators)

Validators must verify that a block is in the canonical finalized chain. This is done off-chain using the Beacon API:

**Beacon API note (illustrative endpoints):**
The endpoint paths shown below are illustrative. Different beacon clients (Lighthouse, Teku, Prysm, Nimbus, Lodestar) may expose equivalent routes with minor differences. Validators MUST obtain:
- (a) the finalized checkpoint root, and
- (b) the canonical beacon block root at a given slot from the finalized state,
using any standards-compliant Beacon API method supported by their client.

**Portability requirement:** Validators MUST NOT rely on a single beacon client implementation or endpoint format. Any standards-compliant Beacon API method that deterministically returns the finalized checkpoint root and the canonical block root at a given slot is acceptable. Validator software SHOULD support multiple beacon client implementations for resilience.

```rust
/// Canonical chain verification procedure for validators
async fn verify_canonical_chain(
    transfer_block_root: BytesN<32>,
    transfer_slot: u64,
) -> Result<bool, Error> {
    let beacon = BeaconClient::new(BEACON_API_URL);
    
    // Step 1: Get current finalized checkpoint
    let finalized = beacon.get_finalized_checkpoint().await?;
    // Example: GET /eth/v1/beacon/states/finalized/finality_checkpoints
    
    // Step 2: Verify transfer_slot is within finalized epoch
    // finalized.epoch covers all slots in that epoch: [epoch*32, (epoch+1)*32 - 1]
    let finalized_epoch_end = (finalized.epoch + 1) * 32 - 1;
    if transfer_slot > finalized_epoch_end {
        return Ok(false);  // Not yet finalized
    }
    
    // Step 3: Get canonical block root at transfer_slot from finalized state
    // (exact endpoint varies by client)
    let canonical_root = beacon
        .get_block_root_at_slot("finalized", transfer_slot)
        .await?;
    // Example: GET /eth/v1/beacon/states/finalized/root?slot={slot}
    // Example: GET /eth/v1/beacon/blocks/{slot}/root
    
    // Step 4: Compare roots
    Ok(canonical_root == transfer_block_root)
}

/// What validators sign attesting to canonical chain
struct CanonicalAttestation {
    transfer_slot: u64,
    transfer_block_root: BytesN<32>,
    finalized_checkpoint: Checkpoint,
    verified_at: u64,  // timestamp
}
```

**Verification Rules:**
1. Transfer block must be at or before finalized epoch
2. Block root must match canonical root from finalized state
3. Multiple validators independently verify before signing
4. If any validator sees different canonical root → halt and investigate

**Canonical verification failure semantics:**
| Scenario | Action |
|----------|--------|
| ≥ threshold (7+) validators agree on canonical | Transfer proceeds |
| ≥ threshold (7+) validators agree NOT canonical | Transfer aborted, BlockOrphaned fraud proof possible |
| < threshold validators disagree | Dissenting validator penalized for delay/false attestation |
| Split opinion (no threshold reached) | Transfer delayed until consensus or deadline expires |

This ensures Byzantine tolerance: a minority of malicious validators cannot block legitimate transfers.

### 3.2 Risk Tiers

```rust
pub enum FinalityTier {
    /// Fast transfers for small amounts
    /// Wait: justified + 8 slots (~1.6 min after justified)
    /// Max: $1,000 (ERC-20 stablecoin units)
    Fast,
    
    /// Standard transfers  
    /// Wait: justified + 32 slots (~6.4 min, 1 epoch)
    /// Max: $50,000
    Standard,
    
    /// Safe transfers for larger amounts
    /// Wait: finalized checkpoint
    /// Max: $500,000
    Safe,
    
    /// Maximum security
    /// Wait: finalized + 32 slots margin
    /// Max: unlimited
    Paranoid,
}

impl FinalityTier {
    /// Determine tier from amount (assumes ERC-20 stablecoin with 6/18 decimals)
    /// 
    /// NOTE: Tier selection uses floor-based normalization (integer division).
    /// This means $1000.99 → $1000 → Tier 1, but $1001.00 → $1001 → Tier 2.
    /// Users SHOULD assume worst-case tier when amount is close to boundary.
    pub fn from_amount(amount: u128, decimals: u8) -> Self {
        let normalized = amount / 10u128.pow(decimals as u32);
        match normalized {
            0..=1_000 => FinalityTier::Fast,
            1_001..=50_000 => FinalityTier::Standard,
            50_001..=500_000 => FinalityTier::Safe,
            _ => FinalityTier::Paranoid,
        }
    }
    
    pub fn check_finality(
        &self,
        transfer_slot: u64,
        transfer_block_root: BytesN<32>,
        consensus: &EthConsensusState,
    ) -> Result<(), FinalityError> {
        match self {
            FinalityTier::Fast => {
                // Transfer must be WITHIN the justified epoch (covered by justification)
                let justified_epoch_end = (consensus.justified_checkpoint.epoch + 1) * 32 - 1;
                ensure!(
                    transfer_slot <= justified_epoch_end,
                    FinalityError::NotYetJustified
                );
                // At least 8 slots of confirmations after the transfer
                ensure!(
                    consensus.head_slot >= transfer_slot + 8,
                    FinalityError::InsufficientConfirmations
                );
            },
            FinalityTier::Standard => {
                // Transfer must be WITHIN the justified epoch
                let justified_epoch_end = (consensus.justified_checkpoint.epoch + 1) * 32 - 1;
                ensure!(
                    transfer_slot <= justified_epoch_end,
                    FinalityError::NotYetJustified
                );
                // At least 32 slots (1 full epoch) of confirmations
                ensure!(
                    consensus.head_slot >= transfer_slot + 32,
                    FinalityError::InsufficientConfirmations
                );
            },
            FinalityTier::Safe => {
                // Transfer must be WITHIN the finalized epoch
                let finalized_epoch_end = (consensus.finalized_checkpoint.epoch + 1) * 32 - 1;
                ensure!(
                    transfer_slot <= finalized_epoch_end,
                    FinalityError::NotFinalized
                );
            },
            FinalityTier::Paranoid => {
                // Transfer must be WITHIN the finalized epoch
                let finalized_epoch_end = (consensus.finalized_checkpoint.epoch + 1) * 32 - 1;
                ensure!(
                    transfer_slot <= finalized_epoch_end,
                    FinalityError::NotFinalized
                );
                // Plus 32 extra slots margin beyond finalized epoch
                ensure!(
                    consensus.head_slot >= finalized_epoch_end + 32,
                    FinalityError::InsufficientMargin
                );
            },
        }
        
        // CRITICAL: Canonical chain verification done separately by validators
        // via verify_canonical_chain() before signing
        Ok(())
    }
}
```

### 3.3 Validator Consensus Mechanism

Validators observe events and reach consensus on transfers:

```rust
pub struct ValidatorConsensus {
    /// Required signatures for valid transfer
    threshold: u32,  // 7
    
    /// Total validators
    total: u32,      // 10
    
    /// Current validator set (stored as Ethereum addresses)
    validators: Vec<ValidatorInfo>,
}

pub struct ValidatorInfo {
    /// Ethereum-style address (last 20 bytes of keccak256(pubkey))
    eth_address: BytesN<20>,
    /// Compressed secp256k1 public key
    public_key: BytesN<33>,
    /// Stake amount
    stake: i128,
    /// Active status
    active: bool,
}

impl ValidatorConsensus {
    pub fn verify_signatures(
        &self,
        message_hash: BytesN<32>,  // EIP-712 digest
        signatures: &[Signature],
    ) -> Result<(), ConsensusError> {
        let mut valid_count = 0;
        let mut seen_validators = HashSet::new();
        
        for sig in signatures {
            // Recover public key from signature
            let pubkey = secp256k1_recover(&message_hash, sig)?;
            
            // Derive Ethereum-style address: keccak256(pubkey)[12..32]
            let pubkey_hash = keccak256(&pubkey);
            let eth_address: [u8; 20] = pubkey_hash[12..32].try_into()?;
            
            // Check signer is active validator
            if !self.is_active_validator_by_eth_address(&eth_address) {
                continue;
            }
            
            // Check not duplicate
            if seen_validators.contains(&eth_address) {
                continue;
            }
            
            seen_validators.insert(eth_address);
            valid_count += 1;
        }
        
        ensure!(
            valid_count >= self.threshold,
            ConsensusError::InsufficientSignatures {
                got: valid_count,
                need: self.threshold,
            }
        );
        
        Ok(())
    }
}
```

---

## 4. Cryptographic Primitives

### 4.1 Signature Format: EIP-712 Only

**CRITICAL**: All signatures in this protocol use EIP-712 structured data signing. NO personal_sign ("\x19Ethereum Signed Message") is used anywhere. This ensures consistency between Ethereum and Soroban verification.

```rust
/// The ONLY signature format used in this protocol
/// Validators sign: keccak256("\x19\x01" || domainSeparator || structHash)
/// Both Ethereum and Soroban verify this same digest

pub const EIP712_PREFIX: [u8; 2] = [0x19, 0x01];
```

### 4.2 Transfer Message Format

Following EIP-712 structured data hashing:

```rust
/// Domain separator for EIP-712
pub struct EIP712Domain {
    name: String,           // "StellarEthBridge"
    version: String,        // "1"
    chain_id: u256,         // Source chain ID
    verifying_contract: Address,
}

/// Transfer message structure
pub struct TransferMessage {
    // Domain identification
    bridge_id: u32,              // Unique bridge instance ID
    source_chain_id: u32,        // Network ID enum (see Appendix D)
    dest_chain_id: u32,          // Network ID enum (see Appendix D)
    
    // Transfer details
    nonce: u64,                  // Sequential, assigned by source contract
    token: BytesN<32>,           // Canonical token ID (see 4.6)
    amount: u128,                // Token amount (native decimals) - ALWAYS u128
    
    // Participants
    sender: BytesN<32>,          // Source chain sender
    recipient_type: u8,          // 0=ETH, 1=Stellar Ed25519, 2=Stellar Contract
    recipient: BytesN<32>,       // Padded/raw address (see 4.6)
    
    // Timing
    deadline: u64,               // Unix timestamp, transfer expires after
    
    // Fees (both fields signed to prevent manipulation)
    fee_required: u128,          // Minimum fee calculated by protocol
    tip: u128,                   // Optional tip from user (fee_paid - fee_required)
    
    // Source verification
    source_tx_hash: BytesN<32>,  // Transaction hash on source chain
    source_block_root: BytesN<32>, // Block root for canonical chain verification
}

/// Network ID constants (NOT passphrase hashes - simple u32 enums for efficiency)
/// See Appendix D for full mapping
pub const ETH_MAINNET_ID: u32 = 1;
pub const ETH_SEPOLIA_ID: u32 = 11155111;
pub const STELLAR_MAINNET_ID: u32 = 0x53544C52;  // "STLR" as u32
pub const STELLAR_TESTNET_ID: u32 = 0x54455354;  // "TEST" as u32
```

### 4.3 Domain Separation

```rust
/// Compute EIP-712 domain separator
pub fn compute_domain_separator(
    name: &str,
    version: &str,
    chain_id: u256,
    contract_address: Address,
) -> BytesN<32> {
    keccak256(abi_encode(
        keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"),
        keccak256(name),
        keccak256(version),
        chain_id,
        contract_address,
    ))
}

/// Type hash for TransferMessage
pub const TRANSFER_TYPEHASH: BytesN<32> = keccak256(
    "TransferMessage(uint32 bridgeId,uint32 sourceChainId,uint32 destChainId,uint64 nonce,bytes32 token,uint128 amount,bytes32 sender,uint8 recipientType,bytes32 recipient,uint64 deadline,uint128 feeRequired,uint128 tip,bytes32 sourceTxHash,bytes32 sourceBlockRoot)"
);

/// Compute transfer hash (EIP-712 digest) - THIS IS WHAT VALIDATORS SIGN
pub fn compute_transfer_hash(
    domain_separator: BytesN<32>,
    message: &TransferMessage,
) -> BytesN<32> {
    let struct_hash = keccak256(abi_encode(
        TRANSFER_TYPEHASH,
        message.bridge_id,
        message.source_chain_id,
        message.dest_chain_id,
        message.nonce,
        message.token,
        message.amount,
        message.sender,
        message.recipient_type,
        message.recipient,
        message.deadline,
        message.fee_required,
        message.tip,
        message.source_tx_hash,
        message.source_block_root,
    ));
    
    // EIP-712 digest: raw byte concatenation (NOT abi_encode!)
    // digest = keccak256(0x19 || 0x01 || domainSeparator || structHash)
    let mut data = [0u8; 66];
    data[0] = 0x19;
    data[1] = 0x01;
    data[2..34].copy_from_slice(&domain_separator.to_array());
    data[34..66].copy_from_slice(&struct_hash.to_array());
    keccak256(&data)
}

/// CRITICAL: transfer_id IS the transfer_hash
/// This is the ONLY definition - used everywhere for:
/// - Replay protection key
/// - Pending transfer storage key
/// - Claim tracking key
/// - Event indexing
pub fn compute_transfer_id(
    domain_separator: BytesN<32>,
    message: &TransferMessage,
) -> BytesN<32> {
    compute_transfer_hash(domain_separator, message)
}
```

### 4.4 Signature Schemes

**Important (Soroban):** EIP-712 is used here as a **deterministic structured hashing scheme** to produce a 32-byte digest for validator ECDSA/secp256k1 signatures. Stellar wallets/accounts do NOT sign EIP-712 messages. On Soroban, the contract verifies ECDSA signatures by recovering the public key and deriving the Ethereum-style address `keccak256(pubkey)[12..32]`.

#### ECDSA with EIP-712 (Both Chains)

**Canonical wire format:** All signatures are encoded as 65-byte compact format: `r (32 bytes) || s (32 bytes) || v (1 byte)`.

```rust
/// Canonical signature format: 65 bytes = r[0..32] || s[32..64] || v[64]
/// 
/// v normalization:
///   - Wire format stores v as 27 or 28 (Ethereum convention)
///   - Soroban secp256k1_recover expects recovery_id as 0 or 1
///   - Conversion: recovery_id = v - 27
///   - Solidity ecrecover expects v as 27 or 28 (no conversion needed)
pub type CompactSignature = BytesN<65>;

/// Helper struct for readability (NOT used in wire format or storage)
pub struct ECDSASignatureFields {
    r: BytesN<32>,
    s: BytesN<32>,
    v: u8,  // 27 or 28 (Ethereum convention)
}

/// Verify EIP-712 signature and recover signer's Ethereum address
pub fn verify_and_recover_eth_address(
    eip712_digest: BytesN<32>,  // NOT wrapped with personal_sign prefix!
    signature: &BytesN<65>,     // Compact format: r || s || v
) -> Result<[u8; 20], CryptoError> {
    let v = signature.to_array()[64];
    // Normalize v: accept both 0/1 and 27/28
    let recovery_id = if v >= 27 { v - 27 } else { v };
    assert!(recovery_id <= 1, "Invalid recovery id");
    
    let sig_bytes: [u8; 64] = signature.to_array()[..64].try_into()?;
    
    // Recover uncompressed public key (64 bytes)
    let public_key = secp256k1_recover(eip712_digest, &sig_bytes, recovery_id as u32)?;
    
    // Derive Ethereum address: last 20 bytes of keccak256(pubkey)
    let pubkey_hash = keccak256(&public_key);
    let eth_address: [u8; 20] = pubkey_hash[12..32].try_into()?;
    
    Ok(eth_address)
}
```

### 4.5 Hash Functions

| Purpose | Algorithm | Output Size |
|---------|-----------|-------------|
| EIP-712 digest | Keccak-256 | 32 bytes |
| Transfer ID | = Transfer Hash (EIP-712) | 32 bytes |
| Merkle proofs | Keccak-256 | 32 bytes |
| Soroban storage keys | SHA-256 | 32 bytes |
| Token canonical ID | Keccak-256 | 32 bytes |
| Eth address derivation | Keccak-256 | 32 bytes (use last 20) |

### 4.6 Canonical Encoding Rules

**CRITICAL: These rules prevent encoding ambiguity bugs (source of 90% of bridge vulnerabilities)**

#### Integer Encoding

```rust
// All integers: big-endian, fixed-width, no padding
pub fn encode_u32(v: u32) -> [u8; 4] {
    v.to_be_bytes()
}

pub fn encode_u64(v: u64) -> [u8; 8] {
    v.to_be_bytes()
}

pub fn encode_u128(v: u128) -> [u8; 16] {
    v.to_be_bytes()
}

pub fn encode_u256(v: U256) -> [u8; 32] {
    v.to_be_bytes()
}
```

#### Amount Type Consistency

```rust
/// Amount is ALWAYS u128 in message format and signatures
/// When executing on Soroban, convert with bounds checking:

pub fn safe_amount_to_i128(amount: u128) -> Result<i128, Error> {
    if amount > i128::MAX as u128 {
        return Err(Error::AmountOverflow);
    }
    Ok(amount as i128)
}

/// When reading from Soroban for signing, convert back:
pub fn safe_amount_to_u128(amount: i128) -> Result<u128, Error> {
    if amount < 0 {
        return Err(Error::NegativeAmount);
    }
    Ok(amount as u128)
}
```

#### Address Encoding

```rust
/// Ethereum address: 20 bytes, left-padded to 32 bytes with zeros
pub fn encode_eth_address(addr: [u8; 20]) -> BytesN<32> {
    let mut result = [0u8; 32];
    result[12..32].copy_from_slice(&addr);
    BytesN::from_array(&result)
}

/// Stellar Ed25519 address: 32 bytes raw public key (NOT StrKey encoded)
/// recipient_type = 1
/// 
/// IMPORTANT: The recipient field MUST contain the raw 32-byte Ed25519 public key,
/// NOT the StrKey (G...) base32 encoding. Do NOT parse StrKey inside contracts.
pub fn encode_stellar_ed25519(pubkey: [u8; 32]) -> BytesN<32> {
    BytesN::from_array(&pubkey)
}

/// Stellar contract address: 32 bytes contract ID
/// recipient_type = 2
pub fn encode_stellar_contract(contract_id: [u8; 32]) -> BytesN<32> {
    BytesN::from_array(&contract_id)
}
```

#### Token ID Encoding

```rust
/// Canonical token identifier (v1: only whitelisted Ethereum stablecoins and their Stellar wrapped representations)
pub enum TokenId {
    /// ERC-20 token on Ethereum (USDC, USDT, DAI)
    EthERC20 { chain_id: u32, address: [u8; 20] },
    
    /// Stellar wrapped token contract (SEP-41 bridge-minted wUSDC/wUSDT/wDAI — NOT native Stellar assets)
    StellarContract { contract_id: [u8; 32] },
}

impl TokenId {
    /// Compute canonical 32-byte token ID
    pub fn to_bytes32(&self) -> BytesN<32> {
        match self {
            TokenId::EthERC20 { chain_id, address } => {
                // 0x01 || chain_id (4) || address (20) || zeros (7)
                let mut data = [0u8; 32];
                data[0] = 0x01;
                data[1..5].copy_from_slice(&chain_id.to_be_bytes());
                data[5..25].copy_from_slice(address);
                keccak256(&data)
            },
            TokenId::StellarContract { contract_id } => {
                // 0x03 || contract_id (32)
                let mut data = [0u8; 33];
                data[0] = 0x03;
                data[1..33].copy_from_slice(contract_id);
                keccak256(&data)
            },
        }
    }
}
```

**INVARIANT: Canonical Token ID Immutability**

For each supported token, the `canonical_token_id → Ethereum address` mapping is **immutable once enabled**:

| Operation | Effect on Token ID | Allowed |
|-----------|-------------------|---------|
| Add new token | Creates new canonical ID | ✅ Yes |
| Disable token | Token ID unchanged, transfers blocked | ✅ Yes |
| Re-enable token | Same canonical ID as before | ✅ Yes |
| Change token address | N/A — would create different ID | ❌ No |

**Rationale:** This prevents governance-level rug scenarios where token mappings could be changed to redirect funds. Once a canonical ID is established for a token, it MUST remain constant for the lifetime of the bridge.

#### ABI Encoding (Ethereum compatibility)

```rust
/// ALWAYS use abi.encode, NEVER abi.encodePacked
/// abi.encodePacked is ambiguous for dynamic types

// ❌ WRONG - ambiguous encoding
let bad = abi_encode_packed(a, b, c);

// ✅ CORRECT - deterministic encoding
let good = abi_encode(a, b, c);
```

**Why `abi.encodePacked` is explicitly forbidden:**

`abi.encodePacked` is banned due to historical collision attacks in cross-chain bridges. When packing dynamic-length types (strings, bytes), different inputs can produce identical outputs:

```
encodePacked("ab", "c") == encodePacked("a", "bc") // collision!
```

This class of ambiguity has contributed to real-world cross-chain bridge vulnerabilities. Using `abi.encode` with fixed-width padding eliminates this risk entirely.

### 4.7 Signed Payload Definition

**What validators sign:**

| Field | In Hash | In Signature | Notes |
|-------|---------|--------------|-------|
| bridge_id | ✅ | ✅ | Prevents cross-bridge replay |
| source_chain_id | ✅ | ✅ | |
| dest_chain_id | ✅ | ✅ | |
| nonce | ✅ | ✅ | Source-assigned unique (global per bridge); replay protection is domain-separated on destination |
| token | ✅ | ✅ | Canonical token ID |
| amount | ✅ | ✅ | u128, native decimals |
| sender | ✅ | ✅ | |
| recipient_type | ✅ | ✅ | |
| recipient | ✅ | ✅ | |
| deadline | ✅ | ✅ | |
| fee_required | ✅ | ✅ | Protocol-calculated minimum |
| tip | ✅ | ✅ | User-provided extra |
| source_tx_hash | ✅ | ✅ | |
| source_block_root | ✅ | ✅ | Critical for canonical verification |

**What validators do NOT sign:**
- Validator signatures themselves
- Relayer information
- Gas prices
- Delivery timestamp

**Signature format:**
- EIP-712 digest only
- NO personal_sign prefix
- Same digest verified on both Ethereum and Soroban

### 4.8 Beacon vs Execution Block Roots

**CRITICAL: Understanding the two "block roots" in Ethereum PoS**

Post-merge Ethereum has two layers:
1. **Consensus Layer (Beacon Chain)**: Uses beacon block roots for finality
2. **Execution Layer**: Uses execution block hashes for transactions/receipts

```
Beacon Block (slot N)
├── state_root
├── body
│   └── execution_payload
│       ├── block_hash (execution)  ← Used for receipt proofs
│       ├── receipts_root           ← Merkle root for receipts
│       └── transactions
└── (beacon block root is hash of entire block)
```

**What `source_block_root` contains:**

In TransferMessage, `source_block_root` is the **beacon block root** because:
1. Canonical chain verification uses Beacon API: `GET /eth/v1/beacon/states/finalized/root`
2. Finality is defined at beacon level (justified/finalized checkpoints)

**Linking to execution layer for receipt proofs:**

For `ReceiptMismatch` fraud proofs, we need execution layer data. The linking rule:

```rust
/// Off-chain: validators track beacon slot → execution block hash mapping
struct BeaconExecutionLink {
    beacon_slot: u64,
    beacon_block_root: BytesN<32>,  // source_block_root in message
    execution_block_hash: BytesN<32>,
    execution_block_number: u64,
}

/// For ReceiptMismatch proofs:
/// 1. Challenger provides execution block header
/// 2. Verify execution_block_hash is in finalized beacon block's execution_payload
/// 3. Verify receipt inclusion in that execution block
```

**Protocol flow for receipt proof verification:**

```
1. ReceiptMismatch proof includes:
   - message (with source_block_root = beacon root)
   - execution_block_header (RLP encoded)
   - receipt_rlp + merkle_proof
   
2. Verification steps:
   a. Verify beacon block root is finalized (via checkpoint)
   b. Extract execution_payload_block_hash from beacon block body
   c. Verify keccak256(execution_block_header) == execution_payload_block_hash
   d. Extract receipts_root from execution_block_header
   e. Verify receipt merkle proof against receipts_root
   
3. Note: Step (b) requires either:
   - Full beacon block in proof (expensive), OR
   - Validator attestation that links beacon root to execution hash (MVP approach)
```

**MVP approach (validator attestation linking):**

For v1, validators attest to the beacon → execution mapping:

```rust
/// Validators sign this when observing a TokensLocked event
struct SignedBlockLink {
    beacon_block_root: BytesN<32>,
    execution_block_hash: BytesN<32>,
    validator_signature: Signature,
}

/// ReceiptMismatch proof includes 2/3+ validator attestations
/// confirming the execution_block_hash matches the beacon_block_root
```

This is a trust assumption (validators attest correctly), but:
- Same validators already sign the transfer
- Mismatch means validators equivocated (slashable)
- Full trustless linking requires SSZ Merkle proofs (future upgrade)

---

## 5. Transfer Protocol

### 5.1 Ethereum → Stellar Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                     ETHEREUM → STELLAR FLOW                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  User                Ethereum           Validators        Stellar   │
│   │                     │                   │               │       │
│   │  1. lockTokens()    │                   │               │       │
│   │────────────────────►│                   │               │       │
│   │                     │                   │               │       │
│   │                     │  2. TokensLocked  │               │       │
│   │                     │      event        │               │       │
│   │                     │──────────────────►│               │       │
│   │                     │                   │               │       │
│   │                     │                   │ 3. Wait for   │       │
│   │                     │                   │    finality   │       │
│   │                     │                   │    (tier)     │       │
│   │                     │                   │               │       │
│   │                     │                   │ 4. Verify     │       │
│   │                     │                   │    canonical  │       │
│   │                     │                   │    chain      │       │
│   │                     │                   │               │       │
│   │                     │                   │ 5. Sign       │       │
│   │                     │                   │    EIP-712    │       │
│   │                     │                   │    digest     │       │
│   │                     │                   │               │       │
│   │                     │                   │ 6. Relayer    │       │
│   │                     │                   │    collects   │       │
│   │                     │                   │    7 sigs     │       │
│   │                     │                   │               │       │
│   │                     │                   │ 7. Submit     │       │
│   │                     │                   │────────────────►      │
│   │                     │                   │    receive_   │       │
│   │                     │                   │    from_eth() │       │
│   │                     │                   │               │       │
│   │                     │                   │               │ 8.    │
│   │                     │                   │               │ Mint  │
│   │                     │                   │               │tokens │
│   │                     │                   │               │       │
│   │                     │                   │               │ 9.    │
│   │                     │                   │               │Start  │
│   │                     │                   │               │chall. │
│   │                     │                   │               │window │
│   │                     │                   │               │       │
│   │                     │                   │               │ 10.   │
│   │                     │                   │               │After  │
│   │                     │                   │               │1 hour:│
│   │                     │                   │               │Final- │
│   │                     │                   │               │ized   │
│   │                     │                   │               │       │
└─────────────────────────────────────────────────────────────────────┘
```

#### Step-by-step:

**Note:** All tier and volume caps are enforced in micro-USD units (6 decimals) for whitelisted Ethereum ERC-20 stablecoins (USDC/USDT/DAI) using token decimals normalization. These caps apply to the Ethereum-side token value; the bridge makes no claims about the market value of wrapped tokens on Stellar.

**1. User locks tokens on Ethereum:**
```solidity
function lockTokens(
    address token,
    uint256 amount,
    bytes32 stellarRecipient,
    uint256 deadline
) external payable {
    // Validate token is whitelisted ERC-20 stablecoin
    TokenConfig memory tokenConfig = supportedTokens[token];
    require(tokenConfig.enabled, "Token not supported");
    require(amount > 0, "Zero amount");
    require(deadline > block.timestamp, "Deadline passed");
    require(deadline <= block.timestamp + 24 hours, "Deadline too far");
    
    // Calculate fees
    uint256 feeRequired = calculateFee(amount);
    require(msg.value >= feeRequired, "Insufficient fee");
    uint256 tip = msg.value - feeRequired;  // Extra is tip
    
    // Normalize to micro-USD (6 decimals) using token decimals
    uint256 microUSD = _normalizeToMicroUSD(amount, tokenConfig.decimals);
    
    // Check tier limit (in micro-USD)
    uint8 tier = _getTierFromMicroUSD(microUSD);
    require(microUSD <= tierLimitsMicroUSD[tier], "Exceeds tier limit");
    
    // Check daily volume (in micro-USD)
    _updateDailyVolume();
    require(dailyVolumeMicroUSD + microUSD <= dailyVolumeCapMicroUSD, "Daily cap exceeded");
    dailyVolumeMicroUSD += microUSD;
    
    // Transfer tokens
    IERC20(token).safeTransferFrom(msg.sender, address(this), amount);
    
    // Assign nonce
    uint64 nonce = nextNonce++;
    
    // Store lock info for potential cancellation
    locks[nonce] = LockInfo({
        sender: msg.sender,
        token: token,
        amount: amount,
        deadline: deadline,
        cancelled: false
    });
    
    // Emit event with BOTH fee fields
    emit TokensLocked(
        nonce,
        token,
        msg.sender,
        stellarRecipient,
        amount,
        feeRequired,
        tip,
        deadline
    );
}

/// User can cancel lock if deadline passed and not yet processed
function cancelLock(uint256 nonce) external {
    LockInfo storage lock = locks[nonce];
    require(lock.sender == msg.sender, "Not sender");
    require(!lock.cancelled, "Already cancelled");
    require(block.timestamp > lock.deadline, "Deadline not passed");
    require(!processedNonces[nonce], "Already processed");
    
    lock.cancelled = true;
    
    // Refund tokens
    IERC20(lock.token).safeTransfer(msg.sender, lock.amount);
    
    emit LockCancelled(nonce, msg.sender, lock.amount);
}
```

**2-5. Validators observe, wait for finality, verify canonical chain:**
```rust
async fn process_eth_lock_event(event: TokensLockedEvent) {
    // Determine tier based on amount (ERC-20 stablecoin assumption)
    let tier = FinalityTier::from_amount(event.amount, event.token_decimals);
    
    // Wait for appropriate finality
    loop {
        let consensus = fetch_eth_consensus().await;
        
        if tier.check_finality(
            event.block_slot,
            event.block_root,
            &consensus
        ).is_ok() {
            break;
        }
        
        sleep(Duration::from_secs(12)).await;  // 1 slot
    }
    
    // CRITICAL: Verify block is in canonical finalized chain
    let is_canonical = verify_canonical_chain(
        event.block_root,
        event.block_slot,
    ).await;
    
    if !is_canonical {
        log::warn!("Block not in canonical chain, skipping");
        return;
    }
    
    // Build and sign transfer message (EIP-712)
    let message = build_transfer_message(&event);
    let digest = compute_transfer_hash(&DOMAIN_SEPARATOR, &message);
    let signature = sign_eip712_digest(&digest);
    
    // Broadcast signature to other validators
    broadcast_signature(message, signature).await;
}
```

**6-7. Relayer collects signatures and submits:**
```rust
async fn relay_transfer(transfer_id: BytesN<32>) {
    // Wait for threshold signatures
    let signatures = collect_signatures(transfer_id, THRESHOLD).await;
    
    // Build proof
    let proof = TransferProof {
        message: load_message(transfer_id),
        signatures,
    };
    
    // Submit to Stellar
    let tx = build_soroban_tx(
        "receive_from_eth",
        vec![proof.to_xdr()],
    );
    
    submit_stellar_tx(tx).await;
}
```

**8-10. Soroban processes transfer:**
```rust
pub fn receive_from_eth(
    env: Env,
    proof: TransferProof,
) -> Result<(), Error> {
    // Verify EIP-712 signatures (same digest format as Ethereum)
    let transfer_hash = compute_transfer_hash(&env, &proof.message);
    verify_threshold_signatures(&env, &transfer_hash, &proof.signatures)?;
    
    // transfer_id = transfer_hash (single definition)
    let transfer_id = transfer_hash;
    
    // Check domain-specific replay protection
    let domain = compute_domain_key(&proof.message);
    check_and_mark_nonce(&env, &domain, proof.message.nonce)?;
    
    // Check deadline
    ensure!(
        env.ledger().timestamp() <= proof.message.deadline,
        Error::TransferExpired
    );
    
    // Check risk limits
    check_risk_limits(&env, &proof.message)?;
    
    // Parse recipient (CORRECT handling by type)
    let recipient = parse_recipient(&env, &proof.message)?;
    
    // Convert amount with bounds check
    let amount_i128 = safe_amount_to_i128(proof.message.amount)?;
    
    // Mint tokens to recipient (optimistic)
    mint_wrapped_tokens(&env, &recipient, amount_i128)?;
    
    // Store pending transfer for challenge window
    // TTL MUST be >= challenge_window + grace_period
    let pending = PendingTransfer {
        message: proof.message.clone(),
        status: TransferStatus::Pending,
        minted_at: env.ledger().sequence(),
        challenge_deadline: env.ledger().sequence() + CHALLENGE_WINDOW_LEDGERS,
        recipient: recipient.clone(),
        amount: amount_i128,
    };
    
    let ttl = CHALLENGE_WINDOW_LEDGERS + GRACE_PERIOD_LEDGERS;
    env.storage().temporary().set(&(PENDING, transfer_id.clone()), &pending);
    env.storage().temporary().extend_ttl(&(PENDING, transfer_id.clone()), ttl, ttl);
    
    // Distribute fees (partial now, partial after finalization)
    distribute_fees_upfront(&env, &proof)?;
    
    // Emit event
    env.events().publish(
        (symbol_short!("transfer"), symbol_short!("received")),
        (transfer_id, proof.message.amount)
    );
    
    Ok(())
}

/// CORRECT recipient parsing
fn parse_recipient(
    env: &Env,
    message: &TransferMessage,
) -> Result<Address, Error> {
    match message.recipient_type {
        0 => {
            // Ethereum address (for reverse direction events)
            Err(Error::InvalidRecipientType)  // Not valid for Stellar destination
        },
        1 => {
            // Stellar Ed25519 account - use account constructor
            // recipient is raw 32-byte public key (NOT StrKey encoded)
            let pubkey = stellar_strkey::ed25519::PublicKey::from_payload(
                &message.recipient.to_array()
            )?;
            Ok(Address::from_account_id(&pubkey))
        },
        2 => {
            // Stellar contract
            Ok(Address::from_contract_id(&message.recipient))
        },
        _ => Err(Error::InvalidRecipientType),
    }
}
```

### 5.2 Stellar → Ethereum Flow

```
┌─────────────────────────────────────────────────────────────────────┐
│                     STELLAR → ETHEREUM FLOW                         │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  User              Stellar           Validators        Ethereum     │
│   │                   │                   │               │         │
│   │ 1. send_to_eth()  │                   │               │         │
│   │──────────────────►│                   │               │         │
│   │                   │                   │               │         │
│   │                   │ 2. Burn tokens    │               │         │
│   │                   │    Emit event     │               │         │
│   │                   │──────────────────►│               │         │
│   │                   │                   │               │         │
│   │                   │                   │ 3. Stellar    │         │
│   │                   │                   │    finality   │         │
│   │                   │                   │    (~5 sec)   │         │
│   │                   │                   │               │         │
│   │                   │                   │ 4. Sign       │         │
│   │                   │                   │    EIP-712    │         │
│   │                   │                   │    digest     │         │
│   │                   │                   │               │         │
│   │                   │                   │ 5. Relayer    │         │
│   │                   │                   │    collects   │         │
│   │                   │                   │    7 sigs     │         │
│   │                   │                   │               │         │
│   │                   │                   │ 6. Submit     │         │
│   │                   │                   │──────────────►│         │
│   │                   │                   │  releaseTokens│         │
│   │                   │                   │               │         │
│   │                   │                   │               │ 7.      │
│   │                   │                   │               │ Verify  │
│   │                   │                   │               │ EIP-712 │
│   │                   │                   │               │ sigs    │
│   │                   │                   │               │         │
│   │◄────────────────────────────────────────────────────────Release │
│   │                   │                   │               │ tokens  │
│   │                   │                   │               │         │
└─────────────────────────────────────────────────────────────────────┘
```

**1. User burns tokens on Stellar:**
```rust
pub fn send_to_eth(
    env: Env,
    sender: Address,
    eth_recipient: BytesN<20>,
    token: Address,
    amount: i128,
) -> Result<u64, Error> {
    sender.require_auth();
    
    // Check pause level
    let pause_level: u8 = env.storage().instance().get(&PAUSE_LEVEL).unwrap_or(0);
    if pause_level > 0 {
        return Err(Error::BridgePaused);
    }
    
    // Validate token is supported
    ensure!(is_supported_token(&env, &token), Error::TokenNotSupported);
    
    // Validate amount
    ensure!(amount > 0, Error::ZeroAmount);
    let amount_u128 = safe_amount_to_u128(amount)?;
    check_risk_limits_outbound(&env, amount_u128)?;
    
    // Calculate fee
    let config = load_config(&env)?;
    let fee = calculate_fee(&config, amount_u128);
    let fee_i128 = safe_amount_to_i128(fee)?;
    ensure!(amount > fee_i128, Error::AmountTooSmallForFee);
    
    // Burn wrapped tokens
    burn_wrapped_tokens(&env, &sender, &token, amount)?;
    
    // Assign nonce (per-domain: direction + token)
    let domain = TransferDomain {
        source_chain: STELLAR_CHAIN_ID,
        dest_chain: ETH_CHAIN_ID,
        token: token.clone(),
    };
    let nonce = increment_nonce(&env, &domain);
    
    // Emit event for validators
    let event = TokensBurnedEvent {
        nonce,
        token,
        sender: sender.clone(),
        eth_recipient,
        amount: amount - fee_i128,
        fee_required: fee,
        tip: 0,  // No tip mechanism on Stellar side for v1
    };
    
    env.events().publish(("transfer", "burned"), event);
    
    Ok(nonce)
}
```

### 5.3 Message Format Specification

Complete binary format for TransferMessage:

```
Offset  Size  Field
------  ----  -----
0       4     bridge_id (uint32, big-endian)
4       4     source_chain_id (uint32, big-endian)
8       4     dest_chain_id (uint32, big-endian)
12      8     nonce (uint64, big-endian)
20      32    token (bytes32)
52      16    amount (uint128, big-endian)
68      32    sender (bytes32)
100     1     recipient_type (uint8)
101     32    recipient (bytes32)
133     8     deadline (uint64, big-endian)
141     16    fee_required (uint128, big-endian)
157     16    tip (uint128, big-endian)
173     32    source_tx_hash (bytes32)
205     32    source_block_root (bytes32)
------
Total: 237 bytes
```

### 5.4 Nonce Management & Replay Protection

**Nonce Assignment Model:**
- **ETH→Stellar**: Nonce is assigned by Ethereum bridge as a **global sequence** (`nextNonce++`). Simple, no per-domain complexity on source.
- **Stellar→ETH**: Nonce is assigned per-domain (source/dest/token) on Stellar side.
- **Replay Protection**: On destination chain, replay bitmaps are **domain-separated** (source/dest/token) regardless of nonce assignment model.

This asymmetry is intentional: Ethereum gas costs make per-domain nonces expensive, while Soroban storage model allows efficient per-domain tracking.

```rust
/// Nonce is assigned by source chain contract
/// Domain-separated to prevent cross-direction/token collisions

#[contracttype]
#[derive(Clone, Hash, PartialEq, Eq)]
pub struct TransferDomain {
    pub source_chain: u32,
    pub dest_chain: u32,
    pub token: BytesN<32>,  // Canonical token ID
}

/// Nonce storage: per-domain
const NONCE_PREFIX: Symbol = symbol_short!("nonce");

pub fn increment_nonce(env: &Env, domain: &TransferDomain) -> u64 {
    let key = (NONCE_PREFIX, domain.clone());
    let nonce: u64 = env.storage().instance().get(&key).unwrap_or(0);
    env.storage().instance().set(&key, &(nonce + 1));
    nonce
}

/// Replay protection: also per-domain
pub fn compute_domain_key(message: &TransferMessage) -> TransferDomain {
    TransferDomain {
        source_chain: message.source_chain_id,
        dest_chain: message.dest_chain_id,
        token: message.token.clone(),
    }
}
```

See Section 11.1 for bitmap-based replay protection on destination.

### 5.5 Fee Model

```rust
/// Fee calculation
pub struct FeeConfig {
    /// Minimum fee in native token (wei/stroops)
    min_fee: u128,
    
    /// Fee in basis points (1 bp = 0.01%)
    fee_bps: u32,
    
    /// Maximum fee cap
    max_fee: u128,
}

impl FeeConfig {
    pub fn calculate_fee(&self, amount: u128) -> u128 {
        let proportional = (amount * self.fee_bps as u128) / 10_000;
        
        // Apply bounds
        let fee = proportional.max(self.min_fee).min(self.max_fee);
        
        fee
    }
}

/// Fee structure in signed message:
/// - fee_required: protocol-calculated minimum (from calculateFee)
/// - tip: user-provided extra (msg.value - fee_required on ETH)
/// 
/// Both are included in signed message to prevent manipulation
/// fee_paid = fee_required + tip
```

**Fee Distribution (with tail payout for security):**
| Recipient | Upfront (at mint) | After Finalization | Total |
|-----------|-------------------|-------------------|-------|
| Validators | 30% | 30% | 60% |
| Relayer | 25% | 0% | 25% |
| Storage Pool | 10% | 0% | 10% |
| Challenger Reserve | 0% | 5% | 5% |

**Rationale for tail payout:** Validators receive only half of their 60% validator reward upfront (30% of total fee at mint). The remaining half (another 30% of total fee) is released after finalization. This creates strong incentive against signing fraudulent transfers — they lose the 30% tail payout and get slashed.

### 5.6 Failure Modes & Recovery

| Failure | Detection | Recovery |
|---------|-----------|----------|
| Validator not signing | Timeout | Other validators continue; penalize inactive |
| Relayer not delivering | Timeout | Any relayer can deliver; force_relay mechanism |
| Ethereum reorg | Checkpoint mismatch | Challenge mechanism reverts transfer |
| Soroban tx failure | Event missing | Retry with same proof |
| Deadline expired | Timestamp check | User calls cancelLock() on Ethereum |
| Pending TTL expired | Storage check | Implicit finalization (see §11.2) |

**Censorship resistance (force_relay):** If no relayer delivers a signed proof within the timeout period, **any user may act as a relayer** by submitting the full proof themselves. The user receives the standard relayer reward (25%) plus a bonus for breaking censorship. This ensures that validator/relayer collusion cannot permanently censor transfers — only delay them.

### 5.7 Source of Truth per Phase

| Phase | Source of Truth | Can Rollback? | How |
|-------|-----------------|---------------|-----|
| Lock pending | Source chain | Yes | cancelLock() after deadline |
| Lock confirmed | Source chain + validator sigs | No | - |
| Transfer pending | Dest chain (pending state) | Yes | challenge_transfer() |
| Transfer finalized | Dest chain (finalized state) | No | - |

---

## 6. Smart Contracts

### 6.1 Ethereum Bridge Contract

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/utils/SafeERC20.sol";
import "@openzeppelin/contracts/security/ReentrancyGuard.sol";
import "@openzeppelin/contracts/utils/cryptography/EIP712.sol";

contract StellarBridge is ReentrancyGuard, EIP712 {
    using SafeERC20 for IERC20;
    
    // ═══════════════════════════════════════════════════════════════
    // CONSTANTS
    // ═══════════════════════════════════════════════════════════════
    
    uint32 public constant BRIDGE_ID = 1;
    uint32 public constant CHAIN_ID = 1; // Ethereum mainnet
    uint32 public constant STELLAR_CHAIN_ID = 0x53544C52; // "STLR" - Stellar mainnet network ID
    
    bytes32 public constant TRANSFER_TYPEHASH = keccak256(
        "TransferMessage(uint32 bridgeId,uint32 sourceChainId,uint32 destChainId,uint64 nonce,bytes32 token,uint128 amount,bytes32 sender,uint8 recipientType,bytes32 recipient,uint64 deadline,uint128 feeRequired,uint128 tip,bytes32 sourceTxHash,bytes32 sourceBlockRoot)"
    );
    
    // ═══════════════════════════════════════════════════════════════
    // STRUCTS
    // ═══════════════════════════════════════════════════════════════
    
    /// @notice Full transfer message (what validators sign)
    struct TransferMessage {
        uint32 bridgeId;
        uint32 sourceChainId;
        uint32 destChainId;
        uint64 nonce;
        bytes32 token;          // Canonical token ID
        uint128 amount;
        bytes32 sender;
        uint8 recipientType;    // 0=ETH, 1=Stellar Ed25519, 2=Stellar Contract
        bytes32 recipient;
        uint64 deadline;
        uint128 feeRequired;
        uint128 tip;
        bytes32 sourceTxHash;
        bytes32 sourceBlockRoot; // Beacon block root (see §4.8 for linking to execution)
    }
    
    // ═══════════════════════════════════════════════════════════════
    // STATE
    // ═══════════════════════════════════════════════════════════════
    
    /// @notice Sequential nonce for outgoing transfers
    uint64 public nextNonce;
    
    /// @notice Processed incoming transfers (transfer_id => processed)
    mapping(bytes32 => bool) public processedTransfers;
    
    /// @notice Active validators (eth_address => active)
    mapping(address => bool) public validators;
    
    /// @notice Number of active validators
    uint256 public validatorCount;
    
    /// @notice Required signatures for transfer
    uint256 public threshold;
    
    /// @notice Canonical token ID => Ethereum token address
    mapping(bytes32 => address) public tokenFromCanonicalId;
    
    /// @notice Supported tokens with decimals (v1: Ethereum ERC-20 stablecoins only)
    struct TokenConfig {
        bool enabled;
        uint8 decimals;
    }
    mapping(address => TokenConfig) public supportedTokens;
    
    /// @notice Lock info for cancellation
    struct LockInfo {
        address sender;
        address token;
        uint256 amount;
        uint256 deadline;
        bool cancelled;
    }
    mapping(uint64 => LockInfo) public locks;
    mapping(uint64 => bool) public processedNonces;
    
    /// @notice Fee configuration
    uint256 public minFee;
    uint256 public feeBps;
    
    /// @notice Daily volume tracking
    uint256 public dailyVolumeMicroUSD;
    uint256 public dailyVolumeDate;
    uint256 public dailyVolumeCapMicroUSD;
    
    /// @notice Per-transfer limits by tier (in micro-USD, 6 decimals)
    mapping(uint8 => uint256) public tierLimitsMicroUSD;
    
    /// @notice Pause state (0 = active, 1 = soft pause, 2 = hard pause)
    uint8 public pauseLevel;
    uint256 public pausedAt;
    
    // ═══════════════════════════════════════════════════════════════
    // EVENTS
    // ═══════════════════════════════════════════════════════════════
    
    event TokensLocked(
        uint64 indexed nonce,
        address indexed token,
        address indexed sender,
        bytes32 stellarRecipient,
        uint256 amount,
        uint256 feeRequired,
        uint256 tip,
        uint256 deadline
    );
    
    event TokensReleased(
        bytes32 indexed transferId,
        address indexed token,
        address indexed recipient,
        uint256 amount
    );
    
    event LockCancelled(
        uint64 indexed nonce,
        address indexed sender,
        uint256 amount
    );
    
    event ValidatorAdded(address indexed validator);
    event ValidatorRemoved(address indexed validator);
    event ThresholdUpdated(uint256 newThreshold);
    event PauseLevelChanged(uint8 level);
    
    // ═══════════════════════════════════════════════════════════════
    // CONSTRUCTOR
    // ═══════════════════════════════════════════════════════════════
    
    constructor() EIP712("StellarEthBridge", "1") {}
    
    // ═══════════════════════════════════════════════════════════════
    // MODIFIERS
    // ═══════════════════════════════════════════════════════════════
    
    modifier whenNotSoftPaused() {
        require(pauseLevel == 0, "Bridge: soft paused");
        _;
    }
    
    modifier whenNotHardPaused() {
        require(pauseLevel < 2, "Bridge: hard paused");
        _;
    }
    
    // ═══════════════════════════════════════════════════════════════
    // EXTERNAL FUNCTIONS
    // ═══════════════════════════════════════════════════════════════
    
    /// @notice Lock tokens for transfer to Stellar
    function lockTokens(
        address token,
        uint256 amount,
        bytes32 stellarRecipient,
        uint256 deadline
    ) external payable nonReentrant whenNotSoftPaused {
        // Validate token is whitelisted ERC-20 stablecoin
        TokenConfig memory tokenConfig = supportedTokens[token];
        require(tokenConfig.enabled, "Token not supported");
        require(amount > 0, "Zero amount");
        require(deadline > block.timestamp, "Deadline passed");
        require(deadline <= block.timestamp + 24 hours, "Deadline too far");
        
        // Calculate fees
        uint256 feeRequired = calculateFee(amount);
        require(msg.value >= feeRequired, "Insufficient fee");
        uint256 tip = msg.value - feeRequired;
        
        // Normalize to micro-USD using token decimals (6 decimal precision)
        uint256 microUSD = _normalizeToMicroUSD(amount, tokenConfig.decimals);
        
        // Check tier limit (in micro-USD)
        uint8 tier = _getTierFromMicroUSD(microUSD);
        require(microUSD <= tierLimitsMicroUSD[tier], "Exceeds tier limit");
        
        // Check daily volume (in micro-USD)
        // NOTE: v1 caps are DIRECTIONAL - enforced on ETH→Stellar only
        // Stellar→ETH has no volume cap in v1 (symmetric caps planned for v2)
        _updateDailyVolume();
        require(dailyVolumeMicroUSD + microUSD <= dailyVolumeCapMicroUSD, "Daily cap exceeded");
        dailyVolumeMicroUSD += microUSD;
        
        // Transfer tokens
        IERC20(token).safeTransferFrom(msg.sender, address(this), amount);
        
        // Assign nonce
        uint64 nonce = nextNonce++;
        
        // Store lock info
        locks[nonce] = LockInfo({
            sender: msg.sender,
            token: token,
            amount: amount,
            deadline: deadline,
            cancelled: false
        });
        
        emit TokensLocked(
            nonce,
            token,
            msg.sender,
            stellarRecipient,
            amount,
            feeRequired,
            tip,
            deadline
        );
    }
    
    /// @notice Cancel lock after deadline (refund path)
    function cancelLock(uint64 nonce) external nonReentrant {
        LockInfo storage lock = locks[nonce];
        require(lock.sender == msg.sender, "Not sender");
        require(!lock.cancelled, "Already cancelled");
        require(block.timestamp > lock.deadline, "Deadline not passed");
        require(!processedNonces[nonce], "Already processed");
        
        lock.cancelled = true;
        
        IERC20(lock.token).safeTransfer(msg.sender, lock.amount);
        
        emit LockCancelled(nonce, msg.sender, lock.amount);
    }
    
    /// @notice Release tokens from Stellar transfer (EIP-712 verification)
    /// @dev Accepts full TransferMessage to recompute and verify transfer_id = EIP-712 digest
    function releaseTokens(
        TransferMessage calldata message,
        bytes[] calldata signatures
    ) external nonReentrant whenNotHardPaused {
        // ═══════════════════════════════════════════════════════════════
        // SANITY CHECKS (prevent stale/invalid/cross-domain messages)
        // ═══════════════════════════════════════════════════════════════
        
        // Check bridge ID matches this bridge
        require(message.bridgeId == BRIDGE_ID, "Wrong bridge ID");
        
        // Check source chain is Stellar (prevents cross-domain replay)
        require(message.sourceChainId == STELLAR_CHAIN_ID, "Wrong source chain");
        
        // Check destination chain is this Ethereum chain
        require(message.destChainId == CHAIN_ID, "Wrong destination chain");
        
        // Check deadline hasn't passed (prevents reanimating old messages)
        require(block.timestamp <= message.deadline, "Transfer expired");
        
        // Check recipient type is valid for Ethereum (0 = ETH address)
        require(message.recipientType == 0, "Invalid recipient type for ETH");
        
        // Check amount is positive
        require(message.amount > 0, "Zero amount");
        
        // ═══════════════════════════════════════════════════════════════
        // REPLAY PROTECTION
        // ═══════════════════════════════════════════════════════════════
        
        // Recompute transfer_id as EIP-712 digest of TransferMessage
        bytes32 transferId = _computeTransferHash(message);
        
        require(!processedTransfers[transferId], "Already processed");
        require(signatures.length >= threshold, "Insufficient signatures");
        
        // ═══════════════════════════════════════════════════════════════
        // TOKEN RESOLUTION
        // ═══════════════════════════════════════════════════════════════
        
        // Extract recipient from bytes32 (left-padded with zeros)
        address recipient = address(uint160(uint256(message.recipient)));
        require(recipient != address(0), "Invalid recipient");
        
        // Resolve token from canonical token ID
        address token = tokenFromCanonicalId[message.token];
        require(token != address(0), "Unknown token");
        
        // Verify token is still enabled
        require(supportedTokens[token].enabled, "Token disabled");
        
        // ═══════════════════════════════════════════════════════════════
        // SIGNATURE VERIFICATION
        // ═══════════════════════════════════════════════════════════════
        
        // Verify EIP-712 signatures against transferId (= transfer_hash)
        _verifyEIP712Signatures(transferId, signatures);
        
        // ═══════════════════════════════════════════════════════════════
        // EXECUTION
        // ═══════════════════════════════════════════════════════════════
        
        // Mark as processed (BOTH transfer_id AND nonce for cross-reference)
        // INVARIANT: processedNonces[nonce] MUST be set when transferId derived
        // from that nonce is processed (prevents cancelLock after release)
        processedTransfers[transferId] = true;
        processedNonces[message.nonce] = true;
        
        // Release tokens (amount from message, not separate param)
        IERC20(token).safeTransfer(recipient, message.amount);
        
        emit TokensReleased(transferId, token, recipient, message.amount);
    }
    
    // ═══════════════════════════════════════════════════════════════
    // INTERNAL FUNCTIONS
    // ═══════════════════════════════════════════════════════════════
    
    /// @notice Compute EIP-712 digest of TransferMessage (= transfer_id)
    function _computeTransferHash(TransferMessage calldata message) internal view returns (bytes32) {
        bytes32 structHash = keccak256(abi.encode(
            TRANSFER_TYPEHASH,
            message.bridgeId,
            message.sourceChainId,
            message.destChainId,
            message.nonce,
            message.token,
            message.amount,
            message.sender,
            message.recipientType,
            message.recipient,
            message.deadline,
            message.feeRequired,
            message.tip,
            message.sourceTxHash,
            message.sourceBlockRoot
        ));
        
        return _hashTypedDataV4(structHash);
    }
    
    /// @notice Verify threshold signatures against EIP-712 digest
    /// @dev Duplicate detection uses O(n²) linear scan over `seen` array.
    ///      This is acceptable because n ≤ threshold (7-10 in v1). A mapping-based
    ///      approach would cost more gas for such small n due to SSTORE overhead.
    function _verifyEIP712Signatures(
        bytes32 digest,
        bytes[] calldata signatures
    ) internal view {
        address[] memory seen = new address[](signatures.length);
        uint256 validCount = 0;
        
        for (uint256 i = 0; i < signatures.length; i++) {
            address signer = _recoverEIP712Signer(digest, signatures[i]);
            
            if (!validators[signer]) continue;
            
            // Check for duplicates
            bool isDuplicate = false;
            for (uint256 j = 0; j < validCount; j++) {
                if (seen[j] == signer) {
                    isDuplicate = true;
                    break;
                }
            }
            if (isDuplicate) continue;
            
            seen[validCount] = signer;
            validCount++;
        }
        
        require(validCount >= threshold, "Not enough valid signatures");
    }
    
    /// @notice Recover signer from EIP-712 signature with malleability protection
    /// @dev Enforces low-s constraint (EIP-2) to prevent signature malleability
    function _recoverEIP712Signer(
        bytes32 digest,
        bytes calldata signature
    ) internal pure returns (address) {
        require(signature.length == 65, "Invalid signature length");
        
        bytes32 r;
        bytes32 s;
        uint8 v;
        
        assembly {
            r := calldataload(signature.offset)
            s := calldataload(add(signature.offset, 32))
            v := byte(0, calldataload(add(signature.offset, 64)))
        }
        
        if (v < 27) v += 27;
        require(v == 27 || v == 28, "Invalid v value");
        
        // ═══════════════════════════════════════════════════════════════
        // SIGNATURE MALLEABILITY PROTECTION (EIP-2 / low-s rule)
        // ═══════════════════════════════════════════════════════════════
        // 
        // Without this check, for any valid signature (r, s, v) there exists
        // another valid signature (r, n-s, flipped_v) for the same message.
        // This could allow replay or double-counting in some scenarios.
        //
        // secp256k1n = 0xFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFFEBAAEDCE6AF48A03BBFD25E8CD0364141
        // secp256k1n/2 = 0x7FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF5D576E7357A4501DDFE92F46681B20A0
        
        require(
            uint256(s) <= 0x7FFFFFFFFFFFFFFFFFFFFFFFFFFFFFFF5D576E7357A4501DDFE92F46681B20A0,
            "Invalid signature: s must be in lower half order"
        );
        
        // Direct ecrecover on EIP-712 digest (no additional prefix!)
        address signer = ecrecover(digest, v, r, s);
        require(signer != address(0), "Invalid signature: ecrecover failed");
        
        return signer;
    }
    
    /**
     * @notice Alternative: Use OpenZeppelin ECDSA for production
     * @dev OpenZeppelin's ECDSA.recover() automatically enforces low-s.
     * 
     * import "@openzeppelin/contracts/utils/cryptography/ECDSA.sol";
     * 
     * function _recoverEIP712SignerOZ(
     *     bytes32 digest,
     *     bytes calldata signature
     * ) internal pure returns (address) {
     *     return ECDSA.recover(digest, signature);
     * }
     */
    
    function _updateDailyVolume() internal {
        uint256 today = block.timestamp / 1 days;
        if (today != dailyVolumeDate) {
            dailyVolumeDate = today;
            dailyVolumeMicroUSD = 0;
        }
    }
    
    function calculateFee(uint256 amount) public view returns (uint256) {
        uint256 proportional = (amount * feeBps) / 10000;
        return proportional > minFee ? proportional : minFee;
    }
    
    /// @notice Normalize token amount to micro-USD (6 decimals for precision)
    /// @dev Uses 6 decimal precision to avoid edge case rounding issues
    /// @param amount Token amount in native decimals
    /// @param decimals Token decimals (6 for USDC/USDT, 18 for DAI)
    /// @return microUSD Amount in micro-USD (1 USD = 1_000_000 microUSD)
    function _normalizeToMicroUSD(uint256 amount, uint8 decimals) internal pure returns (uint256) {
        // For ERC-20 stablecoins: 1 token = $1
        // Convert to 6 decimal precision (micro-USD)
        if (decimals >= 6) {
            return amount / (10 ** (decimals - 6));
        } else {
            return amount * (10 ** (6 - decimals));
        }
    }
    
    /// Normalization examples (for QA/audit reference):
    ///
    /// USDC (6 decimals): 1000.999999 USDC = 1000999999 raw
    ///   → 1000999999 / 10^(6-6) = 1000999999 microUSD = $1000.999999 → Tier 1
    ///
    /// USDC (6 decimals): 1001.000000 USDC = 1001000000 raw
    ///   → 1001000000 microUSD = $1001.000000 → Tier 2
    ///
    /// DAI (18 decimals): 1000.99 DAI = 1000990000000000000000 raw
    ///   → 1000990000000000000000 / 10^(18-6) = 1000990000 microUSD = $1000.99 → Tier 1
    ///
    /// DAI (18 decimals): 1001.00 DAI = 1001000000000000000000 raw
    ///   → 1001000000000000000000 / 10^12 = 1001000000 microUSD = $1001.00 → Tier 2
    ///
    /// IMPORTANT: For DAI, integer division truncates sub-microUSD amounts.
    /// 999.9999999999999 DAI (18 9s) = 999999999999999999999 raw
    ///   → 999999999999999999999 / 10^12 = 999999999 microUSD = $999.999999 → Tier 1
    /// This is floor-based normalization as documented in §3.2.
    
    /// @notice Get tier from micro-USD amount
    /// @param microUSD Amount in micro-USD (1 USD = 1_000_000)
    function _getTierFromMicroUSD(uint256 microUSD) internal pure returns (uint8) {
        // Note: tierLimitsMicroUSD stores limits in micro-USD
        // $1K = 1_000_000_000 microUSD
        if (microUSD <= 1_000 * 1e6) return 1;       // Tier 1: <= $1K
        if (microUSD <= 50_000 * 1e6) return 2;      // Tier 2: <= $50K
        if (microUSD <= 500_000 * 1e6) return 3;     // Tier 3: <= $500K
        return 4;                                     // Tier 4: > $500K
    }
}
```

### 6.2 Soroban Bridge Contract

```rust
#![no_std]
use soroban_sdk::{
    contract, contractimpl, contracttype, symbol_short,
    Address, BytesN, Env, Map, Symbol, Vec,
};

// ═══════════════════════════════════════════════════════════════════
// TYPES
// ═══════════════════════════════════════════════════════════════════

#[contracttype]
pub struct BridgeConfig {
    pub bridge_id: u32,
    pub threshold: u32,
    pub min_fee: u128,
    pub fee_bps: u32,
    pub challenge_window_ledgers: u32,
    pub grace_period_ledgers: u32,
    pub daily_volume_cap: u128,
}

/// Validator identity storage
/// 
/// IMPORTANT: Validator identities are stored as Ethereum-style 20-byte addresses
/// derived from recovered secp256k1 public keys:
///   addr20 = keccak256(uncompressed_pubkey)[12..32]
/// 
/// Comparisons MUST be performed on this 20-byte form.
/// When stored with other data, addresses are left-padded to 32 bytes.
#[contracttype]
pub struct ValidatorInfo {
    /// Ethereum-style address (20 bytes, derived from keccak256(pubkey)[12..32])
    /// This is the AUTHORITATIVE validator identity for signature verification
    pub eth_address: BytesN<20>,
    /// Compressed secp256k1 public key (for reference/key rotation)
    pub public_key: BytesN<33>,
    pub stake: i128,
    pub active: bool,
}

#[contracttype]
#[derive(Clone, PartialEq)]
pub enum TransferStatus {
    Pending,
    Reverted,   // Terminal: challenge succeeded (atomic from Pending)
    Finalized,  // Terminal: challenge window passed
}

#[contracttype]
pub struct PendingTransfer {
    pub message: TransferMessage,
    pub status: TransferStatus,
    pub minted_at: u32,
    pub challenge_deadline: u32,
    pub recipient: Address,
    pub amount: i128,
}

#[contracttype]
#[derive(Clone)]
pub struct TransferMessage {
    pub bridge_id: u32,
    pub source_chain_id: u32,
    pub dest_chain_id: u32,
    pub nonce: u64,
    pub token: BytesN<32>,
    pub amount: u128,  // Always u128 in message
    pub sender: BytesN<32>,
    pub recipient_type: u8,
    pub recipient: BytesN<32>,
    pub deadline: u64,
    pub fee_required: u128,
    pub tip: u128,
    pub source_tx_hash: BytesN<32>,
    pub source_block_root: BytesN<32>,
}

#[contracttype]
pub struct TransferProof {
    pub message: TransferMessage,
    pub signatures: Vec<BytesN<65>>,
}

/// Fraud proof types (only implementable ones)
#[contracttype]
pub enum FraudProof {
    /// Block is not in canonical finalized chain
    BlockOrphaned {
        message: TransferMessage,
        signatures: Vec<BytesN<65>>,
        finalized_checkpoint: Checkpoint,
        /// Proof that source_block_root is not canonical
        /// (signed attestation from 2/3+ validators that they checked Beacon API)
        non_canonical_attestations: Vec<BytesN<65>>,
    },
    
    /// Receipt exists but data doesn't match signed message
    ReceiptMismatch {
        message: TransferMessage,
        signatures: Vec<BytesN<65>>,
        /// Execution block hash (keccak256 of RLP-encoded header)
        execution_block_hash: BytesN<32>,
        /// RLP-encoded execution block header
        execution_block_header: Bytes,
        /// Proof that beacon_block_root is finalized
        finalized_checkpoint: Checkpoint,
        /// 2/3+ validator attestations linking beacon_block_root → execution_block_hash
        block_link_attestations: Vec<SignedBlockLink>,
        /// ═══════════════════════════════════════════════════════════════
        /// NORMATIVE: Ethereum MPT Receipt Proof (see Appendix B)
        /// ═══════════════════════════════════════════════════════════════
        /// RLP-encoded trie nodes along the proof path
        mpt_nodes: Vec<Bytes>,
        /// Trie key path (RLP-encoded transaction index as nibbles)
        mpt_path: Bytes,
        /// RLP-encoded receipt value (verified against proof)
        receipt_rlp: Bytes,
    },
}

/// Signed attestation linking beacon block root to execution block hash
/// Validators sign this when observing events to enable receipt fraud proofs
#[contracttype]
#[derive(Clone)]
pub struct SignedBlockLink {
    /// Beacon block root (= message.source_block_root)
    pub beacon_block_root: BytesN<32>,
    /// Execution block hash from beacon block's execution_payload
    pub execution_block_hash: BytesN<32>,
    /// Beacon slot number
    pub slot: u64,
    /// Validator's ETH address (INFORMATIONAL ONLY - see note below)
    pub validator_eth_address: BytesN<20>,
    /// EIP-712 signature over (beacon_block_root, execution_block_hash, slot)
    pub signature: BytesN<65>,
}

/// IMPORTANT: Signer determination rule
/// 
/// The `validator_eth_address` field is INFORMATIONAL ONLY (for indexing/debugging).
/// The canonical signer identity MUST be derived from signature recovery:
///   signer = keccak256(secp256k1_recover(link_hash, signature))[12..32]
/// 
/// Any mismatch between recovered address and validator_eth_address field
/// MUST be treated as invalid proof (attestation rejected).

/// CLARIFICATION: SignedBlockLink Usage Scope
///
/// Validator-signed SignedBlockLink is NOT used for:
/// - Determining Ethereum finality (that comes from beacon checkpoints)
/// - Authorizing token release (that requires TransferMessage signatures)
/// - Replacing light client verification
///
/// SignedBlockLink is ONLY used for:
/// - Linking beacon_block_root → execution_block_hash in fraud proofs
/// - Enabling ReceiptMismatch verification (proving receipt data mismatch)
///
/// This is a narrowly-scoped attestation for fraud detection, not a security primitive.

/// Type hash for block link attestation
pub const BLOCK_LINK_TYPEHASH: BytesN<32> = keccak256(
    "BlockLink(bytes32 beaconBlockRoot,bytes32 executionBlockHash,uint64 slot)"
);

#[contracttype]
#[derive(Clone)]
pub struct Checkpoint {
    pub epoch: u64,
    pub block_root: BytesN<32>,
}

#[contracttype]
#[derive(Clone, Hash, PartialEq, Eq)]
pub struct TransferDomain {
    pub source_chain: u32,
    pub dest_chain: u32,
    pub token: BytesN<32>,
}

#[contracttype]
pub struct ReplayProtection {
    pub window_base: u64,
    pub bitmap: BytesN<256>,
    pub last_nonce: u64,  // Monotonic: max nonce ever seen (never decreases)
}

// ═══════════════════════════════════════════════════════════════════
// STORAGE KEYS
// ═══════════════════════════════════════════════════════════════════

const CONFIG: Symbol = symbol_short!("config");
const VALIDATORS: Symbol = symbol_short!("vals");
const PENDING: Symbol = symbol_short!("pending");
const REPLAY: Symbol = symbol_short!("replay");
const NONCE: Symbol = symbol_short!("nonce");
const PAUSE_LEVEL: Symbol = symbol_short!("pause");
const CHECKPOINTS: Symbol = symbol_short!("ckpt");

// ═══════════════════════════════════════════════════════════════════
// NETWORK ID CONSTANTS (u32 enum, NOT passphrase hashes)
// ═══════════════════════════════════════════════════════════════════

/// Ethereum Mainnet network ID
const ETH_MAINNET_ID: u32 = 1;
/// Stellar Mainnet network ID ("STLR" as u32)
const STELLAR_NETWORK_ID: u32 = 0x53544C52;

// ═══════════════════════════════════════════════════════════════════
// CONTRACT
// ═══════════════════════════════════════════════════════════════════

#[contract]
pub struct EthBridge;

#[contractimpl]
impl EthBridge {
    /// Initialize bridge with validator set
    pub fn initialize(
        env: Env,
        admin: Address,
        validators: Vec<ValidatorInfo>,
        config: BridgeConfig,
    ) -> Result<(), Error> {
        if env.storage().instance().has(&CONFIG) {
            return Err(Error::AlreadyInitialized);
        }
        
        if config.threshold as usize > validators.len() {
            return Err(Error::InvalidThreshold);
        }
        
        // Store config
        env.storage().instance().set(&CONFIG, &config);
        
        // Store validators (keyed by eth_address for signature verification)
        for v in validators.iter() {
            env.storage().persistent().set(
                &(VALIDATORS, v.eth_address.clone()),
                &v
            );
        }
        
        // Initialize pause level
        env.storage().instance().set(&PAUSE_LEVEL, &0u8);
        
        Ok(())
    }
    
    /// Receive transfer from Ethereum (optimistic)
    pub fn receive_from_eth(
        env: Env,
        proof: TransferProof,
    ) -> Result<(), Error> {
        // Check pause
        let pause_level: u8 = env.storage().instance().get(&PAUSE_LEVEL).unwrap_or(0);
        if pause_level > 0 {
            return Err(Error::BridgePaused);
        }
        
        let config: BridgeConfig = env.storage().instance().get(&CONFIG)
            .ok_or(Error::NotInitialized)?;
        
        // ═══════════════════════════════════════════════════════════════
        // CHAIN ID INVARIANTS (prevent cross-domain replay)
        // ═══════════════════════════════════════════════════════════════
        
        // For ETH→Stellar: source MUST be Ethereum, dest MUST be this Stellar network
        if proof.message.source_chain_id != ETH_MAINNET_ID {
            return Err(Error::WrongSourceChain);
        }
        if proof.message.dest_chain_id != STELLAR_NETWORK_ID {
            return Err(Error::WrongDestChain);
        }
        
        // Compute EIP-712 digest
        let transfer_hash = Self::compute_transfer_hash(&env, &proof.message);
        
        // Verify signatures (same format as Ethereum)
        Self::verify_signatures(&env, &transfer_hash, &proof.signatures, config.threshold)?;
        
        // transfer_id = transfer_hash (SINGLE DEFINITION)
        let transfer_id = transfer_hash.clone();
        
        // Domain-specific replay protection
        let domain = Self::compute_domain(&proof.message);
        Self::check_and_mark_nonce(&env, &domain, proof.message.nonce)?;
        
        // Check deadline
        if env.ledger().timestamp() > proof.message.deadline {
            return Err(Error::TransferExpired);
        }
        
        // Parse recipient (CORRECT by type)
        let recipient = Self::parse_recipient(&env, &proof.message)?;
        
        // Convert amount
        let amount_i128 = Self::safe_u128_to_i128(proof.message.amount)?;
        
        // Mint tokens
        Self::mint_wrapped_tokens(&env, &recipient, amount_i128)?;
        
        // Store pending with proper TTL
        let pending = PendingTransfer {
            message: proof.message.clone(),
            status: TransferStatus::Pending,
            minted_at: env.ledger().sequence(),
            challenge_deadline: env.ledger().sequence() + config.challenge_window_ledgers,
            recipient: recipient.clone(),
            amount: amount_i128,
        };
        
        // TTL MUST be >= challenge_window + grace
        let ttl = config.challenge_window_ledgers + config.grace_period_ledgers;
        env.storage().temporary().set(&(PENDING, transfer_id.clone()), &pending);
        env.storage().temporary().extend_ttl(&(PENDING, transfer_id.clone()), ttl, ttl);
        
        // Distribute upfront fees (65%: 30% validators + 25% relayer + 10% storage)
        Self::distribute_fees_upfront(&env, &proof, &config)?;
        
        env.events().publish(
            (symbol_short!("transfer"), symbol_short!("received")),
            (transfer_id, proof.message.amount),
        );
        
        Ok(())
    }
    
    /// Challenge with fraud proof
    pub fn challenge_transfer(
        env: Env,
        challenger: Address,
        transfer_id: BytesN<32>,
        fraud_proof: FraudProof,
    ) -> Result<(), Error> {
        challenger.require_auth();
        
        let mut pending: PendingTransfer = env.storage().temporary()
            .get(&(PENDING, transfer_id.clone()))
            .ok_or(Error::TransferNotFound)?;
        
        if pending.status != TransferStatus::Pending {
            return Err(Error::InvalidStatus);
        }
        
        if env.ledger().sequence() >= pending.challenge_deadline {
            return Err(Error::ChallengeWindowExpired);
        }
        
        // Verify fraud proof (only valid types)
        match &fraud_proof {
            FraudProof::BlockOrphaned { non_canonical_attestations, finalized_checkpoint, .. } => {
                // Verify 2/3+ validators attested that block is not canonical
                Self::verify_non_canonical_attestations(
                    &env,
                    &pending.message.source_block_root,
                    finalized_checkpoint,
                    non_canonical_attestations,
                )?;
            },
            FraudProof::ReceiptMismatch { 
                execution_block_hash,
                execution_block_header,
                finalized_checkpoint,
                block_link_attestations,
                mpt_nodes,
                mpt_path,
                receipt_rlp,
                .. 
            } => {
                // Step 1: Verify beacon block root is finalized
                Self::verify_checkpoint(&env, finalized_checkpoint)?;
                
                // Step 2: Verify beacon → execution linking (2/3+ attestations)
                Self::verify_block_link_attestations(
                    &env,
                    &pending.message.source_block_root,  // beacon root from message
                    execution_block_hash,
                    block_link_attestations,
                )?;
                
                // Step 3: Verify execution block header hash matches
                let computed_hash = env.crypto().keccak256(execution_block_header);
                if computed_hash != *execution_block_hash {
                    return Err(Error::ExecutionBlockMismatch);
                }
                
                // Step 4: Parse execution header, extract receipts_root
                let receipts_root = Self::parse_receipts_root_from_header(execution_block_header)?;
                
                // Step 5: Verify receipt Merkle Patricia Trie inclusion (NORMATIVE MPT format)
                Self::verify_receipt_mpt_proof(
                    &env,
                    mpt_nodes,
                    mpt_path,
                    receipt_rlp,
                    &receipts_root,
                )?;
                
                // Step 6: Verify that receipt data doesn't match signed message
                Self::verify_receipt_mismatch(&env, &pending.message, receipt_rlp)?;
            },
        }
        
        // Burn minted tokens
        Self::burn_wrapped_tokens(&env, &pending.recipient, &pending.message.token.into(), pending.amount)?;
        
        pending.status = TransferStatus::Reverted;
        env.storage().temporary().set(&(PENDING, transfer_id.clone()), &pending);
        
        // Slash validators
        Self::slash_validators(&env, &fraud_proof)?;
        
        // Reward challenger
        Self::reward_challenger(&env, &challenger)?;
        
        env.events().publish(
            (symbol_short!("transfer"), symbol_short!("reverted")),
            (transfer_id, challenger),
        );
        
        Ok(())
    }
    
    /// Finalize after challenge window
    pub fn finalize_pending(
        env: Env,
        transfer_id: BytesN<32>,
    ) -> Result<(), Error> {
        let mut pending: PendingTransfer = env.storage().temporary()
            .get(&(PENDING, transfer_id.clone()))
            .ok_or(Error::TransferNotFound)?;
        
        if pending.status != TransferStatus::Pending {
            return Err(Error::InvalidStatus);
        }
        
        if env.ledger().sequence() < pending.challenge_deadline {
            return Err(Error::ChallengeWindowActive);
        }
        
        pending.status = TransferStatus::Finalized;
        
        // Distribute tail fees (remaining 35%: 30% validators + 5% challenger reserve)
        Self::distribute_fees_tail(&env, &pending)?;
        
        // Archive
        Self::archive_finalized(&env, &transfer_id, &pending)?;
        env.storage().temporary().remove(&(PENDING, transfer_id.clone()));
        
        env.events().publish(
            (symbol_short!("transfer"), symbol_short!("finalized")),
            transfer_id,
        );
        
        Ok(())
    }
    
    // ═══════════════════════════════════════════════════════════════
    // INTERNAL FUNCTIONS
    // ═══════════════════════════════════════════════════════════════
    
    fn compute_transfer_hash(env: &Env, message: &TransferMessage) -> BytesN<32> {
        // EIP-712 structured hashing
        let domain_separator = Self::get_domain_separator(env);
        let struct_hash = Self::hash_transfer_struct(env, message);
        
        // keccak256(0x1901 || domainSeparator || structHash)
        let mut data = [0u8; 66];
        data[0] = 0x19;
        data[1] = 0x01;
        data[2..34].copy_from_slice(&domain_separator.to_array());
        data[34..66].copy_from_slice(&struct_hash.to_array());
        
        env.crypto().keccak256(&data.into()).into()
    }
    
    fn verify_signatures(
        env: &Env,
        message_hash: &BytesN<32>,
        signatures: &Vec<BytesN<65>>,
        threshold: u32,
    ) -> Result<(), Error> {
        let mut valid_count = 0u32;
        let mut seen: Map<BytesN<20>, bool> = Map::new(env);
        
        for sig in signatures.iter() {
            // Recover public key from EIP-712 digest
            // Wire format: r[0..32] || s[32..64] || v[64] where v = 27 or 28
            let v = sig.to_array()[64];
            let recovery_id = if v >= 27 { v - 27 } else { v };
            let sig_bytes: [u8; 64] = sig.to_array()[..64].try_into().unwrap();
            
            let pubkey = env.crypto().secp256k1_recover(
                message_hash,
                &BytesN::from_array(env, &sig_bytes),
                recovery_id as u32,
            );
            
            // Derive Ethereum address: keccak256(pubkey)[12..32]
            let pubkey_hash = env.crypto().keccak256(&pubkey.to_array().into());
            let eth_addr_bytes: [u8; 20] = pubkey_hash.to_array()[12..32].try_into().unwrap();
            let eth_addr = BytesN::from_array(env, &eth_addr_bytes);
            
            // Check is validator
            if !env.storage().persistent().has(&(VALIDATORS, eth_addr.clone())) {
                continue;
            }
            
            // Check duplicate
            if seen.contains_key(eth_addr.clone()) {
                continue;
            }
            
            seen.set(eth_addr, true);
            valid_count += 1;
        }
        
        if valid_count < threshold {
            return Err(Error::InsufficientSignatures);
        }
        
        Ok(())
    }
    
    fn compute_domain(message: &TransferMessage) -> TransferDomain {
        TransferDomain {
            source_chain: message.source_chain_id,
            dest_chain: message.dest_chain_id,
            token: message.token.clone(),
        }
    }
    
    fn check_and_mark_nonce(
        env: &Env,
        domain: &TransferDomain,
        nonce: u64,
    ) -> Result<(), Error> {
        let key = (REPLAY, domain.clone());
        let mut replay: ReplayProtection = env.storage().persistent()
            .get(&key)
            .unwrap_or(ReplayProtection {
                window_base: 0,
                bitmap: BytesN::from_array(env, &[0u8; 256]),
                last_nonce: 0,
            });
        
        // Gap protection
        const MAX_GAP: u64 = 8192;
        if nonce > replay.last_nonce && nonce - replay.last_nonce > MAX_GAP {
            return Err(Error::NonceGapTooLarge);
        }
        
        // Window check
        if nonce >= replay.window_base && nonce < replay.window_base + 2048 {
            let bit_index = (nonce - replay.window_base) as usize;
            let byte_index = bit_index / 8;
            let bit_offset = bit_index % 8;
            
            let bitmap_arr = replay.bitmap.to_array();
            if bitmap_arr[byte_index] & (1 << bit_offset) != 0 {
                return Err(Error::NonceAlreadyUsed);
            }
            
            let mut new_bitmap = bitmap_arr;
            new_bitmap[byte_index] |= 1 << bit_offset;
            replay.bitmap = BytesN::from_array(env, &new_bitmap);
            replay.last_nonce = nonce.max(replay.last_nonce);  // Monotonic: never decrease
            
            env.storage().persistent().set(&key, &replay);
            return Ok(());
        }
        
        if nonce < replay.window_base {
            return Err(Error::NonceTooOld);
        }
        
        // Rotation needed
        let skip_windows = (nonce - replay.window_base) / 2048;
        if skip_windows > 4 {
            return Err(Error::NonceGapTooLarge);
        }
        
        let new_base = (nonce / 2048) * 2048;
        replay.window_base = new_base;
        replay.bitmap = BytesN::from_array(env, &[0u8; 256]);
        
        let bit_index = (nonce - new_base) as usize;
        let byte_index = bit_index / 8;
        let bit_offset = bit_index % 8;
        let mut bitmap_arr = [0u8; 256];
        bitmap_arr[byte_index] |= 1 << bit_offset;
        replay.bitmap = BytesN::from_array(env, &bitmap_arr);
        replay.last_nonce = nonce.max(replay.last_nonce);  // Monotonic: never decrease
        
        env.storage().persistent().set(&key, &replay);
        Ok(())
    }
    
    /// REPLAY WINDOW EVICTION POLICY
    ///
    /// Archived replay windows are implicitly evicted when window rotates.
    /// Window size = 2048 nonces, max gap = 8192 nonces (4 windows).
    ///
    /// This means: once a nonce is more than ~8192 nonces behind current,
    /// it cannot be validated (NonceTooOld). This is safe because:
    /// - Challenge window << nonce gap window
    /// - Any legitimate transfer would finalize before nonce window rotates
    /// - Very late replays are rejected at source chain deadline check anyway
    
    /// CORRECT recipient parsing by type
    /// 
    /// NOTE: This code is ILLUSTRATIVE; exact constructors may differ by Soroban SDK version.
    /// Do NOT parse StrKey (G... addresses) inside the contract - use raw 32-byte pubkeys.
    /// Implementations MUST use Soroban SDK-supported account constructors.
    fn parse_recipient(env: &Env, message: &TransferMessage) -> Result<Address, Error> {
        match message.recipient_type {
            1 => {
                // Stellar Ed25519 account
                // recipient is raw 32-byte public key (NOT StrKey)
                Address::from_account_id(env, &message.recipient)
            },
            2 => {
                // Stellar contract
                Ok(Address::from_contract_id(&message.recipient))
            },
            _ => Err(Error::InvalidRecipientType),
        }
    }
    
    fn safe_u128_to_i128(amount: u128) -> Result<i128, Error> {
        if amount > i128::MAX as u128 {
            return Err(Error::AmountOverflow);
        }
        Ok(amount as i128)
    }
    
    fn mint_wrapped_tokens(env: &Env, recipient: &Address, amount: i128) -> Result<(), Error> {
        // Call wrapped token contract
        // Bridge is the only authorized minter
        Ok(())
    }
    
    fn burn_wrapped_tokens(env: &Env, owner: &Address, token: &Address, amount: i128) -> Result<(), Error> {
        Ok(())
    }
    
    fn verify_non_canonical_attestations(
        env: &Env,
        block_root: &BytesN<32>,
        checkpoint: &Checkpoint,
        attestations: &Vec<BytesN<65>>,
    ) -> Result<(), Error> {
        // Verify 2/3+ validators attested block is not canonical
        // (Implementation: similar to verify_signatures but for non-canonical claim)
        Ok(())
    }
    
    /// Verify 2/3+ validator attestations linking beacon root to execution hash
    fn verify_block_link_attestations(
        env: &Env,
        beacon_block_root: &BytesN<32>,
        execution_block_hash: &BytesN<32>,
        attestations: &Vec<SignedBlockLink>,
    ) -> Result<(), Error> {
        let config: BridgeConfig = env.storage().instance().get(&CONFIG)?;
        let threshold = (config.threshold * 2) / 3;  // 2/3 of signing threshold
        
        let mut valid_count = 0u32;
        let mut seen: Map<BytesN<20>, bool> = Map::new(env);
        
        for attestation in attestations.iter() {
            // Verify attestation matches claimed roots
            if attestation.beacon_block_root != *beacon_block_root {
                continue;
            }
            if attestation.execution_block_hash != *execution_block_hash {
                continue;
            }
            
            // Verify signature over (beacon_block_root, execution_block_hash, slot)
            let link_hash = Self::compute_block_link_hash(env, &attestation);
            let recovered = Self::recover_eth_address(env, &link_hash, &attestation.signature)?;
            
            // Check is validator
            if !env.storage().persistent().has(&(VALIDATORS, recovered.clone())) {
                continue;
            }
            
            // Check duplicate
            if seen.contains_key(recovered.clone()) {
                continue;
            }
            
            seen.set(recovered, true);
            valid_count += 1;
        }
        
        if valid_count < threshold {
            return Err(Error::InsufficientBlockLinkAttestations);
        }
        
        Ok(())
    }
    
    /// Compute EIP-712 hash for block link attestation
    fn compute_block_link_hash(env: &Env, link: &SignedBlockLink) -> BytesN<32> {
        let domain_separator = Self::get_domain_separator(env);
        let struct_hash = env.crypto().keccak256(&[
            &BLOCK_LINK_TYPEHASH.to_array()[..],
            &link.beacon_block_root.to_array()[..],
            &link.execution_block_hash.to_array()[..],
            &link.slot.to_be_bytes()[..],
        ].concat().into());
        
        let mut data = [0u8; 66];
        data[0] = 0x19;
        data[1] = 0x01;
        data[2..34].copy_from_slice(&domain_separator.to_array());
        data[34..66].copy_from_slice(&struct_hash.to_array());
        
        env.crypto().keccak256(&data.into()).into()
    }
    
    /// Recover Ethereum address from signature
    /// 
    /// IMPORTANT: Validator identity = last 20 bytes of keccak256(uncompressed_secp256k1_pubkey).
    /// The stored validator set MUST use this 20-byte address (or its bytes32-padded form).
    /// Any "validator_eth_address" field in proofs is informational; recovered signer is authoritative.
    fn recover_eth_address(
        env: &Env,
        message_hash: &BytesN<32>,
        signature: &BytesN<65>,
    ) -> Result<BytesN<20>, Error> {
        // Wire format: v = 27 or 28; Soroban expects recovery_id = 0 or 1
        let v = signature.to_array()[64];
        let recovery_id = if v >= 27 { v - 27 } else { v };
        let sig_bytes: [u8; 64] = signature.to_array()[..64].try_into().unwrap();
        
        let pubkey = env.crypto().secp256k1_recover(
            message_hash,
            &BytesN::from_array(env, &sig_bytes),
            recovery_id as u32,
        );
        
        // Validator identity = keccak256(pubkey)[12..32]
        let pubkey_hash = env.crypto().keccak256(&pubkey.to_array().into());
        let eth_addr_bytes: [u8; 20] = pubkey_hash.to_array()[12..32].try_into().unwrap();
        
        Ok(BytesN::from_array(env, &eth_addr_bytes))
    }
    
    /// Parse receipts_root from RLP-encoded execution block header
    /// 
    /// ⚠️ MUST IMPLEMENT BEFORE PRODUCTION — current placeholder panics (fail-closed).
    /// This is intentional: returning a dummy root (e.g., zeros) would make fraud proofs trivially pass/fail.
    fn parse_receipts_root_from_header(header_rlp: &Vec<u8>) -> Result<BytesN<32>, Error> {
        // Execution block header structure (post-London):
        // [parentHash, uncleHash, coinbase, stateRoot, txRoot, receiptsRoot, ...]
        // receiptsRoot is at index 5
        // 
        // Production: use proper RLP library to decode list and extract field[5]
        
        panic!("parse_receipts_root_from_header: NOT IMPLEMENTED — security-critical")
    }
    
    /// Verify receipt inclusion using Merkle Patricia Trie proof
    /// 
    /// NORMATIVE: Uses proper MPT format (Vec<Bytes> nodes, not Vec<BytesN<32>>)
    /// 
    /// ⚠️ MUST IMPLEMENT BEFORE PRODUCTION — current placeholder panics (fail-closed).
    /// Accepting all proofs would allow any challenger to revert any transfer with a fake proof.
    fn verify_receipt_mpt_proof(
        env: &Env,
        mpt_nodes: &Vec<Bytes>,     // RLP-encoded trie nodes
        mpt_path: &Bytes,           // Key path (nibbles)
        receipt_rlp: &Bytes,        // Expected receipt value
        receipts_root: &BytesN<32>, // Root to verify against
    ) -> Result<(), Error> {
        // Merkle Patricia Trie verification algorithm:
        // 1. Start from receipts_root
        // 2. For each node in mpt_nodes:
        //    - Verify keccak256(node) matches expected hash
        //    - Decode RLP node (branch/extension/leaf)
        //    - Follow path nibbles to next node
        // 3. Final leaf value must equal receipt_rlp
        //
        // Implementation: use an MPT library (e.g., eth-trie-rs)
        panic!("verify_receipt_mpt_proof: NOT IMPLEMENTED — security-critical")
    }
    
    /// ⚠️ MUST IMPLEMENT — current placeholder panics (fail-closed)
    fn verify_receipt_mismatch(
        env: &Env,
        message: &TransferMessage,
        receipt_rlp: &Bytes,
    ) -> Result<(), Error> {
        // SECURITY: This check is the *core* of ReceiptMismatch fraud proof.
        // If it is not implemented, the contract MUST NOT accept the fraud proof path.
        panic!("verify_receipt_mismatch: NOT IMPLEMENTED — security-critical")
    }
    
    fn slash_validators(env: &Env, proof: &FraudProof) -> Result<(), Error> {
        // SECURITY/ECON: Slashing is required for the incentive model to be sound.
        panic!("slash_validators: NOT IMPLEMENTED — economics/security-critical")
    }
    
    fn reward_challenger(env: &Env, challenger: &Address) -> Result<(), Error> {
        // ECON: Rewarding challengers is required to make challenges economically viable.
        panic!("reward_challenger: NOT IMPLEMENTED — economics/security-critical")
    }
    
    fn distribute_fees_upfront(env: &Env, proof: &TransferProof, config: &BridgeConfig) -> Result<(), Error> {
        // ECON: Fee distribution affects balances; placeholder MUST NOT silently succeed.
        panic!("distribute_fees_upfront: NOT IMPLEMENTED — economics/security-critical")
    }
    
    fn distribute_fees_tail(env: &Env, pending: &PendingTransfer) -> Result<(), Error> {
        // ECON: Tail payout (35%) = 30% validators + 5% challenger reserve; placeholder MUST NOT silently succeed.
        panic!("distribute_fees_tail: NOT IMPLEMENTED — economics/security-critical")
    }
    
    fn archive_finalized(env: &Env, transfer_id: &BytesN<32>, pending: &PendingTransfer) -> Result<(), Error> {
        // Add to Merkle accumulator
        Ok(())
    }
    
    /// Soroban EIP-712 Domain Separator
    /// 
    /// The domain separator is computed at deployment and stored in instance storage.
    /// It uses the same EIP-712 structure as Ethereum, with Stellar's u32 network ID
    /// (0x53544C52 = "STLR") cast to u256 for the chainId field:
    /// 
    /// ```
    /// domain_separator = keccak256(
    ///     EIP712_DOMAIN_TYPEHASH,
    ///     keccak256("StellarEthBridge"),        // name
    ///     keccak256("1"),                        // version
    ///     uint256(STELLAR_MAINNET_ID),           // chainId = 0x53544C52 as u256
    ///     bridge_contract_id                     // verifyingContract equivalent
    /// )
    /// ```
    /// 
    /// NOTE: The Stellar network passphrase is NOT used here. chainId is the u32 network
    /// enum defined in Appendix D (§19), zero-extended to u256 for EIP-712 compatibility.
    /// See §4.3 compute_domain_separator() for the canonical implementation.
    fn get_domain_separator(env: &Env) -> BytesN<32> {
        // Loaded from instance storage (set during initialize())
        // MUST fail if not set — accepting zero domain would allow cross-domain replay
        env.storage().instance()
            .get(&symbol_short!("domain"))
            .unwrap_or_else(|| panic!("domain separator not initialized"))
    }
    
    /// MUST IMPLEMENT BEFORE PRODUCTION — placeholder panics (fail-closed).
    /// Real implementation: keccak256(TRANSFER_TYPEHASH || abi_encode(message fields))
    /// See §4.3 compute_transfer_hash() for the canonical field ordering.
    fn hash_transfer_struct(env: &Env, message: &TransferMessage) -> BytesN<32> {
        panic!("hash_transfer_struct: NOT IMPLEMENTED — see §4.3")
    }
}

// ═══════════════════════════════════════════════════════════════════
// ERRORS
// ═══════════════════════════════════════════════════════════════════

#[contracttype]
pub enum Error {
    NotInitialized = 1,
    AlreadyInitialized = 2,
    InvalidThreshold = 3,
    BridgePaused = 4,
    InsufficientSignatures = 5,
    NonceAlreadyUsed = 6,
    NonceGapTooLarge = 7,
    NonceTooOld = 8,
    TransferExpired = 9,
    TransferNotFound = 10,
    InvalidStatus = 11,
    ChallengeWindowExpired = 12,
    ChallengeWindowActive = 13,
    InvalidRecipientType = 14,
    AmountTooSmall = 15,
    AmountOverflow = 16,
    TokenNotSupported = 17,
    ZeroAmount = 18,
    InsufficientBlockLinkAttestations = 19,
    ExecutionBlockMismatch = 20,
    InvalidReceiptProof = 21,
    NoMismatchFound = 22,
    Unsupported = 23,
    QueueFull = 24,
    WrongSourceChain = 25,
    WrongDestChain = 26,
}
```

### 6.3 On-chain Constraints

#### Soroban Resource Limits

| Resource | Limit | Our Usage |
|----------|-------|-----------|
| CPU instructions | 100M/tx | <1M |
| Memory | 40MB | <1MB |
| Ledger entries read | 40 | 4-6 |
| Ledger entries written | 25 | 2-3 |
| Footprint keys | 100 | <10 |
| Transaction size | 132KB | <5KB |

#### Ethereum Gas Costs

| Operation | Gas Cost |
|-----------|----------|
| lockTokens | ~150,000 |
| releaseTokens | ~200,000 |
| cancelLock | ~80,000 |
| Signature recovery | ~3,000 each |

### 6.4 Storage Layout & Optimization

```
Soroban Storage Layout:
├── Instance (persistent, auto-extend)
│   ├── config: BridgeConfig
│   ├── pause_level: u8
│   └── domain_separator: BytesN<32>
│
├── Persistent (requires TTL management)
│   ├── validators/{eth_address}: ValidatorInfo
│   ├── replay/{domain}: ReplayProtection (per-domain!)
│   ├── checkpoints/{epoch}: Checkpoint
│   └── nonce/{domain}: u64
│
└── Temporary (auto-expire)
    ├── pending/{transfer_id}: PendingTransfer
    └── claims/{transfer_id}: RelayClaim
```

---

## 7. State Machine

### 7.1 Transfer Lifecycle

```
┌──────────────┐         ┌──────────────┐         ┌──────────────┐
│    LOCKED    │────────►│   PENDING    │────────►│  FINALIZED   │
│   (source)   │         │    (dest)    │         │    (dest)    │
└──────────────┘         └──────────────┘         └──────────────┘
       │                        │
       │                        │  finalize_pending()
       │                        │  OR TTL expired
       │                        │  (implicit finalize)
       │                        │
       │                        │  challenge_transfer()
       │                        │  (atomic: verify → burn → slash → revert)
       │                        ▼
       │                 ┌──────────────┐
       │                 │   REVERTED   │
       │                 │    (dest)    │
       │                 └──────────────┘
       │
       │  cancelLock()
       │  (deadline passed, not processed)
       ▼
┌──────────────┐
│   REFUNDED   │
│   (source)   │
└──────────────┘
```

### 7.2 State Transitions

```rust
impl TransferStatus {
    /// Valid transitions (atomic challenge model — no persistent CHALLENGED state)
    pub fn can_transition_to(&self, new_status: &TransferStatus) -> bool {
        match (self, new_status) {
            // Pending can go to Reverted (atomic challenge) or Finalized
            (TransferStatus::Pending, TransferStatus::Reverted) => true,
            (TransferStatus::Pending, TransferStatus::Finalized) => true,
            
            // Terminal states
            (TransferStatus::Finalized, _) => false,
            (TransferStatus::Reverted, _) => false,
            
            _ => false,
        }
    }
}
```

### 7.3 Invariants

```rust
/// Global invariants that must always hold
pub struct BridgeInvariants;

impl BridgeInvariants {
    /// INV-1: Tokens are conserved
    /// locked_on_source == minted_on_dest - reverted_on_dest
    pub fn check_token_conservation(&self) -> bool;
    
    /// INV-2: Nonces are unique per domain
    /// ∀(domain, nonce): at most one transfer
    pub fn check_nonce_uniqueness(&self) -> bool;
    
    /// INV-3: Finalized transfers cannot be challenged
    pub fn check_finality_permanence(&self) -> bool;
    
    /// INV-4: Validator set integrity
    /// threshold <= active_validators.len()
    pub fn check_validator_set(&self) -> bool;
    
    /// INV-5: Challenge window consistency
    /// status == Pending → current_ledger < challenge_deadline
    pub fn check_challenge_window(&self) -> bool;
    
    /// INV-6: Pending TTL consistency
    /// TTL(pending) >= challenge_window + grace_period
    pub fn check_pending_ttl(&self) -> bool;
    
    /// INV-7: Signature format consistency
    /// All signatures are EIP-712 digests (no personal_sign)
    pub fn check_signature_format(&self) -> bool;
    
    /// INV-8: Transfer ID uniqueness
    /// transfer_id = transfer_hash (single definition)
    pub fn check_transfer_id(&self) -> bool;
    
    /// INV-9: Nonce ↔ TransferID correspondence
    /// For any TransferMessage M, exactly one transfer_id = EIP712_hash(M) exists.
    /// Once transfer_id is processed on destination chain:
    /// - The corresponding source-chain nonce MUST be marked as processed
    /// - cancelLock(nonce) MUST fail
    /// - replay of the same message MUST fail on all chains
    pub fn check_nonce_transfer_id_correspondence(&self) -> bool;
}
```

**INV-9 Formal Statement (Nonce ↔ TransferID):**

```
∀ TransferMessage M:
  let tid = EIP712_hash(DOMAIN, M)
  
  IF processedTransfers[tid] == true on destination chain:
    THEN processedNonces[M.nonce] == true on source chain
    AND cancelLock(M.nonce) MUST revert
    AND receive_from_eth(M, ...) MUST revert (replay)
    
  IF cancelLock(M.nonce) succeeded on source chain:
    THEN processedNonces[M.nonce] == true
    AND receive_from_eth(M, ...) SHOULD fail (deadline check)
```

This invariant prevents the race condition between `cancelLock()` and `releaseTokens()` for the same transfer.

### 7.4 State Transition Table

| From | To | Trigger | Conditions | Actions |
|------|-----|---------|------------|---------|
| - | LOCKED | lockTokens() | amount > 0, token supported, fee paid, limits OK | Transfer tokens to bridge, emit event |
| LOCKED | PENDING | receive_from_eth() | valid EIP-712 signatures, deadline OK | Mint tokens, start challenge window |
| LOCKED | - | cancelLock() | deadline passed, not processed | Refund tokens to sender |
| PENDING | FINALIZED | finalize_pending() | challenge_deadline passed | Archive, distribute tail fees |
| PENDING | FINALIZED | (implicit) | TTL expired after grace | Considered finalized |
| PENDING | REVERTED | challenge_transfer() | valid fraud proof, within window | Burn tokens, slash validators, reward challenger (atomic) |

**Note on CHALLENGED state:** The challenge flow is **atomic** — there is no persistent CHALLENGED state. If `challenge_transfer()` succeeds (fraud proof valid), the transfer transitions directly PENDING → REVERTED in a single transaction. If the fraud proof is invalid, the transaction reverts and the transfer remains PENDING. This design avoids complexity of a two-phase challenge/resolve flow. See §8.1 for the implementation.

### 7.5 Forbidden Transitions

| Transition | Why Forbidden |
|------------|---------------|
| FINALIZED → any | Finality is permanent |
| REVERTED → any | Reversion is permanent |
| PENDING → LOCKED | Cannot unwind after mint |
| any → PENDING | Can only enter PENDING from LOCKED via valid proof |
| LOCKED → FINALIZED | Must pass through PENDING |

---

## 8. Challenge & Dispute Resolution

### 8.1 Challenge Mechanism

```rust
/// Challenge flow
pub fn challenge_transfer(
    env: Env,
    challenger: Address,
    transfer_id: BytesN<32>,
    fraud_proof: FraudProof,
) -> Result<(), Error> {
    // 1. Verify challenger has posted bond
    let bond = get_challenger_bond(&env, &challenger)?;
    ensure!(bond >= CHALLENGER_BOND_AMOUNT, Error::InsufficientBond);
    
    // 2. Load pending transfer
    let pending = load_pending_transfer(&env, &transfer_id)?;
    ensure!(pending.status == TransferStatus::Pending, Error::InvalidStatus);
    
    // 3. Check within challenge window
    ensure!(
        env.ledger().sequence() < pending.challenge_deadline,
        Error::ChallengeWindowExpired
    );
    
    // 4. Verify fraud proof (only valid types)
    verify_fraud_proof(&env, &pending.message, &fraud_proof)?;
    
    // 5. Revert transfer
    burn_minted_tokens(&env, &pending)?;
    
    // 6. Slash fraudulent validators
    let slashed_amount = slash_validators(&env, &fraud_proof)?;
    
    // 7. Reward challenger
    let reward = min(slashed_amount * 50 / 100, MAX_CHALLENGER_REWARD);
    transfer_reward(&env, &challenger, reward)?;
    
    // 8. Return challenger bond
    return_bond(&env, &challenger)?;
    
    // 9. Update status
    update_status(&env, &transfer_id, TransferStatus::Reverted)?;
    
    Ok(())
}
```

### 8.2 Fraud Proofs (Only Implementable Types)

```rust
/// Only two fraud proof types that are actually implementable:

pub enum FraudProof {
    /// 1. Block not in canonical finalized chain
    /// Proof: attestations from 2/3+ validators that they verified via Beacon API
    /// NOTE: This is governance-style (validator consensus), NOT trustless
    BlockOrphaned {
        message: TransferMessage,
        signatures: Vec<Signature>,
        finalized_checkpoint: Checkpoint,
        non_canonical_attestations: Vec<Signature>,
    },
    
    /// 2. Receipt exists but data doesn't match
    /// Proof: Beacon→Execution linking + MPT inclusion + receipt parsing
    ReceiptMismatch {
        message: TransferMessage,
        signatures: Vec<Signature>,
        /// Execution block hash (keccak256 of header)
        execution_block_hash: BytesN<32>,
        /// RLP-encoded execution block header
        execution_block_header: Bytes,
        /// Beacon finality proof
        finalized_checkpoint: Checkpoint,
        /// 2/3+ validator attestations: beacon_block_root → execution_block_hash
        block_link_attestations: Vec<SignedBlockLink>,
        /// NORMATIVE MPT proof fields (see below)
        mpt_nodes: Vec<Bytes>,
        mpt_path: Bytes,
        receipt_rlp: Bytes,
    },
}

// NOTE: EventNotInBlock (exclusion proof) is NOT supported
// because Merkle exclusion proofs are impractical for Ethereum receipt tries
```

**CRITICAL: BlockOrphaned is governance-style, not trustless**

`BlockOrphaned` requires 2/3+ validator attestations that the Beacon API showed a different canonical root. This is NOT an independent cryptographic proof—it's a consensus decision by the validator set.

**Implications:**
- BlockOrphaned ≠ trustless fraud proof
- It's suitable for Tier 1/2 orphan resolution (small amounts, acceptable trust)
- It provides slashing evidence for soft penalties
- It should NOT be the sole security mechanism against large-scale attacks

**Security model:**
- If validators correctly use Beacon API: BlockOrphaned catches honest reorgs
- If 7+ validators collude: they could falsely attest orphan (but they control the bridge anyway)
- BlockOrphaned adds marginal security for edge cases, not fundamental security

**Upgrade path:** Future versions may add SSZ Merkle proofs from beacon state to prove canonical chain membership trustlessly (requires beacon light client on Soroban—expensive but possible).

**ReceiptMismatch verification steps (correct order):**

```
1. verify_checkpoint(finalized_checkpoint)
   └─ Ensure beacon block root is finalized

2. verify_block_link_attestations(beacon_root, execution_hash, attestations)
   └─ 2/3+ validators attested beacon_root → execution_hash mapping

3. keccak256(execution_block_header) == execution_block_hash
   └─ Header authenticity check

4. parse_receipts_root_from_header(header)
   └─ Extract receipts_root from execution header

5. verify_receipt_mpt_proof(mpt_nodes, mpt_path, receipt_rlp, receipts_root)
   └─ Receipt inclusion in receipts trie (MPT verification)

6. verify_receipt_mismatch(message, receipt)
   └─ At least one field differs: amount, recipient, token, or nonce
```

**Who supplies what for ReceiptMismatch:**

| Component | Supplied By | Trust Model |
|-----------|-------------|-------------|
| `execution_block_header` | Challenger | Verified via keccak256 hash |
| `receipt_rlp` + MPT proof | Challenger | Verified via MPT against receipts_root |
| `block_link_attestations` | Validators (at signing time) | Trusted for beacon→execution linkage only |
| `finalized_checkpoint` | Public (beacon chain) | Objectively verifiable |

**Key insight:** Validators are NOT trusted for receipt contents — only for beacon→execution block linkage (step 2). The challenger provides all receipt data, which is cryptographically verified against the execution block header. Any mismatch between proven receipt and signed TransferMessage is slashable.

**NORMATIVE: Ethereum Receipt Inclusion Proof Format (MPT)**

The ReceiptMismatch proof MUST include an Ethereum receipt trie proof encoded as:

| Field | Type | Description |
|-------|------|-------------|
| `mpt_nodes` | `Vec<Bytes>` | RLP-encoded trie nodes along the proof path |
| `mpt_path` | `Bytes` | Trie key path (RLP-encoded transaction index as nibbles) |
| `receipt_rlp` | `Bytes` | RLP-encoded receipt value recovered from the proof |

Implementations MUST verify the proof against `receipts_root` from the execution block header.

**WARNING:** Any `Vec<BytesN<32>>` / "sibling hashes" representation is **NON-NORMATIVE placeholder** and MUST NOT be used in production. Ethereum uses Merkle Patricia Tries (MPT), not binary Merkle trees.

```rust
/// Verify fraud proof
fn verify_fraud_proof(
    env: &Env,
    message: &TransferMessage,
    proof: &FraudProof,
) -> Result<(), Error> {
    match proof {
        FraudProof::BlockOrphaned { 
            finalized_checkpoint, 
            non_canonical_attestations,
            .. 
        } => {
            // Verify checkpoint is valid (stored or signed by 2/3+)
            verify_checkpoint(&env, finalized_checkpoint)?;
            
            // Verify 2/3+ validators attested that source_block_root
            // is NOT in canonical chain at finalized_checkpoint
            let attestation_count = verify_attestations(
                &env,
                &message.source_block_root,
                finalized_checkpoint,
                non_canonical_attestations,
            )?;
            
            let threshold = (get_validator_count(&env) * 2) / 3;
            ensure!(attestation_count >= threshold, Error::InsufficientAttestations);
        },
        
        FraudProof::ReceiptMismatch { 
            execution_block_hash,
            execution_block_header,
            receipt_rlp, 
            merkle_proof, 
            finalized_checkpoint,
            block_link_attestations,
            ..
        } => {
            // Step 1: Verify beacon block root (from message) is finalized
            verify_checkpoint(&env, finalized_checkpoint)?;
            
            // Step 2: Verify beacon → execution linking via 2/3+ attestations
            // This confirms execution_block_hash belongs to message.source_block_root
            verify_block_link_attestations(
                &env,
                &message.source_block_root,  // beacon root
                execution_block_hash,
                block_link_attestations,
            )?;
            
            // Step 3: Verify execution header hash matches claimed hash
            let computed_hash = keccak256(execution_block_header);
            ensure!(
                computed_hash == *execution_block_hash,
                Error::ExecutionBlockMismatch
            );
            
            // Step 4: Parse execution header, extract receipts_root
            let receipts_root = parse_receipts_root(execution_block_header)?;
            
            // Step 5: Verify Merkle Patricia Trie inclusion of receipt
            verify_receipt_mpt_proof(
                receipt_rlp,
                merkle_proof,
                &receipts_root,
            )?;
            
            // Step 6: Parse receipt, find bridge event, verify mismatch
            let receipt = parse_receipt(receipt_rlp)?;
            let event = find_bridge_event(&receipt)?;
            
            let has_mismatch = 
                event.amount != message.amount ||
                event.recipient != message.recipient ||
                event.token != message.token ||
                event.nonce != message.nonce;
            
            ensure!(has_mismatch, Error::NoMismatchFound);
        },
    }
    
    Ok(())
}
```

### 8.3 Challenger Bond Economics

```
Challenger Bond: 1,000 XLM (or equivalent)

Outcomes:
├── Challenge succeeds (fraud proven)
│   ├── Bond returned: 100%
│   ├── Reward: 50% of slashed validator stake (capped at 100,000 XLM)
│   └── Gas refunded: from slashed stake
│
└── Challenge fails (invalid proof)
    ├── Bond slashed: 100%
    └── Gas paid: by challenger (lost)

Economics:
- Challenge is profitable if: P(success) * reward > bond + gas
- For honest challengers: always profitable (success = 100%)
- For griefing: unprofitable (lose bond every time)
```

---

## 9. Validator Economics

### 9.1 Staking Requirements

| Parameter | Value |
|-----------|-------|
| Minimum Stake per Validator | 100,000 XLM |
| Lock Period | 30 days (unstaking) |
| Max Validators | 20 |
| Active Set | 10 |
| Threshold | 7-of-10 |

**Security Formula:**
```
MIN_TOTAL_STAKE >= DAILY_CAP * SECURITY_MULTIPLIER

Where:
- DAILY_CAP = $5,000,000
- SECURITY_MULTIPLIER = 1.5 (funds must exceed max daily theft)
- MIN_TOTAL_STAKE = $7,500,000
- Per validator (10): $750,000 minimum

Note: MIN_STAKE = 100,000 XLM is the protocol minimum.
Governance must ensure actual stakes satisfy the security formula.
If XLM price drops, governance may need to:
- Increase MIN_STAKE, or
- Reduce DAILY_CAP, or
- Add more validators
```

```rust
pub struct StakingContract {
    stakes: Map<Address, ValidatorStake>,
    unstaking: Map<Address, UnstakingRequest>,
    total_staked: i128,
}

pub struct ValidatorStake {
    amount: i128,
    staked_at: u32,
    rewards_claimed: i128,
    slash_count: u32,
}

/// Security check (governance must ensure this)
pub fn check_security_formula(
    total_stake: i128,
    daily_cap: i128,
    security_multiplier: i128,
) -> bool {
    total_stake >= daily_cap * security_multiplier / 100
}
```

### 9.2 Slashing Conditions

| Offense | Severity | Penalty | Evidence Required |
|---------|----------|---------|-------------------|
| Tier 1 orphan signing | Soft | 1% stake | Validator attestations |
| Tier 2 orphan signing | Soft | 5% stake | Validator attestations |
| Equivocation (double-sign) | Hard | 50% stake | Two conflicting signatures |
| Finalized conflict | Critical | 100% stake + ban | Fraud proof via challenge |
| Extended inactivity (>7 days) | Soft | 10% stake | Activity logs |
| Censorship | Hard | 30% stake | Force relay proof |
| Invalid beacon→execution link | Critical | 100% stake + ban | See below |

**Slashing for Invalid Beacon→Execution Link (SignedBlockLink):**

Hard slashing (100% stake) is applied if a validator signs a `SignedBlockLink` where:
- `beacon_block_root` refers to a **finalized** beacon block, AND
- The signed `execution_block_hash` does **NOT** correspond to the `execution_payload` of that beacon block

Such behavior constitutes **cryptographic equivocation against finalized Ethereum consensus**. The evidence is:
1. The finalized beacon block (obtainable from any beacon node)
2. The `SignedBlockLink` with mismatched `execution_block_hash`
3. Signature verification proving the validator signed it

This is unambiguous fraud — a finalized beacon block has exactly one execution payload, and lying about this mapping is slashable at maximum penalty.

### 9.3 Reward Distribution

```
Per-transfer fee distribution (with tail payout):

UPFRONT (at mint) — 65% of total fee:
├── Validators: 30% (split among signers)
├── Relayer: 25% (first delivery)
└── Storage Pool: 10%

AFTER FINALIZATION (tail payout) — 35% of total fee:
├── Validators: 30% (split among signers)
└── Challenger Reserve: 5%

Total:
├── Validators: 60%
├── Relayer: 25%
├── Storage Pool: 10%
└── Challenger Reserve: 5%

Tail payout incentive:
- Validators only get full 60% if transfer finalizes cleanly
- If reverted: lose 30% tail + slashing
- Strong incentive against signing fraudulent transfers
```

### 9.4 Validator Rotation

```rust
/// Validator set changes require 2/3 approval
pub fn propose_validator_change(
    env: Env,
    proposer: Address,
    change: ValidatorChange,
) -> Result<u64, Error> {
    proposer.require_auth();
    ensure!(is_validator(&env, &proposer), Error::NotValidator);
    
    let proposal_id = create_proposal(&env, change)?;
    vote_proposal(&env, proposal_id, &proposer, true)?;
    
    Ok(proposal_id)
}

pub fn execute_validator_change(
    env: Env,
    proposal_id: u64,
) -> Result<(), Error> {
    let proposal = load_proposal(&env, proposal_id)?;
    
    ensure!(
        env.ledger().sequence() >= proposal.voting_deadline,
        Error::VotingActive
    );
    
    let approval_rate = proposal.yes_votes * 100 / get_validator_count(&env);
    ensure!(approval_rate >= 67, Error::InsufficientApproval);
    
    match proposal.change {
        ValidatorChange::Add(validator) => add_validator(&env, &validator)?,
        ValidatorChange::Remove(validator) => remove_validator(&env, &validator)?,
        ValidatorChange::UpdateThreshold(t) => update_threshold(&env, t)?,
    }
    
    Ok(())
}
```

**INVARIANT: Pending Transfer Validity Across Validator Set Changes**

Validator set changes MUST NOT invalidate pending transfers. Transfers signed under a previous validator set remain valid as long as the signatures satisfy the threshold that was **active at signing time**.

| Scenario | Behavior |
|----------|----------|
| Validator removed after signing | Transfer still valid if remaining signers meet threshold |
| Threshold increased after signing | Transfer valid under old threshold |
| New validator added | Does not affect existing transfers |

**Implementation note:** Signature verification on destination chain checks against the validator set at the time of verification. To prevent edge cases, validator removals SHOULD include a grace period longer than the maximum challenge window, ensuring all pending transfers can complete.

---

## 10. Keeper Economics

### 10.1 Fee Structure

```rust
pub struct FeeConfig {
    /// Minimum fee in native token (wei for ETH, stroops for XLM)
    min_fee: u128,
    
    /// Fee in basis points (1 bp = 0.01%)
    fee_bps: u32,
    
    /// Maximum fee cap
    max_fee: u128,
}

// Default configuration (v1: Ethereum ERC-20 stablecoins → Stellar wrapped tokens)
const DEFAULT_FEE_CONFIG: FeeConfig = FeeConfig {
    min_fee: 10_000_000_000_000_000,  // 0.01 ETH
    fee_bps: 10,                       // 0.1%
    max_fee: 1_000_000_000_000_000_000, // 1 ETH
};
```

### 10.2 Fee Distribution

See Section 9.3 for full breakdown with tail payouts.

### 10.3 Relayer Competition & Anti-frontrunning

**Two-step claim system:**

```rust
/// Step 1: Relayer claims transfer
pub fn claim_relay(
    env: Env,
    relayer: Address,
    transfer_id: BytesN<32>,
) -> Result<(), Error> {
    relayer.require_auth();
    
    ensure!(!is_claimed(&env, &transfer_id), Error::AlreadyClaimed);
    
    let bond = get_relayer_bond(&env, &relayer)?;
    ensure!(bond >= RELAYER_BOND, Error::InsufficientBond);
    
    let claim = RelayClaim {
        relayer: relayer.clone(),
        claimed_at: env.ledger().sequence(),
        deadline: env.ledger().sequence() + CLAIM_WINDOW_LEDGERS,
    };
    
    // Store claim with TTL
    let ttl = CLAIM_WINDOW_LEDGERS + GRACE_PERIOD_LEDGERS;
    env.storage().temporary().set(&(CLAIMS, transfer_id.clone()), &claim);
    env.storage().temporary().extend_ttl(&(CLAIMS, transfer_id.clone()), ttl, ttl);
    
    Ok(())
}

/// Step 2: Relayer delivers (within claim window)
pub fn deliver_relay(
    env: Env,
    relayer: Address,
    proof: TransferProof,
) -> Result<(), Error> {
    relayer.require_auth();
    
    let transfer_id = compute_transfer_id(&env, &proof.message);
    
    let claim = load_claim(&env, &transfer_id)?;
    ensure!(claim.relayer == relayer, Error::NotClaimer);
    ensure!(
        env.ledger().sequence() <= claim.deadline,
        Error::ClaimExpired
    );
    
    process_transfer(&env, proof)?;
    distribute_relayer_fee(&env, &relayer)?;
    
    Ok(())
}

/// Reclaim after deadline (anti-griefing)
pub fn reclaim_after_deadline(
    env: Env,
    new_relayer: Address,
    transfer_id: BytesN<32>,
) -> Result<(), Error> {
    if let Some(claim) = try_load_claim(&env, &transfer_id) {
        ensure!(
            env.ledger().sequence() > claim.deadline,
            Error::ClaimActive
        );
        
        // Slash original claimer's bond (partial)
        let penalty = RELAYER_BOND * CLAIM_FAILURE_PENALTY_BPS / 10000;
        slash_relayer_bond(&env, &claim.relayer, penalty)?;
        
        // Clear expired claim
        env.storage().temporary().remove(&(CLAIMS, transfer_id.clone()));
    }
    
    // New relayer can now claim
    claim_relay(env, new_relayer, transfer_id)
}
```

### 10.4 Anti-censorship Incentives

```rust
/// Force relay after timeout (anyone can call)
pub fn force_relay(
    env: Env,
    caller: Address,
    full_proof: FullTransferProof,
) -> Result<(), Error> {
    let lock_time = extract_lock_timestamp(&full_proof)?;
    ensure!(
        env.ledger().timestamp() > lock_time + FORCE_RELAY_TIMEOUT,
        Error::TimeoutNotReached
    );
    
    // Verify FULL proof
    verify_full_ethereum_proof(&env, &full_proof)?;
    
    process_transfer(&env, full_proof.into())?;
    
    // Pay caller bonus
    let fee = full_proof.message.fee_required + full_proof.message.tip;
    let bonus = fee * FORCE_RELAY_BONUS_BPS / 10000;
    transfer_to_caller(&env, &caller, fee + bonus)?;
    
    // Penalize validators for censorship
    penalize_censorship(&env)?;
    
    Ok(())
}
```

### 10.5 MEV Considerations

| Vector | Risk | Mitigation |
|--------|------|------------|
| Relayer frontrunning | Medium | Two-step claim system |
| Sandwich attack | Low | No DEX interaction, transfer limits |
| Time-bandit attack | Very Low | Slashing for orphan signing |

---

## 11. Storage & State Management

### 11.1 Replay Protection (Per-Domain)

```rust
/// Domain-separated replay protection
/// Each (source_chain, dest_chain, token) has its own nonce space

#[contracttype]
#[derive(Clone, Hash, PartialEq, Eq)]
pub struct TransferDomain {
    pub source_chain: u32,
    pub dest_chain: u32,
    pub token: BytesN<32>,
}

pub struct ReplayProtection {
    window_base: u64,
    bitmap: BytesN<256>,  // 2048 nonces
    last_nonce: u64,      // Monotonic: max nonce ever seen (never decreases)
}

impl ReplayProtection {
    const MAX_GAP: u64 = 8192;
    const WINDOW_SIZE: u64 = 2048;
    
    pub fn check_and_mark(
        &mut self,
        env: &Env,
        domain: &TransferDomain,
        nonce: u64,
    ) -> Result<(), Error> {
        // Domain separation: each domain has its own ReplayProtection
        let key = (REPLAY, domain.clone());
        
        // ... bitmap logic same as before ...
        
        Ok(())
    }
}
```

### 11.2 Pending Transfers & TTL

```rust
/// Critical TTL invariant:
/// TTL(pending) >= challenge_window + grace_period
/// 
/// If pending expires AFTER grace period, transfer is implicitly finalized
/// This prevents stuck state if no one calls finalize_pending()

pub fn save_pending_transfer(
    env: &Env,
    transfer_id: BytesN<32>,
    pending: &PendingTransfer,
    config: &BridgeConfig,
) {
    // TTL calculation
    let min_ttl = config.challenge_window_ledgers + config.grace_period_ledgers;
    
    env.storage().temporary().set(&(PENDING, transfer_id.clone()), pending);
    env.storage().temporary().extend_ttl(&(PENDING, transfer_id.clone()), min_ttl, min_ttl);
    
    // Track in pre-finalized set for accumulator sweep
    add_to_prefinalized_queue(env, &transfer_id, pending.challenge_deadline);
}

/// Implicit finalization after TTL expiry
/// If pending storage entry expired after grace period,
/// transfer is considered finalized (challenge window has passed)
pub fn get_transfer_status(
    env: &Env,
    transfer_id: BytesN<32>,
    challenge_deadline: u32,
    grace_period: u32,
) -> TransferStatus {
    // Check pending storage first
    if let Some(pending) = env.storage().temporary().get(&(PENDING, transfer_id.clone())) {
        return pending.status;
    }
    
    // Storage entry doesn't exist - check finalized cache (fast O(1) lookup)
    if is_in_finalized_cache(env, &transfer_id) {
        return TransferStatus::Finalized;
    }
    
    // Not in cache - could be:
    // 1. Never existed
    // 2. Old transfer (cache expired after 30 days)
    // 3. Pending sweep
    // 
    // For old transfers: use external indexer (on-chain proofs not supported in v1.0)
    TransferStatus::Unknown
}
```

**EXPLICIT RULE: Pending TTL Expiry Without Finalize**

If a `PendingTransfer` reaches its TTL without being explicitly finalized or successfully challenged (reverted):

| Condition | Outcome |
|-----------|---------|
| TTL expired AND challenge_deadline passed | Transfer is **FINALIZED by default** |
| No further challenges accepted | Challenge window has closed |
| Tail validator rewards released | Via `sweep_finalized()` |
| Transfer state archived | Removed from temporary storage, added to accumulator |

**Rationale:** `TTL ≥ challenge_window + grace_period` ensures honest challengers had sufficient time. Implicit finalization prevents stuck state if no one calls `finalize_pending()`.

**What happens if `finalize_pending()` is never called?**
1. Pending storage entry expires after TTL
2. `sweep_finalized()` (or any query) treats it as implicitly finalized
3. Transfer is added to `finalized_cache` and accumulator
4. Validator tail rewards are released

This is a **safe default** because the challenge window has definitively closed.

**CRITICAL: Dispute Cutoff**

After `challenge_deadline + grace_period` passes, challenges MUST be rejected. This is enforced by:
1. `challenge_transfer()` checks `env.ledger().sequence() < pending.challenge_deadline`
2. Once TTL expires, pending entry is removed — no target to challenge
3. Once in `finalized_cache`, status is permanent

This makes the transfer lifecycle formally closed and auditable.

**Accumulator for implicit finalization proofs:**

When pending transfers expire, we need a permanent record for:
1. Proving finalization status to external parties
2. Token conservation audits
3. Dispute resolution if storage was corrupted

```rust
/// Finalized transfers accumulator (append-only hash-chain digest)
/// Keepers periodically sweep expired pending transfers into accumulator
/// 
/// NOTE: v1.0 uses a simple hash-chain: new_digest = keccak256(old_digest || transfer_id)
/// This is NOT proof-capable (cannot prove membership of individual transfers).
/// MMR (Merkle Mountain Range) with on-chain proofs planned for future versions.

const ACCUMULATOR: Symbol = symbol_short!("accum");
const PREFINALIZED: Symbol = symbol_short!("prefin");
const FINALIZED_CACHE: Symbol = symbol_short!("fincache");

/// Cache TTL: 30 days (sufficient for most queries)
const FINALIZED_CACHE_TTL: u32 = 30 * 24 * 60 * 60 / 5;  // ~518400 ledgers

/// Max cache entries (to bound storage)
const MAX_CACHE_ENTRIES: u32 = 100_000;

#[contracttype]
pub struct FinalizedAccumulator {
    /// Hash-chain digest of all finalized transfer_ids (NOT a Merkle root)
    pub digest: BytesN<32>,
    /// Number of finalized transfers
    pub count: u64,
    /// Last sweep ledger
    pub last_sweep: u32,
}

/// NOTE: The hash-chain accumulator is maintained for auditability (digest changes = 
/// detectable tampering). v1.0 does NOT expose on-chain membership proofs to users —
/// external indexer is required for transfers older than finalized_cache TTL (30 days).
/// On-chain historical proofs (via MMR) planned for future versions.

#[contracttype]
pub struct PreFinalizedEntry {
    pub transfer_id: BytesN<32>,
    pub challenge_deadline: u32,
}

/// Rolling cache page for fast membership lookup
#[contracttype]
pub struct FinalizedCachePage {
    /// Page number (for pagination)
    pub page: u32,
    /// Transfer IDs in this page (up to 1000)
    pub transfer_ids: Vec<BytesN<32>>,
    /// Creation ledger
    pub created_at: u32,
}

/// Keeper function: sweep expired pending transfers into accumulator
pub fn sweep_finalized(env: Env) -> Result<u32, Error> {
    let config: BridgeConfig = env.storage().instance().get(&CONFIG)?;
    let current_ledger = env.ledger().sequence();
    let grace_end = current_ledger.saturating_sub(config.grace_period_ledgers);
    
    // Load prefinalized queue
    let queue: Vec<PreFinalizedEntry> = env.storage().persistent()
        .get(&PREFINALIZED)
        .unwrap_or(Vec::new(&env));
    
    let mut swept = 0u32;
    let mut remaining = Vec::new(&env);
    let mut to_add_to_accumulator = Vec::new(&env);
    
    for entry in queue.iter() {
        if entry.challenge_deadline <= grace_end {
            // Challenge window + grace expired - finalize
            // Check if explicitly finalized or reverted (via challenge)
            if let Some(pending) = env.storage().temporary().get(&(PENDING, entry.transfer_id.clone())) {
                if pending.status == TransferStatus::Pending {
                    // Implicitly finalized
                    to_add_to_accumulator.push_back(entry.transfer_id.clone());
                    swept += 1;
                }
                // If reverted/finalized - already handled
            } else {
                // Storage expired - implicitly finalized
                to_add_to_accumulator.push_back(entry.transfer_id.clone());
                swept += 1;
            }
        } else {
            remaining.push_back(entry);
        }
    }
    
    // Update prefinalized queue
    env.storage().persistent().set(&PREFINALIZED, &remaining);
    
    // Add to accumulator AND cache
    if !to_add_to_accumulator.is_empty() {
        add_to_accumulator(&env, &to_add_to_accumulator)?;
        add_to_finalized_cache(&env, &to_add_to_accumulator)?;
    }
    
    // Distribute tail fees for swept transfers
    for tid in to_add_to_accumulator.iter() {
        distribute_fees_tail_implicit(&env, &tid)?;
    }
    
    Ok(swept)
}

/// Add transfer_ids to Merkle accumulator
fn add_to_accumulator(env: &Env, transfer_ids: &Vec<BytesN<32>>) -> Result<(), Error> {
    let mut acc: FinalizedAccumulator = env.storage().persistent()
        .get(&ACCUMULATOR)
        .unwrap_or(FinalizedAccumulator {
            digest: BytesN::from_array(env, &[0u8; 32]),
            count: 0,
            last_sweep: 0,
        });
    
    // Hash-chain update: new_digest = keccak256(old_digest || transfer_id)
    // NOT proof-capable - upgrade to MMR for membership proofs in future versions
    for tid in transfer_ids.iter() {
        acc.digest = env.crypto().keccak256(
            &[acc.digest.to_array(), tid.to_array()].concat().into()
        ).into();
        acc.count += 1;
    }
    
    acc.last_sweep = env.ledger().sequence();
    env.storage().persistent().set(&ACCUMULATOR, &acc);
    
    Ok(())
}

/// Add transfer_ids to finalized cache (for fast membership lookup)
fn add_to_finalized_cache(env: &Env, transfer_ids: &Vec<BytesN<32>>) -> Result<(), Error> {
    for tid in transfer_ids.iter() {
        // Store each transfer_id with TTL
        // Key: (FINALIZED_CACHE, transfer_id)
        // Value: true (just a marker)
        let key = (FINALIZED_CACHE, tid.clone());
        env.storage().persistent().set(&key, &true);
        env.storage().persistent().extend_ttl(&key, FINALIZED_CACHE_TTL, FINALIZED_CACHE_TTL);
    }
    
    Ok(())
}

/// Check if transfer_id is in finalized cache (fast membership)
/// Returns true if definitely finalized, false if unknown (may still be finalized but expired from cache)
fn is_in_finalized_cache(env: &Env, transfer_id: &BytesN<32>) -> bool {
    let key = (FINALIZED_CACHE, transfer_id.clone());
    env.storage().persistent().has(&key)
}

/// NOT SUPPORTED in v1.0: verify_finalized_with_proof() uses hash-chain accumulator
/// which is incompatible with standard Merkle proofs. Use finalized_cache for membership.
/// 
/// For transfers older than cache TTL (30 days), use external indexer.
/// Proof-capable accumulator (MMR) planned for future versions.
pub fn verify_finalized_with_proof(
    _env: Env,
    _transfer_id: BytesN<32>,
    _merkle_proof: Vec<BytesN<32>>,
    _leaf_index: u64,
) -> Result<bool, Error> {
    // v1.0: Always return error - proofs not supported with hash-chain accumulator
    Err(Error::Unsupported)
}
```

**Finalization Membership Model (v1.0):**

In v1.0 the bridge provides membership guarantees via `finalized_cache` (TTL-backed Map) for recent transfers (last 30 days). The "accumulator root" is maintained as an append-only digest for auditability, but does **NOT** provide Merkle membership proofs.

| Membership Query | Method | Supported |
|-----------------|--------|-----------|
| Recent (< 30 days) | `is_in_finalized_cache()` | ✅ Yes |
| Old (> 30 days) | `verify_finalized_with_proof()` | ❌ No (v1.0) |
| Old (> 30 days) | External indexer | ✅ Yes (off-chain) |

**Upgrade path:** Future versions will replace hash-chain accumulator with MMR (Merkle Mountain Range) to enable on-chain membership proofs for historical transfers.

**Prefinalized queue bounds:**

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| Max entries | 100,000 | ~1 week of transfers at max rate |
| GC strategy | Sweep clears processed entries | Automatic cleanup |
| Overflow | Reject new transfers until swept | Safety valve |

**Queue boundedness implementation:**
PREFINALIZED MUST be stored in bounded pages (e.g., `prefinalized/page/{i}`) with maximum 1,000 entries per page and TTL. `sweep_finalized()` processes at most `MAX_SWEEP_ITEMS` (100) per call to prevent compute/footprint exhaustion.

If prefinalized queue exceeds MAX_PREFINALIZED_ENTRIES, `receive_from_eth()` should fail with `Error::QueueFull` until keeper runs `sweep_finalized()`.

**Finalized cache design:**

- **Storage**: Per-transfer key with 30-day TTL
- **Lookup**: O(1) via `is_in_finalized_cache()`
- **Old transfers**: Use external indexer (on-chain proofs not supported in v1.0)
- **Cost**: ~100 bytes per transfer, auto-expires

**Keeper responsibility:**

| Task | Frequency | Who |
|------|-----------|-----|
| sweep_finalized() | Every 100 ledgers (~8 min) | Any keeper |
| extend_storage_ttl() | Every 6 hours | Any keeper |

Keepers are incentivized via storage pool fees (10% of transfer fees).

### 11.3 TTL Discipline (Auto-extend)

```rust
pub struct TTLConfig {
    replay_ttl: u32,         // 90 days
    validator_ttl: u32,      // 90 days
    checkpoint_ttl: u32,     // 90 days
    pending_ttl: u32,        // challenge_window + grace
    min_ttl_threshold: u32,  // 15 days - extend if below this
}

impl TTLConfig {
    /// Auto-extend ALL critical data on every transfer
    pub fn auto_extend_all(&self, env: &Env) -> Result<(), Error> {
        // 1. Replay protection (per-domain keys)
        for domain in get_active_domains(env) {
            let key = (REPLAY, domain);
            let ttl = env.storage().persistent().get_ttl(&key);
            if ttl < self.min_ttl_threshold {
                env.storage().persistent().extend_ttl(&key, self.replay_ttl, self.replay_ttl);
            }
        }
        
        // 2. Validator set
        for validator in get_all_validators(env) {
            let key = (VALIDATORS, validator.eth_address.clone());
            let ttl = env.storage().persistent().get_ttl(&key);
            if ttl < self.min_ttl_threshold {
                env.storage().persistent().extend_ttl(&key, self.validator_ttl, self.validator_ttl);
            }
        }
        
        // 3. Recent checkpoints (keep last N)
        let recent_epochs = get_recent_checkpoint_epochs(env, 100);
        for epoch in recent_epochs {
            let key = (CHECKPOINTS, epoch);
            let ttl = env.storage().persistent().get_ttl(&key);
            if ttl < self.min_ttl_threshold {
                env.storage().persistent().extend_ttl(&key, self.checkpoint_ttl, self.checkpoint_ttl);
            }
        }
        
        Ok(())
    }
}

/// Public keeper function
pub fn extend_storage_ttl(env: Env) -> Result<(), Error> {
    let config = TTLConfig::default();
    config.auto_extend_all(&env)?;
    
    // Pay from storage pool
    let cost = calculate_extension_cost(&env)?;
    debit_storage_pool(&env, cost)?;
    
    Ok(())
}
```

### 11.4 Garbage Collection

```rust
// Pending transfers: auto-expire via Temporary storage TTL
// After challenge_window + grace: implicitly finalized

// Claims: auto-expire via Temporary storage TTL
// After claim_window + grace: freed automatically

// Old checkpoints: prune to last N
pub fn prune_old_checkpoints(env: &Env, keep_last_n: u32) -> Result<(), Error> {
    let all_epochs = get_all_checkpoint_epochs(env);
    
    if all_epochs.len() <= keep_last_n as usize {
        return Ok(());
    }
    
    // Sort descending, keep top N
    let mut epochs: Vec<u64> = all_epochs.into_iter().collect();
    epochs.sort_by(|a, b| b.cmp(a));
    
    for epoch in epochs.iter().skip(keep_last_n as usize) {
        env.storage().persistent().remove(&(CHECKPOINTS, *epoch));
    }
    
    Ok(())
}
```

---

## 12. Risk Management

### 12.1 Per-transfer Limits

| Tier | Max Amount | Finality Wait | Use Case |
|------|------------|---------------|----------|
| 1 (Fast) | $1,000 | ~2-3 min | Small retail |
| 2 (Standard) | $50,000 | ~7 min | Medium transfers |
| 3 (Safe) | $500,000 | ~15 min | Large transfers |
| 4 (Paranoid) | Unlimited | ~20 min | Institutional |

**Note:** USD amounts assume Ethereum ERC-20 stablecoin (USDC/USDT/DAI) at 1:1 peg. Limits are enforced in token units matching USD value. Wrapped tokens on Stellar may trade at a discount/premium to their Ethereum counterparts depending on bridge liquidity and demand.

### 12.2 Daily/Hourly Caps

**Note:** In v1.0, volume caps apply to **ETH→Stellar direction only**. Stellar→ETH has no volume cap (symmetric caps planned for v2).

```rust
pub struct VolumeLimits {
    daily_cap: u128,       // $5,000,000 in stablecoin units (ETH→Stellar only)
    hourly_cap: u128,      // $1,000,000 (ETH→Stellar only)
    hourly_count_cap: u32, // 1,000 transfers
}
```

### 12.3 Validator Exposure Limits

```rust
pub struct ExposureLimits {
    /// Max pending amount per validator
    max_validator_exposure: u128,  // $1,000,000
}
```

---

## 13. Emergency & Failure Handling

### 13.1 Circuit Breaker

```rust
pub enum PauseLevel {
    Active = 0,
    SoftPause = 1,
    HardPause = 2,
}
```

### 13.2 Soft vs Hard Pause

**Operation Permission Matrix:**

| Operation | Active | Soft Pause | Hard Pause |
|-----------|:------:|:----------:|:----------:|
| lockTokens (ETH) | ✅ | ❌ | ❌ |
| send_to_eth (Stellar) | ✅ | ❌ | ❌ |
| cancelLock | ✅ | ✅ | ❌ |
| releaseTokens (ETH) | ✅ | ✅ | ❌ |
| receive_from_eth (Stellar) | ✅ | ✅ | ❌ |
| finalize_pending | ✅ | ✅ | ✅ |
| challenge_transfer | ✅ | ✅ | ✅ |
| sweep_finalized | ✅ | ✅ | ✅ |
| Governance actions | ✅ | ✅ | ✅ |

**Key insight:** Soft pause only blocks **initiation** of new transfers. Users can always complete in-flight transfers (cancel, release, finalize) and challenge fraud.

**Soft Pause Timing:**
- Requires: 5-of-10 validators
- Max duration: **1 hour (MUST automatically expire)**
- After 1 hour: auto-resumes OR requires 7-of-10 to extend
- Resume: immediate with 5-of-10 (no timelock)

**INVARIANT: Soft pause is time-bounded.** Soft pause MUST automatically expire after a maximum of 1 hour unless renewed by a new 7-of-10 validator vote (extension). This prevents indefinite bridge lockup via validator minority.

**Hard Pause Timing:**
- Requires: 7-of-10 validators
- No max duration
- Resume: requires 7-of-10 + 24h timelock

**IMPORTANT:** The 5-of-10 immediate resume applies **only to soft pause**. Hard pause resume **always** requires 7-of-10 + 24h timelock — there is no backdoor for quick hard pause removal.

```rust
impl CircuitBreaker {
    pub fn soft_pause(
        env: &Env,
        reason: String,
        signatures: Vec<Signature>,
    ) -> Result<(), Error> {
        verify_threshold_signatures(env, 5, &signatures)?;
        
        self.pause_level = PauseLevel::SoftPause;
        self.pause_reason = Some(reason);
        self.paused_at = Some(env.ledger().sequence());
        self.soft_pause_expires = Some(
            env.ledger().sequence() + SOFT_PAUSE_MAX_LEDGERS  // 1 hour
        );
        
        emit_pause_event(env, PauseLevel::SoftPause)?;
        
        Ok(())
    }
    
    /// Soft pause auto-expires after 1 hour
    pub fn check_soft_pause_expiry(&mut self, env: &Env) {
        if self.pause_level == PauseLevel::SoftPause {
            if let Some(expires) = self.soft_pause_expires {
                if env.ledger().sequence() >= expires {
                    self.pause_level = PauseLevel::Active;
                    self.pause_reason = None;
                    self.paused_at = None;
                    self.soft_pause_expires = None;
                    emit_resume_event(env, "soft_pause_expired").ok();
                }
            }
        }
    }
    
    /// Extend soft pause (requires 7-of-10)
    pub fn extend_soft_pause(
        env: &Env,
        signatures: Vec<Signature>,
    ) -> Result<(), Error> {
        ensure!(self.pause_level == PauseLevel::SoftPause, Error::NotSoftPaused);
        verify_threshold_signatures(env, 7, &signatures)?;
        
        // Can extend for another hour
        self.soft_pause_expires = Some(
            env.ledger().sequence() + SOFT_PAUSE_MAX_LEDGERS
        );
        
        Ok(())
    }
}
```

### 13.3 Recovery Checkpoints

```rust
pub struct RecoveryCheckpoint {
    ledger: u32,
    replay_protection_root: BytesN<32>,
    pending_transfers_root: BytesN<32>,
    validator_set_hash: BytesN<32>,
    attestations: Vec<Signature>,
}
```

### 13.4 Trapped Funds & Refunds

**Ethereum side:** User calls `cancelLock(nonce)` after deadline if not processed.

**Stellar side:** If pending TTL expires after grace period, funds are implicitly finalized (user keeps tokens).

**Governance refund:** For edge cases, requires 9-of-10 + hard pause.

---

## 14. Operational Procedures

### 14.1 Validator Setup

```bash
# System requirements
# - 8 CPU cores
# - 32 GB RAM
# - 500 GB SSD
# - 1 Gbps network
# - Ubuntu 22.04 LTS

# Install and configure
git clone https://github.com/your-org/stellar-eth-bridge
cd stellar-eth-bridge/validator
cargo build --release

# Generate keys (threshold signing setup)
./target/release/bridge-validator keygen \
    --output /etc/bridge/keys \
    --threshold 7 \
    --participants 10

# Configure
cat > /etc/bridge/config.toml <<EOF
[ethereum]
rpc_url = "https://eth-mainnet.your-node.com"
beacon_url = "https://beacon.your-node.com"

[stellar]
horizon_url = "https://horizon.stellar.org"
soroban_rpc_url = "https://soroban-rpc.stellar.org"

[bridge]
contract_eth = "0x..."
contract_stellar = "C..."

[validator]
key_path = "/etc/bridge/keys"
eth_address = "0x..."  # Derived from pubkey
stake_account = "G..."
EOF

systemctl enable bridge-validator
systemctl start bridge-validator
```

### 14.2 Relayer Operation

```bash
git clone https://github.com/your-org/stellar-eth-bridge
cd stellar-eth-bridge/relayer
cargo build --release

cat > /etc/bridge/relayer.toml <<EOF
[ethereum]
rpc_url = "https://eth-mainnet.your-node.com"
private_key = "\${ETH_PRIVATE_KEY}"

[stellar]
soroban_rpc_url = "https://soroban-rpc.stellar.org"
source_account = "G..."
secret_key = "\${STELLAR_SECRET}"

[relayer]
min_profit = "0.001"
poll_interval = "1s"
claim_window = "300"  # 5 minutes
EOF

./target/release/bridge-relayer --config /etc/bridge/relayer.toml
```

### 14.3 Monitoring & Alerts

```yaml
# Key metrics
bridge_validator_signatures_created_total
bridge_validator_last_signature_timestamp
bridge_relayer_transfers_delivered_total
bridge_daily_volume
bridge_pending_transfers_count
bridge_pause_level
bridge_storage_ttl_min

# Critical alerts
- alert: BridgePaused
  expr: bridge_pause_level > 0
  severity: critical
  
- alert: ValidatorInactive
  expr: time() - bridge_validator_last_signature_timestamp > 3600
  severity: warning
  
- alert: StorageTTLLow
  expr: bridge_storage_ttl_min < 1296000  # 15 days in seconds
  severity: warning
```

### 14.4 Routine Maintenance

```bash
# Daily: Create checkpoint
0 0 * * * /usr/local/bin/bridge-admin checkpoint create

# Every 6 hours: Extend storage TTLs
0 */6 * * * /usr/local/bin/bridge-admin storage extend-ttl

# Health check
*/5 * * * * /usr/local/bin/bridge-admin health check
```

---

## 15. Governance & Upgrades

### 15.1 Validator Set Changes

Requires 2/3 (7-of-10) approval.

### 15.2 Parameter Updates

| Parameter | Governance Required |
|-----------|---------------------|
| threshold | 7-of-10 + timelock |
| fee_bps | 5-of-10 |
| tier_limits | 7-of-10 |
| daily_cap | 7-of-10 |
| challenge_window | 7-of-10 + timelock |
| SUPPORTED_TOKENS | 7-of-10 + timelock + soft pause |

**SUPPORTED_TOKENS Update Procedure:**

Changes to `SUPPORTED_TOKENS` (add/remove tokens) require:

| Step | Requirement |
|------|-------------|
| 1 | Governance proposal with 7-of-10 validator approval |
| 2 | Timelock ≥ 48 hours before activation |
| 3 | Soft pause during activation (blocks new locks for changing token) |
| 4 | All in-flight transfers for the token must complete or expire |

**Rationale:** Prevents sudden token deactivation from trapping in-flight transfers. Users have 48+ hours notice plus soft pause ensures existing transfers complete.

**Adding a token:**
- No in-flight transfer risk
- Timelock still required for security review

**Removing a token:**
- High risk of trapping funds
- MUST wait for all pending transfers to finalize
- Consider: disable new locks first, remove after TTL expiry

### 15.3 Contract Upgrades

Requires 9-of-10 + 7 day timelock.

### 15.4 Migration Procedures

Version field in storage, migration function per upgrade.

### 15.5 Backward Compatibility Guarantees

- Message format: Versioned via bridge_id
- Storage format: Migration path for all upgrades
- Finalized transfers: Always honored

---

## 16. Security Analysis

### 16.1 Attack Vectors & Mitigations

| Attack | Mitigation |
|--------|------------|
| Validator Collusion (7+) | Economic stake, slashing, tail payouts |
| Replay Attack | Domain-separated nonces |
| Front-running | Two-step claim |
| Reorg Attack | Risk-tiered finality |
| Griefing | Challenger bonds |
| Censorship | Force relay, slashing |

### 16.2 Economic Security Model

```
To steal $X:
1. Corrupt 7 validators
2. Execute in 1 hour (before challenge)
3. If caught: 100% stake slashed

With security formula:
MIN_TOTAL_STAKE >= DAILY_CAP * 1.5
Attack cost > potential gain → UNPROFITABLE
```

### 16.3 Audit Recommendations

1. Smart contract audit (both chains)
2. Cryptography review (EIP-712, signature verification)
3. Economic model review
4. Bug bounty program ($500K max)

---

## 17. Protocol Constants & Parameters

### 17.0 Parameter Governance Scope

| Parameter | Updateable | Governance |
|-----------|------------|------------|
| BRIDGE_ID | No | Immutable |
| THRESHOLD | Yes | 7-of-10 + timelock |
| MIN_STAKE | Yes | 7-of-10 |
| FEE_BPS | Yes | 5-of-10 |
| TIER_LIMITS | Yes | 7-of-10 |
| CHALLENGE_WINDOW | Yes | 7-of-10 + timelock |
| DAILY_CAP | Yes | 7-of-10 |
| SUPPORTED_TOKENS | Yes | 7-of-10 |

### 17.1 Network Parameters

```rust
pub const ETH_CHAIN_ID: u32 = 1;
pub const ETH_BLOCK_TIME: u64 = 12;
pub const ETH_EPOCH_SLOTS: u64 = 32;

// NOTE: STELLAR_NETWORK_PASSPHRASE is used solely for Stellar SDK/RPC network identification
// and transaction signing context. It does NOT participate in EIP-712 domain encoding and is
// NOT hashed into the u32 network ID used in TransferMessage.sourceChainId/destChainId.
pub const STELLAR_NETWORK_PASSPHRASE: &str = "Public Global Stellar Network ; September 2015";
pub const STELLAR_LEDGER_TIME: u64 = 5;
```

### 17.2 Economic Parameters

```rust
// Fees
pub const MIN_FEE: u128 = 10_000_000_000_000_000;  // 0.01 ETH
pub const FEE_BPS: u32 = 10;  // 0.1%
pub const MAX_FEE: u128 = 1_000_000_000_000_000_000;  // 1 ETH

// Distribution (with tail payout)
pub const VALIDATOR_UPFRONT_BPS: u32 = 3000;  // 30%
pub const VALIDATOR_TAIL_BPS: u32 = 3000;     // 30%
pub const RELAYER_SHARE_BPS: u32 = 2500;      // 25%
pub const STORAGE_SHARE_BPS: u32 = 1000;      // 10%
pub const RESERVE_SHARE_BPS: u32 = 500;       // 5%

// Staking
pub const MIN_STAKE: i128 = 100_000_0000000;  // 100,000 XLM
pub const SECURITY_MULTIPLIER: u32 = 150;     // 1.5x
pub const UNSTAKING_PERIOD: u32 = 30 * 24 * 60 * 60 / 5;

// Supported tokens (v1: Ethereum ERC-20 stablecoins → Stellar wrapped tokens)
pub const SUPPORTED_TOKENS: &[&str] = &[
    "USDC",  // 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48 → wUSDC on Stellar
    "USDT",  // 0xdAC17F958D2ee523a2206206994597C13D831ec7 → wUSDT on Stellar
    "DAI",   // 0x6B175474E89094C44Da98b954EedeAC495271d0F → wDAI on Stellar
];
```

### 17.3 Security Parameters

```rust
pub const THRESHOLD: u32 = 7;
pub const MAX_VALIDATORS: u32 = 20;
pub const ACTIVE_VALIDATORS: u32 = 10;

pub const CHALLENGE_WINDOW_SECONDS: u64 = 3600;
pub const CHALLENGE_WINDOW_LEDGERS: u32 = 720;
pub const GRACE_PERIOD_LEDGERS: u32 = 288;  // ~24 minutes

pub const SOFT_PAUSE_MAX_LEDGERS: u32 = 720;  // 1 hour max

pub const CHALLENGER_BOND: i128 = 1000_0000000;
pub const MAX_CHALLENGER_REWARD: i128 = 100000_0000000;

pub const FORCE_RELAY_TIMEOUT: u64 = 7200;
pub const FORCE_RELAY_BONUS_BPS: u32 = 2000;

pub const CLAIM_WINDOW_LEDGERS: u32 = 60;  // 5 minutes
pub const CLAIM_FAILURE_PENALTY_BPS: u32 = 1000;  // 10% bond

pub const UPGRADE_TIMELOCK: u32 = 7 * 24 * 60 * 60 / 5;
```

### 17.4 Storage Parameters

```rust
pub const REPLAY_TTL_LEDGERS: u32 = 90 * 24 * 60 * 60 / 5;
pub const VALIDATOR_TTL_LEDGERS: u32 = 90 * 24 * 60 * 60 / 5;
pub const CHECKPOINT_TTL_LEDGERS: u32 = 90 * 24 * 60 * 60 / 5;
pub const MIN_TTL_THRESHOLD: u32 = 15 * 24 * 60 * 60 / 5;

pub const NONCE_WINDOW_SIZE: u64 = 2048;
pub const MAX_NONCE_GAP: u64 = 8192;
pub const KEEP_CHECKPOINTS: u32 = 100;
```

---

## 18. Implementation Guide

### 18.1 Development Roadmap

```
Phase 1: Core Infrastructure (Weeks 1-4)
Phase 2: Integration (Weeks 5-8)
Phase 3: Security (Weeks 9-12)
Phase 4: Launch (Weeks 13-16)
```

### 18.2 Testing Strategy

- Unit tests (>90% coverage)
- Integration tests
- Fuzzing (nonce handling, signatures)
- Property-based tests (token conservation)

### 18.3 Deployment Checklist

```markdown
## Pre-deployment
- [ ] All tests passing
- [ ] Audit findings addressed
- [ ] Contracts verified
- [ ] Admin keys secured

## Deployment
- [ ] Deploy contracts
- [ ] Initialize with whitelisted ERC-20 stablecoins only (USDC, USDT, DAI) and deploy corresponding Soroban wrapped token contracts (wUSDC, wUSDT, wDAI)
- [ ] Configure parameters
- [ ] Initialize validator set
- [ ] Verify security formula: total_stake >= daily_cap * 1.5

## Post-deployment
- [ ] Smoke test with small transfer
- [ ] Verify monitoring alerts
- [ ] Confirm pause mechanism
```

---

## 19. Appendices

### Appendix A: Message Encoding Examples

**EIP-712 Digest Calculation:**
```
DOMAIN_SEPARATOR = keccak256(
    abi.encode(
        keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)"),
        keccak256("StellarEthBridge"),
        keccak256("1"),
        1,  // chainId
        0x...  // contract address
    )
)

STRUCT_HASH = keccak256(abi.encode(TRANSFER_TYPEHASH, ...fields...))

DIGEST = keccak256(0x1901 || DOMAIN_SEPARATOR || STRUCT_HASH)

Validators sign: DIGEST (no personal_sign prefix!)
```

### Appendix B: Proof Format Specifications

**Only two fraud proof types:**

1. **BlockOrphaned** (governance-style, not trustless):
   - 2/3+ validator attestations that Beacon API showed different canonical root
   - Suitable for Tier 1/2 soft slashing
   - NOT a cryptographic proof
   
2. **ReceiptMismatch** (cryptographic with validator linking):
   - Requires: finalized_checkpoint, execution_block_hash, execution_block_header, receipt_rlp, merkle_proof, block_link_attestations
   - Verification order:
     1. Beacon checkpoint finalized
     2. 2/3+ validators attest beacon → execution mapping
     3. Header hash matches execution_block_hash
     4. Receipt included in receipts_root
     5. Receipt data mismatches signed message

**SignedBlockLink format (for ReceiptMismatch):**
```
SignedBlockLink {
  beacon_block_root: bytes32  // = message.source_block_root
  execution_block_hash: bytes32
  slot: uint64
  validator_eth_address: bytes20  // INFORMATIONAL ONLY - signer derived from signature recovery
  signature: bytes65  // EIP-712 over (beacon_block_root, execution_block_hash, slot)
}
```

**Note:** `validator_eth_address` is for indexing only. Canonical signer = `keccak256(secp256k1_recover(...))[12..32]`.

### Appendix C: API Reference

**Ethereum:**
- lockTokens(token, amount, stellarRecipient, deadline)
- cancelLock(nonce)
- releaseTokens(message: TransferMessage, signatures[]) - verifies full EIP-712 digest with sanity checks

**Soroban:**
- receive_from_eth(proof)
- send_to_eth(sender, eth_recipient, token, amount)
- challenge_transfer(challenger, transfer_id, fraud_proof)
- finalize_pending(transfer_id)
- sweep_finalized() - keeper function for accumulator
- get_transfer_status(transfer_id) - returns Pending/Finalized/Unknown
- verify_finalized_with_proof(...) - **NOT SUPPORTED in v1** (use finalized_cache or external indexer)

### Appendix D: Supported Tokens (v1)

**Ethereum Side (source assets — ERC-20):**

| Token | Ethereum Address | Decimals |
|-------|------------------|----------|
| USDC | 0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48 | 6 |
| USDT | 0xdAC17F958D2ee523a2206206994597C13D831ec7 | 6 |
| DAI | 0x6B175474E89094C44Da98b954EedeAC495271d0F | 18 |

**Stellar Side (bridge-minted wrapped tokens — Soroban contracts):**

| Wrapped Token | Backing Asset | Native Stellar Equivalent | Notes |
|---------------|---------------|---------------------------|-------|
| wUSDC | ERC-20 USDC | Yes — Circle-issued native USDC exists on Stellar | wUSDC ≠ native USDC; different issuer, different risk profile |
| wUSDT | ERC-20 USDT | No — Tether deprecated native Stellar USDT | wUSDT is the only USDT representation on Stellar |
| wDAI | ERC-20 DAI | No — DAI has never existed natively on Stellar | wDAI introduces MakerDAO exposure to Stellar ecosystem |

**Risk note:** Wrapped tokens carry **dual risk**: (1) underlying ERC-20 asset risk (issuer, depeg, blacklisting) and (2) bridge risk (validator security, smart contract bugs). Native Stellar USDC does not carry bridge risk.

**Note:** All addresses MUST be checksummed and validated in CI; spec values are normative for deployment.

**Network ID Mapping (v1.0):**

| Network | ID (u32) | Hex | Notes |
|---------|----------|-----|-------|
| Ethereum Mainnet | 1 | 0x00000001 | Standard EIP-155 chain ID |
| Ethereum Sepolia | 11155111 | 0x00AA36A7 | Testnet |
| Stellar Mainnet | 1398362706 | 0x53544C52 | "STLR" as u32 |
| Stellar Testnet | 1413829460 | 0x54455354 | "TEST" as u32 |

**IMPORTANT:** Network IDs are simple u32 enum values, NOT passphrase hashes. This avoids bytes32 vs u32 type confusion in EIP-712 encoding while maintaining unique identification. The Stellar network passphrase (`"Public Global Stellar Network ; September 2015"`) is used only for Stellar SDK/RPC network selection and Stellar transaction signing — it does not participate in the EIP-712 domain separator or `chainId` fields of bridge messages.

### Appendix E: Formal Invariants Summary

```rust
/// INV-1: Tokens conserved
/// INV-2: Nonces unique per domain
/// INV-3: Finality permanent
/// INV-4: Threshold <= validators
/// INV-5: Challenge window consistent
/// INV-6: Pending TTL >= challenge + grace
/// INV-7: Signatures are EIP-712 (no personal_sign)
/// INV-8: transfer_id = transfer_hash (single definition)
/// INV-9: Nonce ↔ TransferID correspondence (see §7.3)
/// INV-10: Security formula: total_stake >= daily_cap * 1.5
/// INV-11: Amount is u128 in messages, i128 in execution
/// INV-12: sourceChainId and destChainId MUST be validated on both sides
```

---

*End of Technical Specification v1.0*

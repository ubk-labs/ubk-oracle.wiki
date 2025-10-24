# Architecture

This page describes the internal architecture and design decisions of the Oracle contract.

## Price Caching System

The Oracle maintains a `lastValidPrice` mapping that stores:
- Most recent valid price (1e18 precision)
- Timestamp of last update

This enables gas-efficient reads while maintaining data freshness guarantees.

### Cache Update Flow

```
User/Contract calls fetchAndUpdatePrice()
    ↓
Oracle queries price source (Manual/Vault/Chainlink)
    ↓
Validates price (bounds, staleness, rate limits)
    ↓
Updates lastValidPrice mapping
    ↓
Emits LastValidPriceUpdated event
    ↓
Returns fresh price
```

### Cache Read Flow

```
User/Contract calls getPrice()
    ↓
Reads from lastValidPrice mapping
    ↓
Checks staleness against stalePeriod
    ↓
Returns cached price (or reverts if stale)
```

## Multi-Source Price Resolution

The Oracle uses a priority-based resolution system:

### 1. Manual Override (Highest Priority)

Admin-set prices with safety bounds:
- ±10% bounded when recent valid price exists
- Full range within absolute min/max bounds otherwise
- Requires `whenNotPaused` modifier

**Use Cases:**
- Emergency price feeds during Chainlink outages
- Bootstrapping new assets before feeds available
- Temporary mispricing corrections

### 2. ERC4626 Vault Pricing

Derives vault share prices dynamically:

```
vaultPrice = (assetsPerShare × underlyingPrice) / scalingFactor
```

**Features:**
- Recursive resolution (max depth: 5)
- Flexible underlying asset (doesn't need to match `.asset()`)
- Rate bounds for manipulation protection
- Automatic scaling for different decimals

**Flow:**
1. Call `vault.convertToAssets(1 token unit)`
2. Fetch underlying asset price (recursively if needed)
3. Scale and compute final vault price
4. Validate against configured rate bounds

### 3. Chainlink Feeds (Fallback)

Industry-standard oracle integration:
- Normalizes all feeds to 1e18 precision
- Validates feed responses (positive values, recent updates)
- Enforces staleness thresholds
- Falls back to cached prices on feed failure

## ERC4626 Vault Support

### Vault Configuration

Vaults are registered with an underlying asset:

```solidity
oracle.setERC4626Vault(vaultToken, underlyingAsset);
```

**Important:** The underlying asset doesn't need to match `vault.asset()`. This flexibility allows for:
- **Depeg Protection** - Price sUSDe against USDC instead of USDe
- **Alternative Pegs** - Use different reference assets
- **Wrapped Tokens** - Handle complex wrapping scenarios

### Recursion Protection

The Oracle prevents infinite loops in nested vaults:
- **Max Depth:** 5 levels of recursion
- **Tracking:** Uses a `_recursionDepth` parameter
- **Error:** Reverts with `RecursiveResolution` if exceeded

Example nested structure (valid):
```
Vault A → Vault B → Vault C → USDC → Chainlink
  ↓         ↓         ↓         ↓
  Lv1       Lv2       Lv3       Lv4 (base asset)
```

### Vault Rate Bounds

Sanity checks prevent manipulation:

```solidity
oracle.setVaultRateBounds(vault, 0.95e18, 1.05e18);
```

- **Min Rate:** Minimum expected assetsPerShare ratio
- **Max Rate:** Maximum expected assetsPerShare ratio
- **Validation:** Checks on every price fetch
- **Error:** Reverts with `SuspiciousVaultRate` if violated

## Chainlink Integration

### Feed Validation

Before accepting Chainlink data, the Oracle validates:

1. **Contract Existence** - Feed address has code
2. **Decimals Check** - Decimals ≤ 18
3. **Positive Answer** - Price > 0
4. **Recent Update** - `updatedAt` within staleness threshold
5. **Non-Zero Timestamp** - Valid update timestamp

### Normalization

All Chainlink feeds are normalized to 1e18:

```solidity
normalizedPrice = answer × (10 ** (18 - feedDecimals))
```

Examples:
- ETH/USD (8 decimals): `2000_00000000` → `2000e18`
- USDC/USD (8 decimals): `1_00000000` → `1e18`
- WBTC/USD (8 decimals): `45000_00000000` → `45000e18`

### Staleness Enforcement

Two staleness periods:

1. **Primary (`stalePeriod`)** - Default: 3600s (1h)
   - Used for fresh Chainlink data
   - Enforced on new price fetches

2. **Fallback (`fallbackStalePeriod`)** - Default: 7200s (2h)
   - Used when Chainlink fails
   - Extended tolerance for cached prices
   - Emits `OracleFallbackUsed` event

## Fallback Mechanism

When primary sources fail:

```
Chainlink fetch fails
    ↓
Check lastValidPrice exists
    ↓
Check age < fallbackStalePeriod
    ↓
Emit OracleFallbackUsed event
    ↓
Return cached price
    ↓
(OR revert with NoFallbackPrice/StaleFallback)
```

This provides resilience during:
- Chainlink outages
- Network congestion
- Feed pauses

## Gas Optimization

### View vs. State-Changing

- **`getPrice()`** - View function, reads from cache (minimal gas)
- **`fetchAndUpdatePrice()`** - Updates state, pulls fresh data (higher gas)

### Helper Functions

```solidity
// Check freshness without fetching
bool isFresh = oracle.isPriceFresh(token);

// Get age for UI display
uint256 age = oracle.getPriceAge(token);
```

These help UIs/subgraphs make informed decisions about when to call `fetchAndUpdatePrice()`.

## Next Steps

- **[[Usage Guide]]** - Learn how to use the Oracle in your contracts
- **[[Security]]** - Understand safety mechanisms and best practices
- **[[Configuration]]** - View default parameters and configuration options
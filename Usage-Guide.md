# Usage Guide

This guide shows you how to integrate and use the Oracle contract in your DeFi applications.

## Reading Prices

### Basic Price Fetching

```solidity
// Get cached price (reverts if stale)
uint256 price = oracle.getPrice(tokenAddress);

// Example: Calculate USD value
uint256 tokenAmount = 5e18; // 5 tokens
uint256 usdValue = (tokenAmount * price) / 1e18;
```

### Fresh Price Updates

```solidity
// Fetch and update price (pulls fresh on-chain data)
uint256 freshPrice = oracle.fetchAndUpdatePrice(tokenAddress);

// Use in keeper/automation systems
function keeperUpdatePrices(address[] calldata tokens) external {
    for (uint256 i = 0; i < tokens.length; i++) {
        oracle.fetchAndUpdatePrice(tokens[i]);
    }
}
```

### Price Freshness Checks

```solidity
// Check if cached price is still fresh
bool isFresh = oracle.isPriceFresh(tokenAddress);

// Get age of cached price (in seconds)
uint256 age = oracle.getPriceAge(tokenAddress);

// Conditional logic based on freshness
if (!oracle.isPriceFresh(token)) {
    // Update price before using
    price = oracle.fetchAndUpdatePrice(token);
} else {
    // Use cached price
    price = oracle.getPrice(token);
}
```

## Admin Configuration

### Setting Up Chainlink Feeds

```solidity
// Configure Chainlink price feed
oracle.setChainlinkFeed(
    0x1234...ABCD,  // Token address
    0x5678...EF00   // Chainlink feed address
);

// Example: ETH/USD feed
oracle.setChainlinkFeed(
    WETH_ADDRESS,
    0x5f4eC3Df9cbd43714FE2740f5E3616155c5b8419  // ETH/USD on Mainnet
);
```

**Finding Chainlink Feeds:**
- Visit [[Chainlink Data Feeds](https://data.chain.link/)](https://data.chain.link/)
- Select your network and asset pair
- Copy the feed contract address

### Registering ERC4626 Vaults

```solidity
// Register a vault with its underlying asset
oracle.setERC4626Vault(
    VAULT_TOKEN_ADDRESS,
    UNDERLYING_ASSET_ADDRESS
);

// Example: Price stETH vault against ETH
oracle.setERC4626Vault(
    stETH_VAULT_ADDRESS,
    WETH_ADDRESS
);

// Example: Depeg protection - price sUSDe vault against USDC
oracle.setERC4626Vault(
    sUSDe_VAULT_ADDRESS,
    USDC_ADDRESS  // Not USDe! Protects against USDe depeg
);
```

### Configuring Vault Rate Bounds

```solidity
// Set minimum and maximum exchange rates for vault
oracle.setVaultRateBounds(
    VAULT_ADDRESS,
    0.95e18,  // Min rate: 0.95x (5% below peg)
    1.05e18   // Max rate: 1.05x (5% above peg)
);

// Example: Tight bounds for stablecoin vaults
oracle.setVaultRateBounds(
    USDC_VAULT,
    0.98e18,  // 2% tolerance
    1.02e18
);

// Example: Wider bounds for volatile assets
oracle.setVaultRateBounds(
    ETH_VAULT,
    0.90e18,  // 10% tolerance
    1.10e18
);
```

**Use Cases:**
- Prevent flash loan attacks
- Detect unusual vault behavior
- Protect against manipulation

### Setting Manual Prices

```solidity
// Set manual price override
oracle.setManualPrice(
    TOKEN_ADDRESS,
    2000e18  // Price in 1e18 format
);
```

**Safety Bounds:**
- If recent valid price exists (< stalePeriod): ±10% bound enforced
- If no recent price: Full range within absolute min/max bounds

**When to Use:**
- Emergency Chainlink outages
- Bootstrapping new assets
- Temporary corrections

### Configuring Staleness Periods

```solidity
// Set primary staleness period (default: 3600s = 1 hour)
oracle.setStalePeriod(3600);

// Set fallback staleness period (default: 7200s = 2 hours)
oracle.setFallbackStalePeriod(7200);

// Example: Tighter staleness for high-frequency trading
oracle.setStalePeriod(600);  // 10 minutes
oracle.setFallbackStalePeriod(1800);  // 30 minutes

// Example: Relaxed staleness for stable assets
oracle.setStalePeriod(7200);  // 2 hours
oracle.setFallbackStalePeriod(14400);  // 4 hours
```

### Emergency Controls

```solidity
// Pause oracle (emergency mode)
oracle.setOracleMode(OracleMode.PAUSED);

// Resume normal operation
oracle.setOracleMode(OracleMode.NORMAL);
```

**Paused Mode:**
- All price updates blocked
- `getPrice()` still works (cached prices)
- `fetchAndUpdatePrice()` reverts
- Manual price sets blocked

## Integration Patterns

### Pattern 1: Always Fresh Prices

For critical operations like liquidations:

```solidity
function liquidate(address user, address asset) external {
    // Always get fresh price for liquidations
    uint256 assetPrice = oracle.fetchAndUpdatePrice(asset);
    
    // Calculate liquidation...
}
```

### Pattern 2: Cached Prices with Staleness Check

For frequent reads:

```solidity
function calculateCollateralRatio(address user) external view returns (uint256) {
    require(oracle.isPriceFresh(collateralAsset), "Stale price");
    
    uint256 collateralPrice = oracle.getPrice(collateralAsset);
    // Calculate ratio...
}
```

### Pattern 3: Keeper System

For background price updates:

```solidity
// Keeper bot calls this periodically
function updatePrices() external onlyKeeper {
    address[] memory tokens = getTrackedTokens();
    
    for (uint256 i = 0; i < tokens.length; i++) {
        if (!oracle.isPriceFresh(tokens[i])) {
            oracle.fetchAndUpdatePrice(tokens[i]);
        }
    }
}
```

### Pattern 4: Conditional Fresh Fetch

For flexible scenarios:

```solidity
function processTransaction(address token, uint256 amount) external {
    uint256 price;
    
    if (oracle.isPriceFresh(token)) {
        // Use cached if fresh enough
        price = oracle.getPrice(token);
    } else {
        // Update if stale
        price = oracle.fetchAndUpdatePrice(token);
    }
    
    // Continue processing...
}
```

## Best Practices

### 1. Choose the Right Function

- Use `getPrice()` for frequent reads (saves gas)
- Use `fetchAndUpdatePrice()` for critical operations
- Use `isPriceFresh()` to decide which to use

### 2. Handle Reverts

```solidity
try oracle.getPrice(token) returns (uint256 price) {
    // Use price
} catch {
    // Handle stale/missing price
    price = oracle.fetchAndUpdatePrice(token);
}
```

### 3. Configure Appropriate Staleness

- High-frequency trading: Shorter periods (10-30 min)
- Lending protocols: Medium periods (1-2 hours)
- Governance/Vaults: Longer periods (4-8 hours)

### 4. Set Reasonable Vault Bounds

- Stablecoins: ±2-5%
- Wrapped tokens: ±5-10%
- Yield-bearing: ±10-20%

### 5. Monitor Price Age in UI

```javascript
// Frontend example
const age = await oracle.getPriceAge(tokenAddress);
const isFresh = await oracle.isPriceFresh(tokenAddress);

if (!isFresh) {
    showWarning("Price data is stale, updating...");
    await oracle.fetchAndUpdatePrice(tokenAddress);
}
```

## Common Pitfalls

### ❌ Don't Always Fetch Fresh

```solidity
// BAD: Wastes gas
function getValue() external view returns (uint256) {
    uint256 price = oracle.fetchAndUpdatePrice(token); // Can't use in view!
    return balance * price / 1e18;
}
```

```solidity
// GOOD: Use cached prices
function getValue() external view returns (uint256) {
    uint256 price = oracle.getPrice(token);
    return balance * price / 1e18;
}
```

### ❌ Don't Ignore Staleness

```solidity
// BAD: Could use stale data
function liquidate(address user) external {
    uint256 price = oracle.getPrice(collateral); // Might be stale!
}
```

```solidity
// GOOD: Force fresh data
function liquidate(address user) external {
    uint256 price = oracle.fetchAndUpdatePrice(collateral);
}
```

### ❌ Don't Set Bounds Too Tight

```solidity
// BAD: Will revert during normal volatility
oracle.setVaultRateBounds(wstETH, 0.99e18, 1.01e18);
```

```solidity
// GOOD: Allow reasonable variance
oracle.setVaultRateBounds(wstETH, 0.95e18, 1.10e18);
```

## Next Steps

- **[[Architecture]]** - Understand how the Oracle works internally
- **[[Security]]** - Learn about safety mechanisms
- **[[API Reference]]** - View all events and errors
- **[[Configuration]]** - See default parameters
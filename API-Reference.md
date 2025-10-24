# API Reference

Complete reference for all events and errors emitted by the Oracle contract.

## Events

### LastValidPriceUpdated

Emitted when a price is successfully fetched and cached.

```solidity
event LastValidPriceUpdated(
    address indexed token,
    uint256 price,
    uint256 timestamp
);
```

**Parameters:**
- `token` - Token address whose price was updated
- `price` - New price in 1e18 format
- `timestamp` - Block timestamp of the update

**Emitted by:**
- `fetchAndUpdatePrice()`

**Example:**
```javascript
oracle.on('LastValidPriceUpdated', (token, price, timestamp) => {
    console.log(`${token} price updated to ${price} at ${timestamp}`);
});
```

---

### OracleFallbackUsed

Emitted when the Oracle falls back to a cached price because the primary source failed.

```solidity
event OracleFallbackUsed(
    address indexed token,
    uint256 lastValid,
    uint256 at,
    string reason
);
```

**Parameters:**
- `token` - Token address using fallback
- `lastValid` - Last valid price being used (1e18 format)
- `at` - Block timestamp when fallback was used
- `reason` - Human-readable reason for fallback

**Common Reasons:**
- `"Chainlink feed stale"`
- `"Chainlink feed returned invalid data"`
- `"Chainlink feed reverted"`
- `"SuspiciousVaultRate"`

**Emitted by:**
- `fetchAndUpdatePrice()` when primary source fails

**Example:**
```javascript
oracle.on('OracleFallbackUsed', (token, lastValid, at, reason) => {
    console.warn(`Fallback used for ${token}: ${reason}`);
    console.log(`Using cached price: ${lastValid}`);
});
```

**Monitoring:**
- Alert if same token uses fallback >3 times in 24 hours
- Investigate underlying issue (Chainlink outage, vault issue)

---

### ChainlinkFeedSet

Emitted when a Chainlink price feed is configured for a token.

```solidity
event ChainlinkFeedSet(
    address indexed token,
    address feed
);
```

**Parameters:**
- `token` - Token address
- `feed` - Chainlink aggregator address

**Emitted by:**
- `setChainlinkFeed()`

**Example:**
```javascript
oracle.on('ChainlinkFeedSet', (token, feed) => {
    console.log(`Chainlink feed set: ${token} -> ${feed}`);
});
```

---

### ERC4626Registered

Emitted when an ERC4626 vault is registered with its underlying asset.

```solidity
event ERC4626Registered(
    address indexed vault,
    address underlying
);
```

**Parameters:**
- `vault` - ERC4626 vault token address
- `underlying` - Underlying asset address used for pricing

**Emitted by:**
- `setERC4626Vault()`

**Example:**
```javascript
oracle.on('ERC4626Registered', (vault, underlying) => {
    console.log(`Vault ${vault} registered with underlying ${underlying}`);
});
```

**Note:** `underlying` may differ from `vault.asset()` for depeg protection.

---

### ManualPriceSet

Emitted when an admin sets a manual price override.

```solidity
event ManualPriceSet(
    address indexed token,
    uint256 price
);
```

**Parameters:**
- `token` - Token address
- `price` - Manual price in 1e18 format

**Emitted by:**
- `setManualPrice()`

**Example:**
```javascript
oracle.on('ManualPriceSet', (token, price) => {
    console.warn(`Manual price set for ${token}: ${price}`);
    alert('Manual intervention detected!');
});
```

**Security Note:**
- This event indicates admin intervention
- Monitor for unexpected manual price sets
- Verify prices against external sources

---

### OracleModeChanged

Emitted when the Oracle's operational mode changes.

```solidity
event OracleModeChanged(
    OracleMode oldMode,
    OracleMode newMode
);
```

**Parameters:**
- `oldMode` - Previous mode (enum value)
- `newMode` - New mode (enum value)

**Modes:**
- `OracleMode.NORMAL` (0) - Standard operation
- `OracleMode.PAUSED` (1) - Emergency pause

**Emitted by:**
- `setOracleMode()`

**Example:**
```javascript
oracle.on('OracleModeChanged', (oldMode, newMode) => {
    if (newMode === 1) {
        alert('Oracle paused! Price updates disabled.');
    } else {
        console.log('Oracle resumed normal operation');
    }
});
```

---

### VaultRateBoundsSet

Emitted when rate bounds are configured for an ERC4626 vault.

```solidity
event VaultRateBoundsSet(
    address indexed vault,
    uint256 minRate,
    uint256 maxRate
);
```

**Parameters:**
- `vault` - ERC4626 vault address
- `minRate` - Minimum allowed exchange rate (1e18 format)
- `maxRate` - Maximum allowed exchange rate (1e18 format)

**Emitted by:**
- `setVaultRateBounds()`

**Example:**
```javascript
oracle.on('VaultRateBoundsSet', (vault, minRate, maxRate) => {
    console.log(`${vault} bounds: ${minRate} to ${maxRate}`);
});
```

---

## Errors

### ZeroAddress

Thrown when a zero address is provided where a valid address is required.

```solidity
error ZeroAddress();
```

**Thrown by:**
- `setChainlinkFeed()` if token or feed is zero address
- `setERC4626Vault()` if vault or underlying is zero address
- `getPrice()` / `fetchAndUpdatePrice()` if token is zero address

**Example:**
```solidity
try oracle.getPrice(address(0)) {
    // Won't reach here
} catch (bytes memory reason) {
    // Error: ZeroAddress()
}
```

---

### NoPriceFeed

Thrown when no price source is configured for a token.

```solidity
error NoPriceFeed(address token);
```

**Parameters:**
- `token` - Token address with no configured feed

**Thrown by:**
- `getPrice()` / `fetchAndUpdatePrice()` if no Chainlink feed, vault, or manual price exists

**Example:**
```solidity
// Token has no configured price source
try oracle.getPrice(unknownToken) {
    // Won't reach here
} catch (bytes memory reason) {
    // Error: NoPriceFeed(unknownToken)
}
```

**Resolution:**
- Configure a Chainlink feed: `setChainlinkFeed()`
- Register as ERC4626 vault: `setERC4626Vault()`
- Set manual price: `setManualPrice()`

---

### StalePrice

Thrown when the cached price is too old.

```solidity
error StalePrice(address token, uint256 age);
```

**Parameters:**
- `token` - Token with stale price
- `age` - Age of cached price in seconds

**Thrown by:**
- `getPrice()` when `age > stalePeriod`

**Example:**
```solidity
try oracle.getPrice(token) {
    // Won't reach here if stale
} catch (bytes memory reason) {
    // Error: StalePrice(token, 7200)
    // Price is 7200 seconds old
}
```

**Resolution:**
- Call `fetchAndUpdatePrice()` to get fresh data
- Or handle stale price gracefully in your application

---

### NoFallbackPrice

Thrown when fallback is attempted but no cached price exists.

```solidity
error NoFallbackPrice(address token);
```

**Parameters:**
- `token` - Token with no cached price

**Thrown by:**
- `fetchAndUpdatePrice()` when Chainlink fails and no `lastValidPrice` exists

**Example:**
```solidity
// New token, Chainlink feed is down
try oracle.fetchAndUpdatePrice(newToken) {
    // Won't reach here
} catch (bytes memory reason) {
    // Error: NoFallbackPrice(newToken)
}
```

**Resolution:**
- Wait for Chainlink to recover
- Set manual price as temporary fix

---

### StaleFallback

Thrown when fallback price exists but is too old.

```solidity
error StaleFallback(address token, uint256 age);
```

**Parameters:**
- `token` - Token with stale fallback
- `age` - Age of cached price in seconds

**Thrown by:**
- `fetchAndUpdatePrice()` when Chainlink fails and cached price exceeds `fallbackStalePeriod`

**Example:**
```solidity
// Chainlink down, last valid price 3 hours old, fallback limit 2 hours
try oracle.fetchAndUpdatePrice(token) {
    // Won't reach here
} catch (bytes memory reason) {
    // Error: StaleFallback(token, 10800)
}
```

**Resolution:**
- Increase `fallbackStalePeriod` temporarily
- Set manual price
- Wait for Chainlink recovery

---

### InvalidVaultExchangeRate

Thrown when a vault's `convertToAssets()` returns an invalid value.

```solidity
error InvalidVaultExchangeRate(address vault);
```

**Parameters:**
- `vault` - Vault with invalid exchange rate

**Thrown by:**
- `fetchAndUpdatePrice()` during vault pricing if `convertToAssets()` returns 0 or reverts

**Example:**
```solidity
// Vault returns 0 for convertToAssets()
try oracle.fetchAndUpdatePrice(vaultToken) {
    // Won't reach here
} catch (bytes memory reason) {
    // Error: InvalidVaultExchangeRate(vaultToken)
}
```

**Resolution:**
- Check vault contract for issues
- Vault may be paused or broken
- Consider emergency manual price

---

### SuspiciousVaultRate

Thrown when a vault's exchange rate is outside configured bounds.

```solidity
error SuspiciousVaultRate(
    address vault,
    uint256 rate,
    uint256 minRate,
    uint256 maxRate
);
```

**Parameters:**
- `vault` - Vault address
- `rate` - Actual exchange rate observed
- `minRate` - Configured minimum rate
- `maxRate` - Configured maximum rate

**Thrown by:**
- `fetchAndUpdatePrice()` during vault pricing if rate violates bounds

**Example:**
```solidity
// Vault rate: 1.15e18, bounds: 0.95e18 to 1.05e18
try oracle.fetchAndUpdatePrice(vaultToken) {
    // Won't reach here
} catch (bytes memory reason) {
    // Error: SuspiciousVaultRate(vault, 1.15e18, 0.95e18, 1.05e18)
}
```

**Resolution:**
- Investigate vault for manipulation or issues
- Update bounds if rate change is legitimate
- Falls back to cached price if available

---

### RecursiveResolution

Thrown when nested vault resolution exceeds maximum depth.

```solidity
error RecursiveResolution(address token);
```

**Parameters:**
- `token` - Token that caused excessive recursion

**Thrown by:**
- `fetchAndUpdatePrice()` / `getPrice()` when vault nesting depth > 5

**Example:**
```solidity
// Vault A → Vault B → Vault C → Vault D → Vault E → Vault F (depth 6)
try oracle.getPrice(vaultA) {
    // Won't reach here
} catch (bytes memory reason) {
    // Error: RecursiveResolution(vaultA)
}
```

**Resolution:**
- Restructure vault dependencies
- Maximum allowed depth is 5 levels

---

### OraclePaused

Thrown when attempting restricted operations while Oracle is paused.

```solidity
error OraclePaused();
```

**Thrown by:**
- `fetchAndUpdatePrice()` when mode is `PAUSED`
- `setManualPrice()` when mode is `PAUSED`

**Example:**
```solidity
// Oracle is in PAUSED mode
try oracle.fetchAndUpdatePrice(token) {
    // Won't reach here
} catch (bytes memory reason) {
    // Error: OraclePaused()
}
```

**Resolution:**
- Wait for Oracle to be unpaused
- Use `getPrice()` to read cached prices (still works)
- Contact admin for unpause timeline

---

## View Functions

### getPrice

Returns the cached price for a token.

```solidity
function getPrice(address token) 
    external 
    view 
    returns (uint256 price);
```

**Parameters:**
- `token` - Token address

**Returns:**
- `price` - Price in 1e18 format

**Reverts:**
- `ZeroAddress` if token is zero address
- `NoPriceFeed` if no price source configured
- `StalePrice` if cached price too old

**Gas:** ~2,500 (cold) / ~200 (warm)

---

### fetchAndUpdatePrice

Fetches fresh price from source and updates cache.

```solidity
function fetchAndUpdatePrice(address token) 
    external 
    returns (uint256 price);
```

**Parameters:**
- `token` - Token address

**Returns:**
- `price` - Fresh price in 1e18 format

**Reverts:**
- `ZeroAddress` if token is zero address
- `NoPriceFeed` if no price source configured
- `OraclePaused` if Oracle is paused
- Various vault/feed errors (see Errors section)

**Gas:** ~50,000-80,000 depending on source

**Events:**
- `LastValidPriceUpdated` on success
- `OracleFallbackUsed` if fallback used

---

### isPriceFresh

Checks if cached price is within staleness period.

```solidity
function isPriceFresh(address token) 
    external 
    view 
    returns (bool);
```

**Parameters:**
- `token` - Token address

**Returns:**
- `true` if price age ≤ stalePeriod
- `false` otherwise

**Gas:** ~2,500 (cold) / ~200 (warm)

---

### getPriceAge

Returns age of cached price in seconds.

```solidity
function getPriceAge(address token) 
    external 
    view 
    returns (uint256 age);
```

**Parameters:**
- `token` - Token address

**Returns:**
- `age` - Seconds since last price update

**Gas:** ~2,500 (cold) / ~200 (warm)

---

## Admin Functions

All admin functions require `onlyOwner` modifier.

### setChainlinkFeed

```solidity
function setChainlinkFeed(address token, address feed) 
    external 
    onlyOwner;
```

### setERC4626Vault

```solidity
function setERC4626Vault(address vault, address underlying) 
    external 
    onlyOwner;
```

### setVaultRateBounds

```solidity
function setVaultRateBounds(
    address vault,
    uint256 minRate,
    uint256 maxRate
) external onlyOwner;
```

### setManualPrice

```solidity
function setManualPrice(address token, uint256 price) 
    external 
    onlyOwner 
    whenNotPaused;
```

### setStalePeriod

```solidity
function setStalePeriod(uint256 period) 
    external 
    onlyOwner;
```

### setFallbackStalePeriod

```sol
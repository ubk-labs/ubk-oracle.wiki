# UBKOracle Contract

Welcome to the UBKOracle contract documentation. This is a robust, production-grade price oracle system for decentralized financial applications.

## Overview

The UBKOracle contract provides normalized 1e18-precision prices for all supported assets through a flexible, multi-source architecture with comprehensive safety mechanisms.

## Key Features

- **Multi-Source Price Resolution** - Prioritized system: Manual Override → ERC4626 Vaults → Chainlink Feeds
- **Safety Mechanisms** - Recursion guards, staleness enforcement, rate bounds, circuit breakers
- **Gas-Efficient Design** - Cached price reads with on-demand fresh data fetching
- **Flexible Vault Pricing** - Support for ERC4626 vaults with recursive underlying resolution
- **Emergency Controls** - Pausable mode and fallback mechanisms

## Quick Start
```solidity
// Init oracle contract.
UBKOracle oracle = new UBKOracle(_admin); 

// For any asset, you need to do the same steps.
// Define feeds, 4626 mappings etc.

// Define the stale periods for the asset using setStalePeriod(tokenAddr,threshold). Will revert otherwise.
oracle.setStalePeriod(tokenAddress, 2 hour);

// Fetch fresh price and update cache. Should ideally be keeper driven.
uint256 freshPrice = oracle.fetchAndUpdatePrice(tokenAddress);

// Get cached price (reverts if stale)
uint256 price = oracle.getPrice(tokenAddress);

// Check price freshness
bool isFresh = oracle.isPriceFresh(tokenAddress);
```

## Documentation

- **[[Architecture]]** - System design, caching, and price resolution
- **[[Usage Guide]]** - How to read prices and configure the oracle
- **[[Configuration]]** - Constants, parameters, and default values
- **[[Security]]** - Safety features and security considerations
- **[[API Reference]]** - Events and error codes

## Price Resolution Priority

1. **Manual Override** - Admin-set prices with ±10% bounds from last valid price
2. **ERC4626 Vault Pricing** - Derives vault share prices via `convertToAssets()` × underlying asset price
3. **Chainlink Feeds** - Industry-standard oracle feeds normalized to 1e18 precision

## License

MIT

## Dependencies

- OpenZeppelin Contracts (Ownable, IERC4626, IERC20Metadata)
- Chainlink Contracts (AggregatorV3Interface)
- Solidity ^0.8.20

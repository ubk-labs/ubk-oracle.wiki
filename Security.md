<html><head></head><body><h1>Security</h1>
<p>This page documents the Oracle's security features, threat models, and best practices for secure operation.</p>
<h2>Overview</h2>
<p>The Oracle implements defense-in-depth with multiple layers of protection:</p>
<ol>
<li><strong>Input Validation</strong> - All data validated before use</li>
<li><strong>Rate Bounds</strong> - Sanity checks on vault exchange rates</li>
<li><strong>Staleness Enforcement</strong> - Time-based freshness guarantees</li>
<li><strong>Recursion Protection</strong> - Prevents infinite loops</li>
<li><strong>Manual Price Limits</strong> - Bounds on governance overrides</li>
<li><strong>Circuit Breakers</strong> - Emergency pause mechanism</li>
<li><strong>Fallback System</strong> - Graceful degradation</li>
</ol>
<h2>Threat Models</h2>
<h3>1. Flash Loan Attacks</h3>
<p><strong>Attack Vector:</strong>
Attacker manipulates vault exchange rate via flash loan to affect oracle price.</p>
<p><strong>Protection:</strong></p>
<pre><code class="language-solidity">// Vault rate bounds prevent extreme values
oracle.setVaultRateBounds(
    vault,
    0.95e18,  // Min: 95% of expected
    1.05e18   // Max: 105% of expected
);
</code></pre>
<p><strong>How It Works:</strong></p>
<ul>
<li>Oracle calls <code>vault.convertToAssets()</code></li>
<li>Computes ratio against expected range</li>
<li>Reverts with <code>SuspiciousVaultRate</code> if outside bounds</li>
<li>Attacker cannot profit from manipulation</li>
</ul>
<p><strong>Best Practices:</strong></p>
<ul>
<li>Set tight bounds for stablecoin vaults (±2-5%)</li>
<li>Wider bounds for volatile assets (±10-20%)</li>
<li>Monitor for <code>SuspiciousVaultRate</code> errors</li>
<li>Review bounds during high volatility periods</li>
</ul>
<h3>2. Chainlink Oracle Manipulation</h3>
<p><strong>Attack Vector:</strong>
Attacker attempts to manipulate Chainlink feed or exploit feed downtime.</p>
<p><strong>Protection:</strong></p>
<p><strong>Staleness Checks:</strong></p>
<pre><code class="language-solidity">// Only accept recent updates
require(block.timestamp - updatedAt &lt;= stalePeriod, "Stale feed");
</code></pre>
<p><strong>Validation:</strong></p>
<pre><code class="language-solidity">// Verify feed contract exists and is valid
require(feedAddress.code.length &gt; 0, "Invalid feed");
require(decimals &lt;= 18, "Invalid decimals");
require(answer &gt; 0, "Invalid answer");
</code></pre>
<p><strong>Fallback Mechanism:</strong></p>
<ul>
<li>If Chainlink fails, uses last valid cached price</li>
<li>Extended staleness tolerance (<code>fallbackStalePeriod</code>)</li>
<li>Emits <code>OracleFallbackUsed</code> event for transparency</li>
</ul>
<p><strong>Best Practices:</strong></p>
<ul>
<li>Use official Chainlink feeds only</li>
<li>Monitor <code>OracleFallbackUsed</code> events</li>
<li>Have manual price procedures ready</li>
<li>Subscribe to Chainlink status updates</li>
</ul>
<h3>3. Governance Attacks</h3>
<p><strong>Attack Vector:</strong>
Malicious or compromised governance sets incorrect manual prices.</p>
<p><strong>Protection:</strong></p>
<p><strong>±10% Bounds:</strong></p>
<pre><code class="language-solidity">if (lastValidPrice exists &amp;&amp; age &lt; stalePeriod) {
    require(
        newPrice &gt;= lastValidPrice * 0.9 &amp;&amp;
        newPrice &lt;= lastValidPrice * 1.1,
        "Price change too large"
    );
}
</code></pre>
<p><strong>Pause Protection:</strong></p>
<pre><code class="language-solidity">function setManualPrice(address token, uint256 price) 
    external 
    onlyOwner 
    whenNotPaused 
{
    // Implementation
}
</code></pre>
<p><strong>Best Practices:</strong></p>
<ul>
<li>Use multi-sig for owner account</li>
<li>Implement timelock for governance actions</li>
<li>Monitor <code>ManualPriceSet</code> events</li>
<li>Have emergency response procedures</li>
</ul>
<h3>4. Recursion/Reentrancy Attacks</h3>
<p><strong>Attack Vector:</strong>
Malicious vault creates circular dependencies or reentrancy vulnerabilities.</p>
<p><strong>Protection:</strong></p>
<p><strong>Max Recursion Depth:</strong></p>
<pre><code class="language-solidity">function _resolvePrice(address token, uint256 _recursionDepth) internal {
    require(_recursionDepth &lt; 5, "RecursiveResolution");
    // Continue resolution
}
</code></pre>
<p><strong>Recursion Tracking:</strong></p>
<ul>
<li>Each nested vault call increments depth counter</li>
<li>Prevents infinite loops</li>
<li>Limits computational complexity</li>
</ul>
<p><strong>Best Practices:</strong></p>
<ul>
<li>Audit vault contracts before registration</li>
<li>Test vault pricing with multiple nested levels</li>
<li>Monitor gas costs for vault price fetches</li>
</ul>
<h3>5. Precision Loss / Rounding Attacks</h3>
<p><strong>Attack Vector:</strong>
Attacker exploits rounding errors in price calculations.</p>
<p><strong>Protection:</strong></p>
<p><strong>High Precision:</strong></p>
<ul>
<li>All prices normalized to 1e18 (18 decimals)</li>
<li>Maintains precision through calculations</li>
<li>Scales appropriately for different token decimals</li>
</ul>
<p><strong>Example:</strong></p>
<pre><code class="language-solidity">// Vault pricing maintains precision
vaultPrice = (assetsPerShare * underlyingPrice) / scalingFactor;
</code></pre>
<p><strong>Best Practices:</strong></p>
<ul>
<li>Always use 1e18 precision in calculations</li>
<li>Be careful with division order (multiply first)</li>
<li>Test edge cases with small amounts</li>
</ul>
<h3>6. Depeg Scenarios</h3>
<p><strong>Attack Vector:</strong>
Underlying asset depegs, causing cascading failures.</p>
<p><strong>Protection:</strong></p>
<p><strong>Flexible Underlying Assets:</strong></p>
<pre><code class="language-solidity">// Price sUSDe against USDC instead of USDe
oracle.setERC4626Vault(sUSDe, USDC);  // Not USDe!
</code></pre>
<p><strong>How It Works:</strong></p>
<ul>
<li>Vault's <code>.asset()</code> can differ from Oracle's underlying</li>
<li>Protects against depeg of vault's native asset</li>
<li>Allows alternative peg references</li>
</ul>
<p><strong>Best Practices:</strong></p>
<ul>
<li>Use stable reference assets for stablecoin vaults</li>
<li>Monitor peg status of all underlying assets</li>
<li>Have contingency plans for major depegs</li>
</ul>
<h3>7. Time-Based Attacks</h3>
<p><strong>Attack Vector:</strong>
Attacker exploits timestamp manipulation or stale prices.</p>
<p><strong>Protection:</strong></p>
<p><strong>Dual Staleness Periods:</strong></p>
<pre><code class="language-solidity">stalePeriod = 3600s;         // Primary freshness
fallbackStalePeriod = 7200s;  // Extended tolerance
</code></pre>
<p><strong>Timestamp Validation:</strong></p>
<pre><code class="language-solidity">require(updatedAt &gt; 0, "Invalid timestamp");
require(block.timestamp &gt;= updatedAt, "Future timestamp");
</code></pre>
<p><strong>Best Practices:</strong></p>
<ul>
<li>Set staleness periods based on asset volatility</li>
<li>Use <code>fetchAndUpdatePrice()</code> for critical operations</li>
<li>Monitor price age in UI/monitoring systems</li>
</ul>
<h2>Chainlink Feed Validation</h2>
<h3>Pre-Registration Checks</h3>
<p>Before setting a Chainlink feed, verify:</p>
<pre><code class="language-solidity">// 1. Feed address is valid contract
require(feedAddress.code.length &gt; 0, "No contract");

// 2. Decimals are supported
uint8 decimals = feed.decimals();
require(decimals &lt;= 18, "Decimals too high");

// 3. Feed is operational
(, int256 answer,, uint256 updatedAt,) = feed.latestRoundData();
require(answer &gt; 0, "Invalid answer");
require(updatedAt &gt; 0, "No data");
</code></pre>
<h3>Runtime Validation</h3>
<p>On every price fetch:</p>
<ol>
<li><strong>Positive Answer</strong> - <code>answer &gt; 0</code></li>
<li><strong>Recent Update</strong> - <code>block.timestamp - updatedAt &lt;= stalePeriod</code></li>
<li><strong>Valid Timestamp</strong> - <code>updatedAt &gt; 0</code></li>
</ol>
<p>If any check fails → fallback to cached price (if within <code>fallbackStalePeriod</code>)</p>
<h3>Recommended Chainlink Feeds</h3>
<p><strong>Ethereum Mainnet:</strong></p>
<ul>
<li>ETH/USD: <code>0x5f4eC3Df9cbd43714FE2740f5E3616155c5b8419</code></li>
<li>BTC/USD: <code>0xF4030086522a5bEEa4988F8cA5B36dbC97BeE88c</code></li>
<li>USDC/USD: <code>0x8fFfFfd4AfB6115b954Bd326cbe7B4BA576818f6</code></li>
</ul>
<p>Always verify current feeds at <a href="https://data.chain.link/">data.chain.link</a></p>
<h2>Vault Rate Protection</h2>
<h3>Setting Appropriate Bounds</h3>
<p><strong>Formula for Bounds:</strong></p>
<pre><code>Expected Rate = Current convertToAssets(1 token unit)
Min Rate = Expected Rate * (1 - tolerance)
Max Rate = Expected Rate * (1 + tolerance)
</code></pre>
<p><strong>Examples:</strong></p>
<p><strong>Stablecoin Vault (Low Volatility):</strong></p>
<pre><code class="language-solidity">// Expected: 1.0, Tolerance: 2%
oracle.setVaultRateBounds(usdcVault, 0.98e18, 1.02e18);
</code></pre>
<p><strong>Staked ETH Vault (Moderate Growth):</strong></p>
<pre><code class="language-solidity">// Expected: 1.05, Tolerance: 5%
oracle.setVaultRateBounds(stETHVault, 0.9975e18, 1.1025e18);
</code></pre>
<p><strong>Yield-Bearing Vault (High Growth):</strong></p>
<pre><code class="language-solidity">// Expected: 1.2, Tolerance: 15%
oracle.setVaultRateBounds(yieldVault, 1.02e18, 1.38e18);
</code></pre>
<h3>Monitoring Vault Rates</h3>
<p>Track <code>SuspiciousVaultRate</code> errors:</p>
<pre><code class="language-javascript">// Monitor for bound violations
oracle.on('OracleFallbackUsed', (token, lastValid, timestamp, reason) =&gt; {
    if (reason.includes('SuspiciousVaultRate')) {
        alert(`Vault ${token} rate outside bounds!`);
    }
});
</code></pre>
<h3>Updating Bounds</h3>
<p>Review and update bounds:</p>
<ul>
<li><strong>Monthly</strong> for yield-bearing vaults</li>
<li><strong>Quarterly</strong> for staked asset vaults</li>
<li><strong>After major events</strong> (upgrades, market crashes)</li>
</ul>
<h2>Manual Price Safeguards</h2>
<h3>When Manual Prices Are Bounded</h3>
<p><strong>Scenario 1: Recent Valid Price Exists</strong></p>
<pre><code class="language-solidity">// Last valid: 2000e18, age: 30 minutes
// Allowed range: 1800e18 to 2200e18 (±10%)

oracle.setManualPrice(token, 2100e18); // ✓ Within bounds
oracle.setManualPrice(token, 2500e18); // ✗ Reverts
</code></pre>
<p><strong>Scenario 2: No Recent Valid Price</strong></p>
<pre><code class="language-solidity">// Last valid: stale (&gt; stalePeriod)
// Full range allowed (within absolute min/max)

oracle.setManualPrice(token, 2500e18); // ✓ Allowed
</code></pre>
<h3>Manual Price Best Practices</h3>
<ol>
<li><strong>Document Rationale</strong> - Log why manual price was set</li>
<li><strong>Time Limit</strong> - Plan to remove manual override quickly</li>
<li><strong>Cross-Verify</strong> - Check multiple price sources</li>
<li><strong>Monitor Impact</strong> - Watch for downstream effects</li>
<li><strong>Communication</strong> - Announce manual overrides to users</li>
</ol>
<h3>Example Emergency Procedure</h3>
<pre><code class="language-solidity">// 1. Detect Chainlink outage
if (oracle.getPriceAge(token) &gt; stalePeriod) {
    
    // 2. Verify price from multiple sources
    uint256 binancePrice = getFromBinance(token);
    uint256 coinbasePrice = getFromCoinbase(token);
    uint256 avgPrice = (binancePrice + coinbasePrice) / 2;
    
    // 3. Set manual price (will be bounded ±10%)
    oracle.setManualPrice(token, avgPrice);
    
    // 4. Announce to community
    emit EmergencyManualPriceSet(token, avgPrice, reason);
    
    // 5. Monitor Chainlink recovery
    // 6. Remove manual override when Chainlink recovers
}
</code></pre>
<h2>Circuit Breaker (Pause Mode)</h2>
<h3>When to Pause</h3>
<p>Pause the Oracle when:</p>
<ul>
<li><strong>Critical vulnerability discovered</strong></li>
<li><strong>Multiple price feeds failing</strong></li>
<li><strong>Suspected manipulation attack</strong></li>
<li><strong>Contract upgrade pending</strong></li>
<li><strong>Extreme market conditions</strong></li>
</ul>
<h3>Effects of Pausing</h3>

Function | Paused Mode
-- | --
getPrice() | ✓ Works (cached prices)
fetchAndUpdatePrice() | ✗ Reverts
setManualPrice() | ✗ Reverts
Configuration functions | ✓ Works (owner only)


<h3>Pause/Unpause Procedure</h3>
<pre><code class="language-solidity">// Pause (emergency)
oracle.setOracleMode(OracleMode.PAUSED);

// Verify pause
OracleMode mode = oracle.mode();
require(mode == OracleMode.PAUSED, "Pause failed");

// ... investigate and fix issue ...

// Resume operations
oracle.setOracleMode(OracleMode.NORMAL);
</code></pre>
<h3>Communication During Pause</h3>
<ol>
<li><strong>Immediate announcement</strong> - Discord/Twitter/Status page</li>
<li><strong>Explain reason</strong> - What went wrong</li>
<li><strong>Expected timeline</strong> - When will it resume</li>
<li><strong>User impact</strong> - What functionality is affected</li>
<li><strong>Resolution update</strong> - What was fixed</li>
</ol>
<h2>Fallback Mechanism Security</h2>
<h3>Fallback Trigger Conditions</h3>
<p>Fallback is used when:</p>
<ol>
<li>Chainlink feed reverts</li>
<li>Chainlink answer is invalid (≤ 0)</li>
<li>Chainlink timestamp is invalid</li>
<li>Chainlink data is stale (&gt; stalePeriod)</li>
</ol>
<h3>Fallback Validation</h3>
<pre><code class="language-solidity">// Must have cached price
require(lastValidPrice[token].price &gt; 0, "NoFallbackPrice");

// Must be within extended tolerance
uint256 age = block.timestamp - lastValidPrice[token].timestamp;
require(age &lt;= fallbackStalePeriod, "StaleFallback");
</code></pre>
<h3>Fallback Monitoring</h3>
<p>Monitor <code>OracleFallbackUsed</code> events:</p>
<pre><code class="language-javascript">oracle.on('OracleFallbackUsed', (token, lastValid, timestamp, reason) =&gt; {
    console.log(`Fallback used for ${token}`);
    console.log(`Reason: ${reason}`);
    console.log(`Last valid price: ${lastValid}`);
    console.log(`Age: ${Date.now()/1000 - timestamp}s`);
    
    // Alert if fallback used too frequently
    if (fallbackCount[token] &gt; 3) {
        alert(`${token} using fallback frequently!`);
    }
});
</code></pre>
<h3>Fallback Best Practices</h3>
<ul>
<li><strong>Monitor frequency</strong> - Frequent fallbacks indicate problems</li>
<li><strong>Extended staleness</strong> - Set <code>fallbackStalePeriod</code> to 2x <code>stalePeriod</code></li>
<li><strong>Investigate causes</strong> - Why are feeds failing?</li>
<li><strong>Manual intervention</strong> - May need manual price if prolonged</li>
</ul>
<h2>Access Control Security</h2>
<h3>Owner Security</h3>
<p>The owner account can:</p>
<ul>
<li>Set Chainlink feeds</li>
<li>Register vaults</li>
<li>Set manual prices</li>
<li>Configure staleness periods</li>
<li>Pause the Oracle</li>
</ul>
<p><strong>Recommended Setup:</strong></p>
<pre><code class="language-solidity">// Use multi-sig wallet (e.g., Gnosis Safe)
// Require 3-of-5 or 4-of-7 signatures
// Include timelock for critical operations

Timelock (24-48 hours)
    ↓
Gnosis Safe (multi-sig)
    ↓
Oracle Contract (owner)
</code></pre>
<h3>Key Management</h3>
<ol>
<li><strong>Multi-sig Required</strong> - Never use EOA as owner</li>
<li><strong>Hardware Signers</strong> - Use hardware wallets for signers</li>
<li><strong>Geographical Distribution</strong> - Signers in different locations</li>
<li><strong>Backup Plan</strong> - Emergency recovery procedures</li>
<li><strong>Regular Rotation</strong> - Change signers periodically</li>
</ol>
<h3>Monitoring Owner Actions</h3>
<p>Track all owner function calls:</p>
<pre><code class="language-javascript">// Monitor critical events
oracle.on('ChainlinkFeedSet', (token, feed) =&gt; {
    log(`New Chainlink feed: ${token} -&gt; ${feed}`);
});

oracle.on('ManualPriceSet', (token, price) =&gt; {
    alert(`Manual price set: ${token} = ${price}`);
});

oracle.on('OracleModeChanged', (oldMode, newMode) =&gt; {
    alert(`Oracle mode changed: ${oldMode} -&gt; ${newMode}`);
});
</code></pre>
<h2>Audit Recommendations</h2>
<h3>Pre-Deployment Checklist</h3>
<ul>
<li>[ ] Professional security audit completed</li>
<li>[ ] All dependencies reviewed and audited</li>
<li>[ ] Fuzzing tests performed</li>
<li>[ ] Formal verification (if applicable)</li>
<li>[ ] Testnet deployment and testing</li>
<li>[ ] Bug bounty program established</li>
<li>[ ] Emergency response plan documented</li>
<li>[ ] Monitoring systems configured</li>
</ul>
<h3>Ongoing Security</h3>
<ul>
<li>[ ] Regular security reviews (quarterly)</li>
<li>[ ] Monitor for new vulnerabilities</li>
<li>[ ] Update dependencies as needed</li>
<li>[ ] Review configuration changes</li>
<li>[ ] Incident response drills</li>
<li>[ ] Community bug reports processed</li>
</ul>
<h2>Incident Response</h2>
<h3>Severity Levels</h3>
<p><strong>Critical (P0):</strong></p>
<ul>
<li>Active exploit in progress</li>
<li>Funds at immediate risk</li>
<li>Response time: &lt; 1 hour</li>
</ul>
<p><strong>High (P1):</strong></p>
<ul>
<li>Vulnerability discovered</li>
<li>Potential for exploitation</li>
<li>Response time: &lt; 24 hours</li>
</ul>
<p><strong>Medium (P2):</strong></p>
<ul>
<li>Configuration issue</li>
<li>No immediate risk</li>
<li>Response time: &lt; 1 week</li>
</ul>
<h3>Response Procedure</h3>
<ol>
<li><strong>Detect</strong> - Monitoring alerts or bug report</li>
<li><strong>Assess</strong> - Determine severity and impact</li>
<li><strong>Contain</strong> - Pause Oracle if needed</li>
<li><strong>Investigate</strong> - Root cause analysis</li>
<li><strong>Fix</strong> - Deploy fix or configuration change</li>
<li><strong>Verify</strong> - Test fix thoroughly</li>
<li><strong>Resume</strong> - Unpause and monitor</li>
<li><strong>Post-Mortem</strong> - Document and learn</li>
</ol>
<h2>Security Contacts</h2>
<p>For security issues:</p>
<ul>
<li><strong>Email:</strong> security@yourproject.com</li>
<li><strong>Bug Bounty:</strong> [Immunefi/HackerOne link]</li>
<li><strong>Encrypted:</strong> PGP key on website</li>
</ul>
<h2>Further Reading</h2>
<ul>
<li><strong>[[Configuration]]</strong> - Security-relevant parameters</li>
<li><strong>[[Usage Guide]]</strong> - Secure integration patterns</li>
<li><strong>[[Architecture]]</strong> - Understanding security design</li>
<li><strong>[[API Reference]]</strong> - Security-related events and errors</li>
</ul></body></html># Security

This page documents the Oracle's security features, threat models, and best practices for secure operation.

## Overview

The Oracle implements defense-in-depth with multiple layers of protection:

1. **Input Validation** - All data validated before use
2. **Rate Bounds** - Sanity checks on vault exchange rates
3. **Staleness Enforcement** - Time-based freshness guarantees
4. **Recursion Protection** - Prevents infinite loops
5. **Manual Price Limits** - Bounds on governance overrides
6. **Circuit Breakers** - Emergency pause mechanism
7. **Fallback System** - Graceful degradation

## Threat Models

### 1. Flash Loan Attacks

**Attack Vector:**
Attacker manipulates vault exchange rate via flash loan to affect oracle price.

**Protection:**

```solidity
// Vault rate bounds prevent extreme values
oracle.setVaultRateBounds(
    vault,
    0.95e18,  // Min: 95% of expected
    1.05e18   // Max: 105% of expected
);
```

**How It Works:**
- Oracle calls `vault.convertToAssets()`
- Computes ratio against expected range
- Reverts with `SuspiciousVaultRate` if outside bounds
- Attacker cannot profit from manipulation

**Best Practices:**
- Set tight bounds for stablecoin vaults (±2-5%)
- Wider bounds for volatile assets (±10-20%)
- Monitor for `SuspiciousVaultRate` errors
- Review bounds during high volatility periods

### 2. Chainlink Oracle Manipulation

**Attack Vector:**
Attacker attempts to manipulate Chainlink feed or exploit feed downtime.

**Protection:**

**Staleness Checks:**
```solidity
// Only accept recent updates
require(block.timestamp - updatedAt <= stalePeriod, "Stale feed");
```

**Validation:**
```solidity
// Verify feed contract exists and is valid
require(feedAddress.code.length > 0, "Invalid feed");
require(decimals <= 18, "Invalid decimals");
require(answer > 0, "Invalid answer");
```

**Fallback Mechanism:**
- If Chainlink fails, uses last valid cached price
- Extended staleness tolerance (`fallbackStalePeriod`)
- Emits `OracleFallbackUsed` event for transparency

**Best Practices:**
- Use official Chainlink feeds only
- Monitor `OracleFallbackUsed` events
- Have manual price procedures ready
- Subscribe to Chainlink status updates

### 3. Governance Attacks

**Attack Vector:**
Malicious or compromised governance sets incorrect manual prices.

**Protection:**

**±10% Bounds:**
```solidity
if (lastValidPrice exists && age < stalePeriod) {
    require(
        newPrice >= lastValidPrice * 0.9 &&
        newPrice <= lastValidPrice * 1.1,
        "Price change too large"
    );
}
```

**Pause Protection:**
```solidity
function setManualPrice(address token, uint256 price) 
    external 
    onlyOwner 
    whenNotPaused 
{
    // Implementation
}
```

**Best Practices:**
- Use multi-sig for owner account
- Implement timelock for governance actions
- Monitor `ManualPriceSet` events
- Have emergency response procedures

### 4. Recursion/Reentrancy Attacks

**Attack Vector:**
Malicious vault creates circular dependencies or reentrancy vulnerabilities.

**Protection:**

**Max Recursion Depth:**
```solidity
function _resolvePrice(address token, uint256 _recursionDepth) internal {
    require(_recursionDepth < 5, "RecursiveResolution");
    // Continue resolution
}
```

**Recursion Tracking:**
- Each nested vault call increments depth counter
- Prevents infinite loops
- Limits computational complexity

**Best Practices:**
- Audit vault contracts before registration
- Test vault pricing with multiple nested levels
- Monitor gas costs for vault price fetches

### 5. Precision Loss / Rounding Attacks

**Attack Vector:**
Attacker exploits rounding errors in price calculations.

**Protection:**

**High Precision:**
- All prices normalized to 1e18 (18 decimals)
- Maintains precision through calculations
- Scales appropriately for different token decimals

**Example:**
```solidity
// Vault pricing maintains precision
vaultPrice = (assetsPerShare * underlyingPrice) / scalingFactor;
```

**Best Practices:**
- Always use 1e18 precision in calculations
- Be careful with division order (multiply first)
- Test edge cases with small amounts

### 6. Depeg Scenarios

**Attack Vector:**
Underlying asset depegs, causing cascading failures.

**Protection:**

**Flexible Underlying Assets:**
```solidity
// Price sUSDe against USDC instead of USDe
oracle.setERC4626Vault(sUSDe, USDC);  // Not USDe!
```

**How It Works:**
- Vault's `.asset()` can differ from Oracle's underlying
- Protects against depeg of vault's native asset
- Allows alternative peg references

**Best Practices:**
- Use stable reference assets for stablecoin vaults
- Monitor peg status of all underlying assets
- Have contingency plans for major depegs

### 7. Time-Based Attacks

**Attack Vector:**
Attacker exploits timestamp manipulation or stale prices.

**Protection:**

**Dual Staleness Periods:**
```solidity
stalePeriod = 3600s;         // Primary freshness
fallbackStalePeriod = 7200s;  // Extended tolerance
```

**Timestamp Validation:**
```solidity
require(updatedAt > 0, "Invalid timestamp");
require(block.timestamp >= updatedAt, "Future timestamp");
```

**Best Practices:**
- Set staleness periods based on asset volatility
- Use `fetchAndUpdatePrice()` for critical operations
- Monitor price age in UI/monitoring systems

## Chainlink Feed Validation

### Pre-Registration Checks

Before setting a Chainlink feed, verify:

```solidity
// 1. Feed address is valid contract
require(feedAddress.code.length > 0, "No contract");

// 2. Decimals are supported
uint8 decimals = feed.decimals();
require(decimals <= 18, "Decimals too high");

// 3. Feed is operational
(, int256 answer,, uint256 updatedAt,) = feed.latestRoundData();
require(answer > 0, "Invalid answer");
require(updatedAt > 0, "No data");
```

### Runtime Validation

On every price fetch:

1. **Positive Answer** - `answer > 0`
2. **Recent Update** - `block.timestamp - updatedAt <= stalePeriod`
3. **Valid Timestamp** - `updatedAt > 0`

If any check fails → fallback to cached price (if within `fallbackStalePeriod`)

### Recommended Chainlink Feeds

**Ethereum Mainnet:**
- ETH/USD: `0x5f4eC3Df9cbd43714FE2740f5E3616155c5b8419`
- BTC/USD: `0xF4030086522a5bEEa4988F8cA5B36dbC97BeE88c`
- USDC/USD: `0x8fFfFfd4AfB6115b954Bd326cbe7B4BA576818f6`

Always verify current feeds at [[data.chain.link](https://data.chain.link/)](https://data.chain.link/)

## Vault Rate Protection

### Setting Appropriate Bounds

**Formula for Bounds:**
```
Expected Rate = Current convertToAssets(1 token unit)
Min Rate = Expected Rate * (1 - tolerance)
Max Rate = Expected Rate * (1 + tolerance)
```

**Examples:**

**Stablecoin Vault (Low Volatility):**
```solidity
// Expected: 1.0, Tolerance: 2%
oracle.setVaultRateBounds(usdcVault, 0.98e18, 1.02e18);
```

**Staked ETH Vault (Moderate Growth):**
```solidity
// Expected: 1.05, Tolerance: 5%
oracle.setVaultRateBounds(stETHVault, 0.9975e18, 1.1025e18);
```

**Yield-Bearing Vault (High Growth):**
```solidity
// Expected: 1.2, Tolerance: 15%
oracle.setVaultRateBounds(yieldVault, 1.02e18, 1.38e18);
```

### Monitoring Vault Rates

Track `SuspiciousVaultRate` errors:

```javascript
// Monitor for bound violations
oracle.on('OracleFallbackUsed', (token, lastValid, timestamp, reason) => {
    if (reason.includes('SuspiciousVaultRate')) {
        alert(`Vault ${token} rate outside bounds!`);
    }
});
```

### Updating Bounds

Review and update bounds:
- **Monthly** for yield-bearing vaults
- **Quarterly** for staked asset vaults  
- **After major events** (upgrades, market crashes)

## Manual Price Safeguards

### When Manual Prices Are Bounded

**Scenario 1: Recent Valid Price Exists**
```solidity
// Last valid: 2000e18, age: 30 minutes
// Allowed range: 1800e18 to 2200e18 (±10%)

oracle.setManualPrice(token, 2100e18); // ✓ Within bounds
oracle.setManualPrice(token, 2500e18); // ✗ Reverts
```

**Scenario 2: No Recent Valid Price**
```solidity
// Last valid: stale (> stalePeriod)
// Full range allowed (within absolute min/max)

oracle.setManualPrice(token, 2500e18); // ✓ Allowed
```

### Manual Price Best Practices

1. **Document Rationale** - Log why manual price was set
2. **Time Limit** - Plan to remove manual override quickly
3. **Cross-Verify** - Check multiple price sources
4. **Monitor Impact** - Watch for downstream effects
5. **Communication** - Announce manual overrides to users

### Example Emergency Procedure

```solidity
// 1. Detect Chainlink outage
if (oracle.getPriceAge(token) > stalePeriod) {
    
    // 2. Verify price from multiple sources
    uint256 binancePrice = getFromBinance(token);
    uint256 coinbasePrice = getFromCoinbase(token);
    uint256 avgPrice = (binancePrice + coinbasePrice) / 2;
    
    // 3. Set manual price (will be bounded ±10%)
    oracle.setManualPrice(token, avgPrice);
    
    // 4. Announce to community
    emit EmergencyManualPriceSet(token, avgPrice, reason);
    
    // 5. Monitor Chainlink recovery
    // 6. Remove manual override when Chainlink recovers
}
```

## Circuit Breaker (Pause Mode)

### When to Pause

Pause the Oracle when:
- **Critical vulnerability discovered**
- **Multiple price feeds failing**
- **Suspected manipulation attack**
- **Contract upgrade pending**
- **Extreme market conditions**

### Effects of Pausing

| Function | Paused Mode |
|----------|-------------|
| `getPrice()` | ✓ Works (cached prices) |
| `fetchAndUpdatePrice()` | ✗ Reverts |
| `setManualPrice()` | ✗ Reverts |
| Configuration functions | ✓ Works (owner only) |

### Pause/Unpause Procedure

```solidity
// Pause (emergency)
oracle.setOracleMode(OracleMode.PAUSED);

// Verify pause
OracleMode mode = oracle.mode();
require(mode == OracleMode.PAUSED, "Pause failed");

// ... investigate and fix issue ...

// Resume operations
oracle.setOracleMode(OracleMode.NORMAL);
```

### Communication During Pause

1. **Immediate announcement** - Discord/Twitter/Status page
2. **Explain reason** - What went wrong
3. **Expected timeline** - When will it resume
4. **User impact** - What functionality is affected
5. **Resolution update** - What was fixed

## Fallback Mechanism Security

### Fallback Trigger Conditions

Fallback is used when:
1. Chainlink feed reverts
2. Chainlink answer is invalid (≤ 0)
3. Chainlink timestamp is invalid
4. Chainlink data is stale (> stalePeriod)

### Fallback Validation

```solidity
// Must have cached price
require(lastValidPrice[token].price > 0, "NoFallbackPrice");

// Must be within extended tolerance
uint256 age = block.timestamp - lastValidPrice[token].timestamp;
require(age <= fallbackStalePeriod, "StaleFallback");
```

### Fallback Monitoring

Monitor `OracleFallbackUsed` events:

```javascript
oracle.on('OracleFallbackUsed', (token, lastValid, timestamp, reason) => {
    console.log(`Fallback used for ${token}`);
    console.log(`Reason: ${reason}`);
    console.log(`Last valid price: ${lastValid}`);
    console.log(`Age: ${Date.now()/1000 - timestamp}s`);
    
    // Alert if fallback used too frequently
    if (fallbackCount[token] > 3) {
        alert(`${token} using fallback frequently!`);
    }
});
```

### Fallback Best Practices

- **Monitor frequency** - Frequent fallbacks indicate problems
- **Extended staleness** - Set `fallbackStalePeriod` to 2x `stalePeriod`
- **Investigate causes** - Why are feeds failing?
- **Manual intervention** - May need manual price if prolonged

## Access Control Security

### Owner Security

The owner account can:
- Set Chainlink feeds
- Register vaults
- Set manual prices
- Configure staleness periods
- Pause the Oracle

**Recommended Setup:**
```solidity
// Use multi-sig wallet (e.g., Gnosis Safe)
// Require 3-of-5 or 4-of-7 signatures
// Include timelock for critical operations

Timelock (24-48 hours)
    ↓
Gnosis Safe (multi-sig)
    ↓
Oracle Contract (owner)
```

### Key Management

1. **Multi-sig Required** - Never use EOA as owner
2. **Hardware Signers** - Use hardware wallets for signers
3. **Geographical Distribution** - Signers in different locations
4. **Backup Plan** - Emergency recovery procedures
5. **Regular Rotation** - Change signers periodically

### Monitoring Owner Actions

Track all owner function calls:

```javascript
// Monitor critical events
oracle.on('ChainlinkFeedSet', (token, feed) => {
    log(`New Chainlink feed: ${token} -> ${feed}`);
});

oracle.on('ManualPriceSet', (token, price) => {
    alert(`Manual price set: ${token} = ${price}`);
});

oracle.on('OracleModeChanged', (oldMode, newMode) => {
    alert(`Oracle mode changed: ${oldMode} -> ${newMode}`);
});
```

## Audit Recommendations

### Pre-Deployment Checklist

- [ ] Professional security audit completed
- [ ] All dependencies reviewed and audited
- [ ] Fuzzing tests performed
- [ ] Formal verification (if applicable)
- [ ] Testnet deployment and testing
- [ ] Bug bounty program established
- [ ] Emergency response plan documented
- [ ] Monitoring systems configured

### Ongoing Security

- [ ] Regular security reviews (quarterly)
- [ ] Monitor for new vulnerabilities
- [ ] Update dependencies as needed
- [ ] Review configuration changes
- [ ] Incident response drills
- [ ] Community bug reports processed

## Incident Response

### Severity Levels

**Critical (P0):**
- Active exploit in progress
- Funds at immediate risk
- Response time: < 1 hour

**High (P1):**
- Vulnerability discovered
- Potential for exploitation
- Response time: < 24 hours

**Medium (P2):**
- Configuration issue
- No immediate risk
- Response time: < 1 week

### Response Procedure

1. **Detect** - Monitoring alerts or bug report
2. **Assess** - Determine severity and impact
3. **Contain** - Pause Oracle if needed
4. **Investigate** - Root cause analysis
5. **Fix** - Deploy fix or configuration change
6. **Verify** - Test fix thoroughly
7. **Resume** - Unpause and monitor
8. **Post-Mortem** - Document and learn

## Security Contacts

For security issues:
- **Email:** security@yourproject.com
- **Bug Bounty:** [Immunefi/HackerOne link]
- **Encrypted:** PGP key on website

## Further Reading

- **[[Configuration]]** - Security-relevant parameters
- **[[Usage Guide]]** - Secure integration patterns
- **[[Architecture]]** - Understanding security design
- **[[API Reference]]** - Security-related events and errors
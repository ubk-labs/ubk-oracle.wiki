<html><head></head><body><h1>Configuration</h1>
<p>This page documents all configuration parameters, constants, and default values for the Oracle contract.</p>
<h2>Time Parameters</h2>
<h3>Staleness Periods</h3>

Parameter | Default Value | Description
-- | -- | --
stalePeriod | 3600 seconds (1 hour) | Maximum age for Chainlink feeds to be considered fresh
fallbackStalePeriod | 7200 seconds (2 hours) | Maximum age for cached prices when using fallback mechanism


<h2>Access Control</h2>
<h3>Owner Functions</h3>
<p>All configuration functions require owner privileges:</p>
<pre><code class="language-solidity">function setChainlinkFeed(address token, address feed) external onlyOwner;
function setERC4626Vault(address vault, address underlying) external onlyOwner;
function setVaultRateBounds(address vault, uint256 min, uint256 max) external onlyOwner;
function setManualPrice(address token, uint256 price) external onlyOwner whenNotPaused;
function setStalePeriod(uint256 period) external onlyOwner;
function setFallbackStalePeriod(uint256 period) external onlyOwner;
function setOracleMode(OracleMode mode) external onlyOwner;
</code></pre>
<p><strong>Public/External Functions (No Auth Required):</strong></p>
<pre><code class="language-solidity">function getPrice(address token) external view returns (uint256);
function fetchAndUpdatePrice(address token) external returns (uint256);
function isPriceFresh(address token) external view returns (bool);
function getPriceAge(address token) external view returns (uint256);
</code></pre>
<h2>Configuration Checklist</h2>
<h3>Initial Setup</h3>
<ul>
<li>[ ] Deploy Oracle contract</li>
<li>[ ] Configure Chainlink feeds for base assets</li>
<li>[ ] Set appropriate <code>stalePeriod</code> for your use case</li>
<li>[ ] Set <code>fallbackStalePeriod</code> (usually 2x stalePeriod)</li>
<li>[ ] Register ERC4626 vaults (if any)</li>
<li>[ ] Configure vault rate bounds for each vault</li>
<li>[ ] Set absolute price bounds (if needed)</li>
<li>[ ] Test price fetching for all assets</li>
<li>[ ] Monitor events for first 24 hours</li>
</ul>
<h3>Regular Maintenance</h3>
<ul>
<li>[ ] Monitor <code>OracleFallbackUsed</code> events</li>
<li>[ ] Update Chainlink feeds if deprecated</li>
<li>[ ] Adjust staleness periods based on market conditions</li>
<li>[ ] Review and update vault rate bounds</li>
<li>[ ] Check for stale prices in UI/subgraph</li>
<li>[ ] Test emergency pause mechanism</li>
</ul>
<h3>Emergency Procedures</h3>
<ul>
<li>[ ] Document pause trigger conditions</li>
<li>[ ] Have manual price procedures ready</li>
<li>[ ] Monitor Chainlink status pages</li>
<li>[ ] Plan for extended outages</li>
<li>[ ] Test recovery procedures</li>
</ul>
<h2>Network-Specific Configurations</h2>
<h3>Ethereum Mainnet</h3>
<p><strong>Recommended Settings:</strong></p>
<ul>
<li><code>stalePeriod</code>: 3600s (1 hour)</li>
<li><code>fallbackStalePeriod</code>: 7200s (2 hours)</li>
<li>Chainlink update frequency: ~1 hour</li>
</ul>
<h3>L2 Networks (Arbitrum, Optimism)</h3>
<p><strong>Recommended Settings:</strong></p>
<ul>
<li><code>stalePeriod</code>: 1800s (30 min)</li>
<li><code>fallbackStalePeriod</code>: 3600s (1 hour)</li>
<li>Chainlink update frequency: ~30 min</li>
</ul>
<h3>Testnets</h3>
<p><strong>Recommended Settings:</strong></p>
<ul>
<li><code>stalePeriod</code>: 7200s (2 hours)</li>
<li><code>fallbackStalePeriod</code>: 14400s (4 hours)</li>
<li>Note: Testnet feeds less reliable</li>
</ul>
<h2>Further Reading</h2>
<ul>
<li><strong>[[Architecture]]</strong> - How these parameters affect system design</li>
<li><strong>[[Security]]</strong> - Security implications of configuration choices</li>
<li><strong>[[Usage Guide]]</strong> - How to configure the Oracle</li>
</ul></body></html>
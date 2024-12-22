<html>
<body>
<!--StartFragment--><html><head></head><body><h1>RocketDAONodeTrustedUpgrade Contract Overview</h1>
<h2>1. Purpose</h2>
<p>The <code inline="">RocketDAONodeTrustedUpgrade</code> contract is designed to handle upgrades and additions to the Rocket Pool network's smart contracts and ABIs. It provides a controlled mechanism for updating critical network components, ensuring that changes are managed securely and transparently. This contract is primarily used within the Rocket Pool decentralized autonomous organization (DAO) framework, specifically for trusted node operators.</p>
<hr>
<h2>2. Key Features</h2>
<h3>Main Functions:</h3>
<ul>
<li><strong>upgrade</strong>: A primary function to upgrade contracts or ABIs. It supports multiple actions like upgrading contracts, adding contracts, upgrading ABIs, and adding ABIs.</li>
<li><strong>_upgradeContract</strong>: Handles the internal logic for replacing an existing contract with a new implementation.</li>
<li><strong>_addContract</strong>: Registers a new network contract with its name, address, and ABI.</li>
<li><strong>_upgradeABI</strong>: Updates the ABI of an existing contract without altering its address.</li>
<li><strong>_addABI</strong>: Adds a new ABI for a name that does not yet have a registered contract.</li>
</ul>
<h3>Storage Variables:</h3>
<ul>
<li><strong>version</strong>: Stores the contract's version number.</li>
<li><strong>RocketStorageInterface</strong>: Provides access to shared storage used across the Rocket Pool protocol.</li>
</ul>
<h3>Core Logic:</h3>
<ul>
<li>Implements secure checks for contract upgrades (e.g., ensuring unique addresses, valid ABIs, and preventing critical contracts from being upgraded).</li>
<li>Ensures compatibility and security by validating contract existence and preventing duplicate registrations.</li>
</ul>
<hr>
<h2>3. Architecture</h2>
<h3>Structure:</h3>
<p>The contract is structured around a centralized upgrade mechanism that supports multiple actions (upgrade, add, etc.) to manage network contracts and ABIs.</p>
<h3>Inheritance:</h3>
<ul>
<li>Inherits from <code inline="">RocketBase</code> to access shared storage and functionalities.</li>
<li>Implements <code inline="">RocketDAONodeTrustedUpgradeInterface</code> for defining upgrade-related methods.</li>
</ul>
<h3>Libraries and Dependencies:</h3>
<ul>
<li><code inline="">RocketBase</code>: Provides base functionalities for accessing shared Rocket Pool storage.</li>
<li><code inline="">IERC20</code>: Interface for interacting with ERC20 tokens.</li>
<li><code inline="">RocketDAONodeTrustedUpgradeInterface</code>: Interface for this contract's core functionalities.</li>
</ul>
<hr>
<h2>
<!--EndFragment-->
## 4. Functions, Methods, and Modifiers

### Functions Table

| Name               | Description                              | Purpose                          |
|--------------------|------------------------------------------|----------------------------------|
| `upgrade`          | Main entry point for upgrades            | Central upgrade mechanism        |
| `_upgradeContract` | Internal method to upgrade contracts     | Encapsulates upgrade logic       |
| `_addContract`     | Adds new contracts to the system         | System extensibility             |
| `_upgradeABI`      | Updates ABI for existing contracts       | ABI management                   |
| `_addABI`          | Adds ABI for new contracts               | Enhances system compatibility    |

### Modifiers Table

| Name                  | Description                           | Purpose                          |
|-----------------------|---------------------------------------|----------------------------------|
| `onlyLatestContract`  | Ensures interaction with latest DAO   | Access control                   |

---

## 5. Events Table

| Event Name          | Trigger                          | Purpose                          |
|---------------------|----------------------------------|----------------------------------|
| `ContractUpgraded`  | Contract upgrade completed       | Logs upgrade details             |
| `ContractAdded`     | New contract added              | Logs addition of new contract    |
| `ABIUpgraded`       | ABI upgrade completed           | Tracks ABI updates               |
| `ABIAdded`          | New ABI added                   | Tracks new ABI introductions     |

</body>
</html>
<hr>
<h2>6. Security Considerations</h2>
<h3>Mechanisms:</h3>
<ul>
<li><strong>Access Control</strong>: Restricted to DAO members through the <code inline="">onlyLatestContract</code> modifier.</li>
<li><strong>Validation Checks</strong>: Ensures new contracts and ABIs meet strict requirements before registration or upgrades.</li>
<li><strong>Critical Contract Protection</strong>: Prevents upgrades to essential contracts like <code inline="">rocketVault</code>, <code inline="">rocketTokenRETH</code>, and others.</li>
</ul>
<hr>
<h2>7. Manual Interaction and Configuration</h2>
<h3>Post-Deployment Setup:</h3>
<ul>
<li>No initialization steps are explicitly required post-deployment.</li>
<li>Ensure proper DAO configuration for trusted proposals.</li>
</ul>
<h3>Administrator Responsibilities:</h3>
<ul>
<li>Monitor contract and ABI upgrades.</li>
<li>Propose and approve changes via the DAO mechanism.</li>
</ul>
<hr>
<h2>8. Usage</h2>
<h3>Integration:</h3>
<ul>
<li>The contract serves as a critical upgrade mechanism within the Rocket Pool ecosystem, ensuring seamless updates to network components.</li>
<li>Integrates with other DAO contracts and relies on shared storage for operations.</li>
</ul>
<h3>Dev Interaction:</h3>
<ul>
<li>DAO members interact with the contract via the <code inline="">upgrade</code> function, passing appropriate parameters for the desired action.</li>
<li>Developers are expected to use the interface methods to interact with this contract programmatically.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
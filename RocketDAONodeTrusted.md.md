<html>
<body>
<!--StartFragment--><html><head></head><body><h1>RocketDAONodeTrusted Smart Contract Overview</h1>
<h2>1. Purpose</h2>
<p>The <code inline="">RocketDAONodeTrusted</code> contract facilitates governance for the Trusted Node DAO within the Rocket Pool ecosystem. It manages membership, proposals, and operational settings for a trusted subset of nodes that play a crucial role in maintaining the network's integrity and reliability.</p>
<h2>2. Key Features</h2>
<h3>Main Functions</h3>
<ul>
<li><strong>Membership Management:</strong> Adds, validates, and tracks DAO member nodes.</li>
<li><strong>Proposal Handling:</strong> Facilitates voting and execution of proposals to modify DAO behavior or settings.</li>
<li><strong>Bootstrap Mode:</strong> Allows initial setup and configuration by a guardian.</li>
<li><strong>Recovery Mechanism:</strong> Enables new members to join during critical situations when membership drops below the minimum.</li>
</ul>
<h3>Storage Variables</h3>
<ul>
<li><strong><code inline="">daoNameSpace</code>:</strong> Namespace used for storing DAO-specific data.</li>
<li><strong><code inline="">daoMemberMinCount</code>:</strong> Minimum required DAO members, set to 3.</li>
</ul>
<h3>Core Logic</h3>
<ul>
<li>Utilizes modular architecture for managing proposals, settings, and actions via external interfaces.</li>
<li>Implements custom modifiers (<code inline="">onlyBootstrapMode</code>, <code inline="">onlyLowMemberMode</code>) to control function access based on the DAO's state.</li>
</ul>
<h2>3. Architecture</h2>
<h3>Structure</h3>
<ul>
<li>Built on the <code inline="">RocketBase</code> abstract contract.</li>
<li>Interacts heavily with external contracts for proposals, settings, and storage.</li>
</ul>
<h3>Inheritance</h3>
<ul>
<li>Inherits <code inline="">RocketBase</code> and implements <code inline="">RocketDAONodeTrustedInterface</code>.</li>
</ul>
<h3>Libraries and Dependencies</h3>
<ul>
<li><strong>OpenZeppelin SafeMath:</strong> For safe arithmetic operations.</li>
<li>External interfaces:
<ul>
<li><code inline="">RocketVaultInterface</code></li>
<li><code inline="">RocketDAONodeTrustedProposalsInterface</code></li>
<li><code inline="">RocketDAONodeTrustedActionsInterface</code></li>
<li><code inline="">RocketDAONodeTrustedSettingsMembersInterface</code></li>
<li><code inline="">AddressSetStorageInterface</code></li>
</ul>
</li>
</ul>
<h2>4. Functions, Methods, and Modifiers</h2>
<h3>Functions Table</h3>

Name | Description | Purpose
-- | -- | --
getBootstrapModeDisabled() | Checks if bootstrap mode is disabled | Ensures setup restrictions
getMemberQuorumVotesRequired() | Calculates votes needed for a proposal to pass | Governance
getMemberCount() | Returns the current member count | Membership management
bootstrapDisable() | Permanently disables bootstrap mode | Finalizes DAO setup
incrementMemberUnbondedValidatorCount() | Increments unbonded validator count for a member | Validator tracking


<h2>5. Events Table</h2>
<p>The contract does not explicitly define events. Integration with external interfaces may emit events during proposal handling or membership updates.</p>
<h2>6. Security Considerations</h2>
<ul>
<li><strong>Access Control:</strong> Custom modifiers restrict access to sensitive functions.</li>
<li><strong>SafeMath:</strong> Prevents overflows and underflows in arithmetic operations.</li>
<li><strong>Bootstrap Mode:</strong> Allows a controlled setup phase for secure initial configuration.</li>
<li><strong>Reentrancy Protection:</strong> Critical functions rely on controlled access through modifiers and external interface calls.</li>
</ul>
<h2>7. Manual Interaction and Configuration</h2>
<h3>Post-Deployment Setup</h3>
<ul>
<li>Guardian must configure the DAO by adding initial members and settings.</li>
<li>Bootstrap mode should be disabled once the DAO is operational.</li>
</ul>
<h3>Administrator Responsibilities</h3>
<ul>
<li>Monitor member activity and ensure membership remains above the minimum threshold.</li>
<li>Oversee proposal submissions and voting outcomes.</li>
</ul>
<h2>8. Usage</h2>
<h3>Integration</h3>
<p>The contract is a core component of the Rocket Pool system, ensuring governance and operational integrity through trusted node members.</p>
<h3>Developer Interaction</h3>
<ul>
<li>Call <code inline="">bootstrapMember</code> to add members during setup.</li>
<li>Use <code inline="">getMemberCount</code> and related functions for membership management.</li>
<li>Interface with external contracts for advanced actions like proposals and upgrades.</li>
</ul></body></html><!--EndFragment-->
</body>
</html>
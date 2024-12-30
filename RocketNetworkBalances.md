# RocketNetworkBalances Smart Contract Analysis

## 1. Purpose
The `RocketNetworkBalances` contract serves as an oracle for network balance data within the Rocket Pool protocol. It provides mechanisms for updating and submitting essential network statistics such as total ETH balance, staking ETH, and rETH supply. These balances play a critical role in maintaining protocol operations and ensuring accurate reporting.

---

## 2. Key Features

### Main Functions
1. **`submitBalances`**:
   - Submits updated balance information.
   - Emits the `BalancesSubmitted` event.

2. **`getNetworkBalances`**:
   - Retrieves the current network balances including total ETH, staking ETH, and rETH supply.

### Storage Variables
- **`totalEth`**: Total ETH held in the network.
- **`stakingEth`**: ETH actively staked within the protocol.
- **`rethSupply`**: Supply of the rETH token.

### Core Logic
The contract uses event-driven updates and maintains synchronization with network balances through explicit oracle submissions. A combination of access control and inheritance ensures secure operations.

---

## 3. Architecture

### Structure
The contract is composed of:
- Events for data logging.
- State variables to store critical network data.
- Core functions for balance updates and retrieval.

### Inheritance
- Inherits from `RocketBase` for base functionality.
- Implements `RocketNetworkBalancesInterface`.

### Libraries and Dependencies
- **Imports**:
  - `RocketBase`: Provides foundational contract features.
  - `RocketDAONodeTrustedInterface`: Ensures integration with trusted DAO nodes.
  - `RocketDAOProtocolSettingsNetworkInterface`: Retrieves network-specific settings.

---

## 4. Functions, Methods, and Modifiers

### Functions Table

| Name                | Description                             | Purpose                          |
|---------------------|-----------------------------------------|----------------------------------|
| `submitBalances`    | Submits network balance data.           | Updates the network's balance state. |
| `getNetworkBalances`| Retrieves the stored network balances.  | Provides balance data for external use. |

### Modifiers Table

| Name                | Description                             | Purpose                          |
|---------------------|-----------------------------------------|----------------------------------|
| `onlyTrustedNode`   | Restricts execution to trusted nodes.   | Ensures only authorized entities can call certain functions. |

---

## 5. Events Table

| Event Name          | Description                             | Trigger                          |
|---------------------|-----------------------------------------|----------------------------------|
| `BalancesSubmitted` | Logs balance submissions.               | When `submitBalances` is called. |
| `BalancesUpdated`   | Logs balance updates.                   | When new balances are processed. |

---

## 6. Security Considerations

### Mechanisms
- **Access Control**: The `onlyTrustedNode` modifier ensures that only trusted entities can update network balances.
- **Event Logging**: Events provide a transparent record of balance updates, supporting auditing and debugging.
- **Version Control**: Maintains a versioning system (`version = 3`) for contract upgrades and backward compatibility.

---

## 7. Manual Interaction and Configuration

### Post-Deployment Setup
- Initialize the contract by assigning appropriate trusted nodes.
- Configure network settings using interfaces like `RocketDAOProtocolSettingsNetworkInterface`.

### Administrator Responsibilities
- Monitor and validate balance submissions for accuracy.
- Maintain the integrity of trusted node permissions.

---

## 8. Usage

### Integration
The contract integrates with other Rocket Pool components, serving as a data provider for network statistics.

### Developer Interaction
- Use the `submitBalances` function to provide updated balance information.
- Call `getNetworkBalances` to retrieve current network data for reporting or further processing.

---

## Notes
The contract is a critical component of the Rocket Pool ecosystem, providing reliable network balance data to support staking and operational activities.

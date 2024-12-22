# RocketDAOProtocol Smart Contract Overview

## 1. Purpose
The `RocketDAOProtocol` contract is a critical component of the Rocket Pool decentralized Ethereum staking protocol. It acts as the governance hub, managing configuration settings, treasury allocation, and security council memberships during the bootstrap phase. Once bootstrap mode is disabled, control transitions to the decentralized DAO (Decentralized Autonomous Organization).

## 2. Key Features

### Main Functions
- **Bootstrap Settings**: Allows the adjustment of various protocol settings during bootstrap mode.
- **Treasury Management**: Enables allocation of funds from the DAO treasury, including one-time spending and periodic payments.
- **Security Council Management**: Handles adding and removing security council members.
- **Governance Enablement**: Transitions the protocol from the bootstrap phase to full DAO-controlled governance.

### Storage Variables
- **`daoNameSpace`**: Namespace for accessing stored data related to the protocol DAO.
- **Bootstrap State**:
  - `bootstrapmode.disabled`: Indicates whether bootstrap mode is disabled.
  - `protocol.dao.enabled.block`: Tracks the block number when on-chain governance is enabled.
- **Proposal Tracking**:
  - `member.proposal.lasttime`: Records the last time a member made a proposal.

### Core Logic
- **Bootstrap Mode**: Functions include restrictions to ensure that only guardians can invoke them, and only when bootstrap mode is active. Once disabled, these functions become inaccessible.
- **Settings Management**: Updates protocol parameters using the `RocketDAOProtocolProposals` contract for execution.

## 3. Architecture

### Structure
The contract is divided into:
1. **DAO Properties**: Handles DAO state queries.
2. **Bootstrapping Functions**: Configures the protocol during its initial phase.

### Inheritance
- **`RocketBase`**: Provides common utilities and storage management.
- **`RocketDAOProtocolInterface`**: Defines the interface for this contract.

### Libraries and Dependencies
- **RocketDAOProtocolProposalsInterface**: Used for managing proposal execution.
- **SettingType**: Enum type defining different setting categories.

## 4. Functions, Methods, and Modifiers

### Functions Table
| Name                              | Description                                    | Purpose                              |
|-----------------------------------|------------------------------------------------|--------------------------------------|
| `getBootstrapModeDisabled`        | Checks if bootstrap mode is disabled           | DAO state query                      |
| `getMemberLastProposalTime`       | Gets the last proposal time of a member        | Proposal tracking                    |
| `bootstrapSettingMulti`           | Updates multiple settings simultaneously       | Bootstrap configuration              |
| `bootstrapSettingUint`            | Updates a single uint setting                 | Bootstrap configuration              |
| `bootstrapSpendTreasury`          | Allocates a one-time treasury payment          | Treasury management                  |
| `bootstrapEnableGovernance`       | Enables DAO governance                         | Governance transition                |

### Modifiers Table
| Name                | Description                                    | Purpose                              |
|---------------------|------------------------------------------------|--------------------------------------|
| `onlyBootstrapMode` | Ensures the function is callable only in bootstrap mode | Restricts access during bootstrap    |
| `onlyGuardian`      | Restricts function access to guardians          | Access control                       |
| `onlyLatestContract`| Ensures the function targets the latest contract| Upgradeability management            |

## 5. Events Table
| Name                              | Trigger                                       | Purpose                              |
|-----------------------------------|------------------------------------------------|--------------------------------------|
| `BootstrapSettingMulti`           | A multi-setting update is executed            | Logging protocol changes             |
| `BootstrapSpendTreasury`          | Treasury funds are allocated                  | Auditing treasury activity           |
| `BootstrapDisabled`               | Bootstrap mode is disabled                    | Signaling governance transition      |
| `BootstrapProtocolDAOEnabled`     | On-chain governance is enabled                | Signaling governance activation      |

## 6. Security Considerations
- **Access Control**: Functions restricted to guardians or bootstrap mode via modifiers.
- **Governance Lock**: Bootstrap mode can only be disabled after governance is enabled.
- **Immutable Transition**: Disabling bootstrap mode is a one-time irreversible action.

## 7. Manual Interaction and Configuration

### Post-Deployment Setup
1. Initialize bootstrap mode settings.
2. Configure treasury allocations and security council memberships.
3. Enable governance when bootstrap setup is complete.

### Administrator Responsibilities
- Monitor proposal submissions and approvals.
- Ensure proper allocation and usage of treasury funds.
- Transition control to the DAO by disabling bootstrap mode.

## 8. Usage

### Integration
The contract interacts with the broader Rocket Pool ecosystem by delegating proposal execution to `RocketDAOProtocolProposals` and storing state in the `RocketStorageInterface`.

### Developer Interaction
1. Use the interface to modify settings or allocate treasury funds during bootstrap.
2. Transition governance by enabling on-chain proposals and disabling bootstrap mode.
3. Post-bootstrap, rely on DAO voting for any configuration changes or treasury allocations.

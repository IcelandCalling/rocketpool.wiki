# RocketStorage Overview

## Purpose
The `RocketStorage` contract is a core component of the Rocket Pool protocol. It acts as a generalized and extensible **data storage contract** for the protocol, providing a consistent way to manage and retrieve various types of data used across the Rocket Pool ecosystem. 

It does not store specific variables but instead uses a flexible key-value store system to accommodate multiple data types. This allows developers to interact with the protocol's data while maintaining modularity and extensibility.

---

## Key Features

1. **Data Storage Flexibility**:
   - Supports storing multiple types of data: `uint`, `address`, `bool`, `bytes`, and more.
   - Uses `mapping(bytes32 => X)` to manage different data types where `X` can be integers, addresses, or other data types.

2. **Access Control**:
   - Implements permissioned writes using the `onlyGuardian` modifier.
   - Ensures only authorized entities (e.g., the guardian) can modify storage values.

3. **Events for State Tracking**:
   - Emits events like `GuardianChanged` to track critical changes in state.
   - Events are logged for off-chain tracking without modifying on-chain storage directly.

4. **Extensibility**:
   - Designed to be easily extendable for additional types or functionalities without breaking existing compatibility.

---

## Storage Mechanism

### Mappings for Data
`RocketStorage` uses mappings to manage various types of data dynamically. Examples include:

- **Address Storage**: `mapping(bytes32 => address) private addressStorage`
- **Uint Storage**: `mapping(bytes32 => uint) private uintStorage`
- **Bool Storage**: `mapping(bytes32 => bool) private boolStorage`

### Accessing Storage
Data is stored and retrieved using unique `bytes32` keys. For example:

- Storing:
  ```solidity
  addressStorage[keccak256(abi.encodePacked("guardian"))] = newGuardian;
  ```

- Retrieving:
  ```solidity
  address guardian = addressStorage[keccak256(abi.encodePacked("guardian"))];
  ```

### GuardianChanged Event
When the guardian address is updated, the `GuardianChanged` event is emitted:
```solidity
emit GuardianChanged(oldGuardian, newGuardian);
```
- **Purpose**: Logs the change without modifying the storage further.
- **Log Location**: Stored in Ethereum's transaction logs, accessible via blockchain explorers or Web3 libraries.

---

## The State of a Contract

### Definition
The **state** of a contract refers to all the persistent data it manages on the blockchain. In `RocketStorage`, this includes all mappings like `addressStorage`, `uintStorage`, and `boolStorage`.

### Components
1. **State Variables**:
   - Defined at the contract level and persist across transactions.
   - Example: `mapping(bytes32 => uint) private uintStorage;`

2. **Ethereum Storage Model**:
   - Data is stored in a Merkle Patricia Trie structure.
   - Each contract's state is unique and tied to the contract's address.

3. **Event Logs vs. State Variables**:
   - **State Variables**: Stored persistently within the contract.
   - **Event Logs**: Recorded off-chain in transaction logs for tracking purposes, reducing storage costs.

---

## Storage Limitations
Ethereum contracts have no strict storage size limit, but practical constraints include:

1. **Gas Costs**:
   - Writing to storage is expensive. Each `SSTORE` operation costs 20,000 gas (or 5,000 gas for resetting storage to zero).

2. **Scaling**:
   - Large storage structures can lead to higher gas costs and reduced efficiency.

3. **Design Best Practices**:
   - Use mappings for scalable storage.
   - Minimize the use of large arrays or repetitive writes to reduce costs.

---


## Summary
`RocketStorage` provides a flexible and extensible data storage mechanism for the Rocket Pool protocol, ensuring secure and efficient management of on-chain data. Its design prioritizes modularity, access control, and cost-effective storage, making it a crucial component of the decentralized Ethereum ecosystem.

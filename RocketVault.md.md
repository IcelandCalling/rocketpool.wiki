# RocketVault Overview

## 1. Overview
The ```RocketVault``` contract is a Solidity-based vault system designed for secure storage and management of both **ETH** and **ERC-20 tokens**. It is a core part of the Rocket Pool contract architecture providing security, transparency, and immutability to Eth and token storage.  

---

## 2. Purpose

- To act as a **centralized storage vault** for ETH and ERC-20 tokens in a way that ensures funds are not affected by contract upgrades.
- To provide secure and verifiable functions for **deposits**, **withdrawals**, **transfers**, and **burning** of tokens and Ether.
- To maintain an **immutable storage layer**, enhancing security and stability.

---

## 3. Key Features

### Immutable Design:
- The vault is **not upgradable** to ensure fund integrity.
- Prevents unintended changes that could lead to balance manipulation.

### Secure Storage of Balances:
- **Ether balances**: Tracked using `mapping(string => uint256)`.
- **Token balances**: Tracked using `mapping(bytes32 => uint256)`, where the key is a hash combining the network contract name and token address.

### Libraries for Security:
- **SafeMath**: Prevents overflow/underflow issues in arithmetic operations.
- **SafeERC20**: Ensures secure interaction with ERC-20 tokens.

### Events for Transparency:
- Logs all key activities like **deposits**, **withdrawals**, **transfers**, and **burns**.

---

## 4. State Variables

### Ether Balances:
```solidity
mapping(string => uint256) etherBalances;
```
Token Balances:
```solidity
mapping(bytes32 => uint256) tokenBalances;
```
---

## 5. Events

The following events emit logs for key activities:

| **Event Name**      | **Purpose**                        | **Parameters**                                                                 |
|----------------------|------------------------------------|-------------------------------------------------------------------------------|
| `EtherDeposited`     | Logs Ether deposits               | `by`, `amount`, `time`                                                        |
| `EtherWithdrawn`     | Logs Ether withdrawals            | `by`, `amount`, `time`                                                        |
| `TokenDeposited`     | Logs token deposits               | `by`, `tokenAddress`, `amount`, `time`                                        |
| `TokenWithdrawn`     | Logs token withdrawals            | `by`, `tokenAddress`, `amount`, `time`                                        |
| `TokenBurned`        | Logs token burns                  | `by`, `tokenAddress`, `amount`, `time`                                        |
| `TokenTransfer`      | Logs token transfers between contracts | `by`, `to`, `tokenAddress`, `amount`, `time`                                   |

---
## 6. RocketVault Usage in the Staking Process

The **RocketVault** is utilized during the depositing, storing, and withdrawal phases of the Rocket Pool staking process. Here’s a breakdown of when and how the vault is involved:



### When ETH or Tokens Are Deposited:
- During the initial staking process, **ETH** from users or network contracts is deposited into the RocketVault using the `depositEther` function.
- This ensures the ETH is securely stored before being utilized for staking purposes.



### Token Deposits (rETH Management):
- If tokens like **rETH** are involved, the `depositToken` function is used to store them.  
- For example, when a user stakes ETH, the protocol might mint **rETH** and securely hold tokens in the vault.



### During Reward Distribution:
- As stakers earn rewards, the RocketVault may act as a **central storage location** for the accumulated ETH or tokens.  
- These rewards are held before being distributed to **network contracts** or **users**.


### Withdrawals:
- When a user or network contract requests to **unstake** or **withdraw** ETH or tokens, the RocketVault releases the appropriate amount using functions like `withdrawEther` or `withdrawToken`.
- This ensures the **integrity** of stored funds while validating the withdrawal request.


### Token Transfers or Burning:
- When tokens need to be **transferred** between network contracts or **burned** (e.g., during staking rewards or rebalancing), the vault handles this securely using `transferToken` or `burnToken`.

---

## 7 Architecture
- **Inheritance**
   - Inherits from `RocketBase` for common functionality across the RocketPool ecosystem.
   - Implements `RocketVaultInterface` for adherence to the interface structure.
   
- **Libraries**:
   - `SafeMath` (from OpenZeppelin) is used for secure arithmetic operations.
   - `SafeERC20` ensures secure interactions with ERC-20 tokens.

- **External Dependencies**:
   - Uses interfaces like `IERC20Burnable`, `RocketVaultInterface`, and `RocketVaultWithdrawerInterface`.


---

## Summary:

```RocketVault``` is a core contract ensuring **secure storage, controlled access**, and **efficient management** of ETH and ERC20 tokens for Rocket Pool network contracts. It operates under strict validation rules to maintain asset integrity and prevent unauthorized access or misuse.


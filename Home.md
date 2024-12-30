# Rocket Pool Solidity Contracts Documentation

**Welcome to my wiki for the Rocket Pool Solidity contracts.**

This documentation is a work in progress, aiming to review and make notes on the functionality, structure, and intricacies of each contract within the Rocket Pool ecosystem.

---

## Table of Contents

### **1. Storage**
- [RocketStorage](./RocketStorage.md)

### **2. Network Contracts**
#### **Vault**
- [RocketVault](./RocketVault.md)

#### **Base**
- [RocketBase](./RocketBase.md)

#### **Tokens**
- [RocketTokenDummyRPL](./RocketTokenDummyRPL.md)
- [RocketTokenRETH](./RocketTokenRETH.md)
- [RocketTokenRPL](./RocketTokenRPL.md)

#### **Auction**
- RocketAuctionManager

#### **Deposit**
- [RocketDepositPool](./RocketDepositPool.md)

#### **Minipool**
- [RocketMinipoolDelegate](./RocketMinipoolDelegate.md)
- [RocketMinipoolManager](./RocketMinipoolManager.md)
- [RocketMinipoolQueue](./RocketMinipoolQueue.md)
- [RocketMinipoolPenalty](./RocketMinipoolPenalty.md)

#### **Network**
- [RocketNetworkBalances](./RocketNetworkBalances.md)
- [RocketNetworkFees](./RocketNetworkFees.md)
- RocketNetworkPrices
- RocketNetworkPenalties

#### **Rewards**
- RocketRewardsPool
- RocketClaimDAO

#### **Node**
- RocketNodeDeposit
- RocketNodeManager
- RocketNodeStaking

#### **DAOs**
- [RocketDAOProposal](./RocketDAOProposal.md)
- [RocketDAONodeTrusted](./RocketDAONodeTrusted.md)
- [RocketDAONodeTrustedProposals](./RocketDAONodeTrustedProposals.md)
- [RocketDAONodeTrustedActions](./RocketDAONodeTrustedActions.md)
- [RocketDAONodeTrustedUpgrade](./RocketDAONodeTrustedUpgrade.md)
- [RocketDAONodeTrustedSettingsMembers](./RocketDAONodeTrustedSettingsMembers.md)
- [RocketDAONodeTrustedSettingsProposals](./RocketDAONodeTrustedSettingsProposals.md)
- [RocketDAONodeTrustedSettingsMinipool](./RocketDAONodeTrustedSettingsMinipool)
- [RocketDAOProtocol](./RocketDAOProtocol.md)
- [RocketDAOProtocolProposals](./RocketDAOProtocolProposals.md)
- [RocketDAOProtocolActions](./RocketDAOProtocolActions.md)
- [RocketDAOProtocolSettingsInflation](./RocketDAOProtocolSettingsInflation.md)
- [RocketDAOProtocolSettingsRewards](./RocketDAOProtocolSettingsRewards.md)
- [RocketDAOProtocolSettingsAuction](./RocketDAOProtocolSettingsAuction.md)
- [RocketDAOProtocolSettingsNode](./RocketDAOProtocolSettingsNode.md)
- [RocketDAOProtocolSettingsNetwork](./RocketDAOProtocolSettingsNetwork.md)
- [RocketDAOProtocolSettingsDeposit](./RocketDAOProtocolSettingsDeposit.md)
- [RocketDAOProtocolSettingsMinipool](./RocketDAOProtocolSettingsMinipool.md)





#### **Version 1.1 Updates**
- RocketMerkleDistributorMainnet
- RocketDAONodeTrustedSettingsRewards
- RocketSmoothingPool
- RocketNodeDistributorFactory
- RocketNodeDistributorDelegate
- RocketMinipoolFactory

#### **Version 1.2 Updates**
- RocketMinipoolBase
- RocketMinipoolBondReducer

#### **Version 1.3 Updates**
- RocketNetworkSnapshots
- RocketNetworkVoting
- RocketDAOProtocolSettingsProposals
- RocketDAOProtocolVerifier
- RocketDAOSecurity
- RocketDAOSecurityActions
- RocketDAOSecurityProposals
- RocketDAOProtocolSettingsSecurity
- RocketDAOProtocolProposal

### **3. Utils**
- AddressQueueStorage
- AddressSetStorage

---

## Contribution Guide
- Use this wiki as a centralized place to make detailed notes and review the contracts.
- Each contract will have its own dedicated page for analysis.
- Follow the order specified above for consistent organization.

---

## Next Steps
1. Start with **RocketStorage**.
2. Move sequentially through the list, making notes and documenting the functionality, patterns, and potential improvements for each contract.

---

Thank you for contributing to the Rocket Pool ecosystem!

### **1. LLM Prompt**
- [Solidity Smart Contract Analysis Prompt](./Solidity%20Smart%20Contract%20Analysis.md)

### **2. Manual Configuration**
- [Manual Configurations - Post-Deployment](./ManualConfigurations-Post-Deployment.md.md)

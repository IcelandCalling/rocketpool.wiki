### Contracts in `dao/node/trusted`

#### **RocketDAONodeTrustedSettings.sol**
- No explicit uint256 variables defined.

#### **RocketDAONodeTrustedSettingsMembers.sol**
##### Variables with **default settings**:
- `members.quorum`: Default 0.51 ether.
- `members.rplbond`: Default 1750 ether.
- `members.minipool.unbonded.max`: Default 30.
- `members.minipool.unbonded.min.fee`: Default 0.8 ether.
- `members.challenge.cooldown`: Default 7 days.
- `members.challenge.window`: Default 7 days.
- `members.challenge.cost`: Default 1 ether.

##### Variables with **no initial value**: None.

#### **RocketDAONodeTrustedSettingsMinipool.sol**
##### Variables with **default settings**:
- `minipool.scrub.period`: Default 12 hours.
- `minipool.promotion.scrub.period`: Default 3 days.
- `minipool.scrub.quorum`: Default 0.51 ether.
- `minipool.bond.reduction.window.start`: Default 2 days.
- `minipool.bond.reduction.window.length`: Default 2 days.
- `minipool.cancel.bond.reduction.quorum`: Default 0.51 ether.

##### Variables with **no initial value**: None.

#### **RocketDAONodeTrustedSettingsProposals.sol**
##### Variables with **no initial value**:
- Proposal-related settings, such as voting times or execution windows, may need initialization. However, specific uint256 variables are not detailed in the available document.

#### **RocketDAONodeTrustedSettingsRewards.sol**
##### Variables with **no initial value**:
- Specific uint256 variables for rewards settings are not explicitly detailed but might require initialization.

---

### **Contracts in `dao/protocol`**

#### **RocketDAOProtocolSettingsAuction.sol**
##### Variables with **default settings**:
- `auction.lot.value.minimum`: Default 1 ether.
- `auction.lot.value.maximum`: Default 10 ether.
- `auction.lot.duration`: Default 1 day.
- `auction.price.start`: Default 1 ether.
- `auction.price.reserve`: Default 0.5 ether.

##### Variables with **no initial value**: None.

#### **RocketDAOProtocolSettingsDeposit.sol**
##### Variables with **default settings**:
- `deposit.minimum`: Default 0.01 ether.
- `deposit.pool.maximum`: Default 16 ether.
- `deposit.assign.maximum`: Default 8 ether.
- `deposit.fee`: Default 0.1 ether.

##### Variables with **no initial value**:
- `deposit.assign.socialised.maximum`.

#### **RocketDAOProtocolSettingsInflation.sol**
##### Variables with **default settings**:
- `rpl.inflation.interval.rate`: Default 5%.
- `rpl.inflation.interval.start`: Default 0.

##### Variables with **no initial value**: None.

#### **RocketDAOProtocolSettingsMinipool.sol**
##### Variables with **default settings**:
- `minipool.launch.timeout`: Default 2 days.
- `minipool.maximum.count`: Default 100.

##### Variables with **no initial value**:
- `minipool.user.distribute.window.length`.

#### **RocketDAOProtocolSettingsNetwork.sol**
##### Variables with **default settings**:
- `network.consensus.threshold`: Default 0.51 ether.
- `network.submit.balances.frequency`: Default 1 day.
- `network.submit.prices.frequency`: Default 1 day.
- `network.node.fee.minimum`: Default 0.01 ether.
- `network.node.fee.target`: Default 0.1 ether.
- `network.node.fee.maximum`: Default 0.2 ether.
- `network.node.fee.demand.range`: Default 10%.

##### Variables with **no initial value**:
- `network.reth.collateral.target`.

#### **RocketDAOProtocolSettingsRewards.sol**
##### Variables with **default settings**:
- `rewards.claims.periods`: Default 7 days.

##### Variables with **no initial value**:
- `rewards.claims.group.amount` (e.g., `rocketClaimTrustedNode`, `rocketClaimDAO`, `rocketClaimNode`).

#### **RocketDAOProtocolSettingsSecurity.sol**
##### Variables with **default settings**:
- `members.quorum`: Default 0.51 ether.
- `proposal.vote.time`: Default 3 days.
- `proposal.execute.time`: Default 1 day.
- `proposal.action.time`: Default 1 day.

##### Variables with **no initial value**:
- `members.leave.time`.

---

### **RocketDAOProposal.sol**
##### Variables with **no initial value**:
- Proposal-related settings, such as vote requirements, execution windows, or timeouts, may need explicit initialization.

# RocketTokenDummyRPL Smart Contract

## Purpose
`RocketTokenDummyRPL` Dummy Rocket Pool Token (RPL) contract (do not deploy to mainnet). Mimics the behavior of an ERC20 token, providing functionalities such as minting, transferring, and storing tokens while respecting a capped total supply.

I am unsure at this time how it interacts with the Rocket Pool Protocol
---

## Key Features
1. **Token Properties**:
   - **Decimals**: Fixed at 18.
   - **Total Supply Cap**: 18.5 million tokens (enforced at `18.5 * 10^6 * 10^18`).

2. **Inheritance**:
   - Inherits from `ERC20` for standard ERC20 token functionality.
   - Inherits from `Ownable` for access control, limiting sensitive functions to the contract owner.

3. **Minting Mechanism**:
   - Allows the owner to mint new tokens up to the total supply cap.

4. **SafeMath Library**:
   - Utilized for secure arithmetic operations to prevent overflow and underflow errors.

5. **Events**:
   - Emits a `MintToken` event to log token minting activities.

---

## Architecture
- **Parent Contracts**:
  - `ERC20`: Provides core token functionalities (transfer, balance management, etc.).
  - `Ownable`: Grants ownership-based access control.

- **Libraries**:
  - `SafeMath`: Ensures secure mathematical computations.

- **External Dependencies**:
  - OpenZeppelin's `ERC20` and `Ownable` contracts.

---

## Important Functions
1. **Constructor**:
   - Sets the token name ("Rocket Pool Dummy RPL") and symbol ("DRPL").
   - Accepts a `_rocketStorageAddress` parameter for integration with other Rocket Pool systems.

2. **Mint**:
   - Allows the owner to mint tokens for a specified address, ensuring the total supply cap is not exceeded.

   ```solidity
   function mint(address _to, uint256 _amount) external onlyOwner {
       require(totalSupply().add(_amount) <= totalSupplyCap, "Exceeds supply cap");
       _mint(_to, _amount);
       emit MintToken(msg.sender, _to, _amount);
   }

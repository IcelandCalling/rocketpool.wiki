# RocketDAONodeTrusted Contract 

# Functions to Configure During Bootstrap Mode in `RocketDAONodeTrusted`

Below is a list of functions in the `RocketDAONodeTrusted` contract that require configuration during **bootstrap mode**:

## 1. `bootstrapMember`
- **Description:** Adds a new member to the DAO.
- **Parameters:**
  - `_id`: A unique identifier for the new member.
  - `_url`: Metadata URL for the member (e.g., a node status or information URL).
  - `_nodeAddress`: The Ethereum address of the node to be added.
- **Purpose:** Initialize the DAO with its initial members.

---

## 2. `bootstrapSettingUint`
- **Description:** Configures a `uint256` setting in the DAO.
- **Parameters:**
  - `_settingContractName`: The name of the contract where the setting resides (e.g., `rocketDAONodeTrustedSettingsMembers`).
  - `_settingPath`: The path to the specific setting.
  - `_value`: The new value to be set.
- **Purpose:** Set numeric governance parameters, such as the RPL bond amount.

---

## 3. `bootstrapSettingBool`
- **Description:** Configures a `bool` setting in the DAO.
- **Parameters:**
  - `_settingContractName`: The name of the contract where the setting resides.
  - `_settingPath`: The path to the specific setting.
  - `_value`: The new boolean value to be set.
- **Purpose:** Enable or disable certain features of the DAO.

---

## 4. `bootstrapUpgrade`
- **Description:** Upgrades contracts or their ABIs during bootstrap mode.
- **Parameters:**
  - `_type`: The type of upgrade (`"upgradeContract"`, `"addContract"`, `"upgradeABI"`, or `"addABI"`).
  - `_name`: The name of the contract or ABI being upgraded or added.
  - `_contractAbi`: The ABI for the contract (if applicable).
  - `_contractAddress`: The address of the new contract (if applicable).
- **Purpose:** Initialize or update contracts required by the DAO.

---

## 5. `bootstrapDisable`
- **Description:** Disables bootstrap mode permanently.
- **Parameters:**
  - `_confirmDisableBootstrapMode`: A boolean value that must be set to `true` to confirm the action.
- **Purpose:** Finalize the bootstrap phase and transition the DAO to decentralized governance.

---

## Purpose of These Functions
These functions are designed to allow the **guardian** to configure the DAO fully before handing over control to decentralized governance. By using these functions, the guardian can:
- Add initial DAO members.
- Set critical parameters (e.g., quorum requirements, bond amounts, or voting thresholds).
- Deploy or upgrade the necessary contracts.
- Finalize the bootstrap phase when the DAO is ready to operate independently.

Once bootstrap mode is disabled, the ability to make changes will be governed by the proposal and voting mechanisms of the DAO.

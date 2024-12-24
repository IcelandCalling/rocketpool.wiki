## Bootstrap Mode:

- Initial members and settings must be configured during bootstrap mode by guardians.
- Use functions in `RocketDAONodeTrusted.sol` to add members, update settings, or disable bootstrap mode when ready.
   - This is used to initialize the DAO with its first set of members.


### Parameters:
- _id: A unique identifier for the new member (e.g., "Node1").
- _url: A URL associated with the member, typically pointing to the node's metadata.
- _nodeAddress: The Ethereum address of the node to be added as a member.

### Conditions:
- The caller must have the `guardian` role.
- The DAO must be in `bootstrap mode`.
- The node address must be a registered node within the Rocket Pool network.


- [Guardian](./Guardian.md)

- Privileged role with specific authority during the initial or transitional phases of the DAO's operation

## RPL Bond Configuration:

- Set the required RPL bond amount using the relevant settings interface before members can join.
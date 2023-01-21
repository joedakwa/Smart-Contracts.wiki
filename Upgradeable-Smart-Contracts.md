## Creating Upgradable Smart Contracts

#### In this documentation, we discover the various ways in which we can make our Smart Contracts upgradeable.

We will now consider the steps and options to create an upgradable Smart Contract that we can deploy to the Blockchain. 
Smart contracts on Ethereum are self-executing programs that run in the Ethereum Virtual Machine (EVM). These programs are immutable by design, which prevents any updates to the business logic once the contract is deployed.

While immutability is necessary for trustlessness, decentralization, and security of smart contracts, it may be a drawback in certain cases. For instance, immutable code can make it impossible for developers to fix vulnerable contracts. Due to the ongoing due dilligence of development surrounding Smart Contracts, there are now several methodologies to implement upgradability. (Please see below).

---
## Manual Upgrade

* Creating multiple versions of a smart contract and migrating state (i.e., data) from the old contract to a new instance of the contract.
 
 
| Pros    | Cons |
|:----------:|-------------|
| Contract migration is a relatively straightforward and safe measure for upgrading smart contracts without breaking user interactions. | However, manually migrating user storage and balances to the new contract is time-intensive and can incur high gas costs. |


 ---
 ## Data Separation
 
* Creating separate contracts to store business logic and state.

| Pros    | Cons |
|:----------:|-------------|
| The data separation pattern is arguably easier to implement compared to contract migration | You'll have to manage multiple contracts and implement complex authorization schemes to protect smart contracts from malicious upgrades |

 ## Proxy Patterns

* Using proxy patterns to delegate function calls from an immutable proxy contract to a modifiable logic contract.


| Pros    | Cons |
|:----------:|-------------|
| Proxy patterns are a popular method for upgrading smart contracts because they eliminate the difficulties associated with contract migration. | However, proxy patterns are more complicated to use and can introduce critical flaws, such as function selector clashes, if used improperly. |

 ## Stategy Pattern

* Creating an immutable main contract that interfaces with and relies on flexible satellite contracts to execute specific functions.

| Pros    | Cons |
|:----------:|-------------|
| Using this pattern affords you the opportunity to introduce limited changes to a smart contract without affecting the core infrastructure | The main drawback is that this pattern is mostly useful for rolling out minor upgrades. Also, if the main contract is compromised (e.g., via a hack), you cannot use this upgrade method. |

## Diamond Pattern
 
* Using the diamond pattern to delegate function calls from a proxy contract to logic contracts.

| Pros    | Cons |
|:----------:|-------------|
| It allows you to upgrade a small part of the contract without changing all of the code. | Doesn't allow for all of the contract deployed to be changed. |

   
   ---
   
   ## Overview of Advantages and Disadvantages of Upgradeable Smart Contracts

| Pros    | Cons |
|:----------:|-------------|
| A smart contract upgrade can make it easier to fix vulnerabilities discovered in the post-deployment phase. | Upgrading smart contracts negates the idea of code immutability, which has implications for decentralization and security.
| Developers can use logic upgrades to add new features to decentralized applications.| Users must trust developers not to modify smart contracts arbitrarily.|
| Smart contract upgrades can improve safety for end-users since bugs can be fixed quickly. | Programming upgrade functionality into smart contracts adds another layer of complexity and increases the possibility of critical flaws.
| Contract upgrades give developers more room to experiment with different features and improve dapps over time. | The opportunity to upgrade smart contracts may encourage developers to launch projects faster without doing due diligence during the development phase.
| Developers can test "white hat" methodologies by writing contracts to interact with other contracts to expose vulnerability and change if required. | Insecure access control or centralization in smart contracts can make it easier for malicious actors to perform unauthorized upgrades.

### Further Considerations

Use secure access control/authorization mechanisms to prevent unauthorized smart contract upgrades, especially if using proxy patterns, strategy patterns, or data separation. An example is restricting access to the upgrade function, such that only the contract's owner can call it.

Upgrading smart contracts is a complex activity and requires a high level of dilligence to prevent the introduction of vulnerabilities.

Reduce trust assumptions by decentralizing the process of implementing upgrades. Possible strategies include using a multi-sig wallet contract to control upgrades, or requiring members of a DAO to vote on approving the upgrade.

Be aware of the costs involved in upgrading contracts. For instance, copying state (e.g., user balances) from an old contract to a new contract during contract migration may require more than one transaction, meaning more gas fees.

Consider implementing timelocks to protect users. A timelock refers to a delay enforced on changes to a system. Timelocks can be combined with a multi-sig governance system to control upgrades: if a proposed action reaches the required approval threshhold, it doesn't execute until the predefined delay period elapses.

Timelocks give users some time to exit the system if they disagree with a proposed change (e.g., logic upgrade or new fee schemes). Without timelocks, users need to trust developers not to implement arbitrary changes in a smart contract without prior notice. The drawback here is that timelocks restrict the ability to quickly patch vulnerabilities.

### RESOURCES

Please refer to the [Ethereum guides](https://ethereum.org/en/developers/docs/smart-contracts/upgrading/).

## Proxy Pattern - Upgradeable Smart Contract Method

As a business, we have decided to opt in for the Proxy Pattern methodology to upgrade our Smart Contracts. This will allow for all future Smart Contract composition to work in conjunction with the upgradeable format. 

* Proxy Pattern - It will elimniate the need for manual contract migration, which is more costly and time consuming.
* Proxy Admin Contract Address - This is the individual who has the authority to upgrade Smart Contracts. Proxy Admin Contract Addresses are created once we have written the migration logic and deployed that logic to a local environment or testnet.
* Multiple Contract Versions - If and when we decide to make changes, fix bugs, add new features or mitigate security risks, we will create new contract versions.


![image](https://user-images.githubusercontent.com/57464255/203836382-4e0e34a7-6407-4307-b188-acdb96009dd3.png)


Please refer to the [OpenZeppelin Proxy guides](https://docs.openzeppelin.com/upgrades-plugins/1.x/proxies#upgrading-via-the-proxy-pattern).
 
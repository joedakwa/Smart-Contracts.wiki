## Deploy Celo Smart Contract

Time to complete: 60 mins (2-5 days of background running)

Space Required on HD: 16GB (approx)

***

This repository is a local copy of the celo implementation of geth client. Following the guidance at:

[Official Celo Documentation](https://docs.celo.org/integration/general)

---

### Getting Started

#### In this tutorial, we are going to look at deploying a simple HelloWorld Smart Contract to Alfa Jores (CELO TESTNET)

#### Clone the Official Celo Project Locally

```shell
git clone https://github.com/celo-org/celo-blockchain
```

#### Make the Celo Geth Binary

```shell
make geth
```

#### Connect to Alfajores Test Network and Expose for Console

```shell
./build/bin/geth --alfajores --http --http.api "personal,eth,web3,net,network" --allow-insecure-unlock
```

#### Connect to Console on Default Port

```shell
./build/bin/geth attach http://127.0.0.1:8545
```

---

### Alfajores Celo Account

#### Create New Account

Create a new account using [Go Account Management](https://geth.ethereum.org/docs/dapp/native-accounts).

> :warning: Caution: Keep password safe and secure :warning:

```shell
./build/bin/geth --alfajores account new
```

#### Fund Account for Free

Take a copy of the public address created from the account above and visit Faucet to fund your account:

> [Celo Alfajores Faucet](https://celo.org/developers/faucet)

#### View Transaction

Take your public address and visit chain explorer to view your transactions:

> [Celo Alfajores Explorer](https://explorer.celo.org/alfajores/)

### Syncing Node

The node will take several days to sync fulling.

#### Check Progress

Leave the console and node running and check progress with command in the console:

```shell
eth.syncing
```

Output will be as below with currentBlock denoting local progress and highestBlock target progress. When they matched syncing is complete.

```javascript
{
    currentBlock: 14102780,
        highestBlock: 14145817,
        knownStates: 8503384,
        pulledStates: 8503384,
        startingBlock: 14102494
}
```

---

### Console Commands

Get all accounts:

```shell
eth.accounts
```

Get first account:

```shell
eth.account[0]
```

Get balance of first account (will return 0 until sync complete):

```shell
eth.getBalance(eth.accounts[0])
```

---

### Smart Contract Deployment

#### Configuration

This repository contains reference setup and functioning smart contract to deploy. Clone this repo or set up your own complete the following:

### Make a local project:

```
mkdir smart-contract-walkthrough
cd smart-contract-walkthrough
```

### Initialise truffle Project:

```shell
truffle init
```

### Configure truffle-config.js:

Uncomment the section which allows the localhost and port 7545 to connect on _any_ network:

```javascript
  networks: {
  // Useful for testing. The `development` name is special - truffle uses it by default
  // if it's defined here and no other network is specified at the command line.
  // You should run a client (like ganache, geth, or parity) in a separate terminal
  // tab if you use this network and you must also set the `host`, `port` and `network_id`
  // options below to some value.
  //
  development: {
    host: "127.0.0.1",     // Localhost (default: none)
            port: 7545,            // Standard Ethereum port (default: none)
            network_id: "*",       // Any network (default: none)
  }
```

Or configure access for the Aflajores network alone. Alfajores test network id is 44787.

Network ID's for all chains can be found at [Chainlist](https://chainlist.org/).

```javascript
  networks: {
  // Useful for testing. The `development` name is special - truffle uses it by default
  // if it's defined here and no other network is specified at the command line.
  // You should run a client (like ganache, geth, or parity) in a separate terminal
  // tab if you use this network and you must also set the `host`, `port` and `network_id`
  // options below to some value.
  //
  alfajores: {
    host: "localhost",
            port: 8545,
            network_id: 44787,
            gas: 4700000
  }
```

---

### Create HelloWorld Smart Contract

Create a simple HelloWorld smart contract in Solidity by using the below template. You will need to save this file as "HelloWorld.sol" in the contracts folder. (.sol is a solidity file).

```solidity
pragma solidity >=0.4.25 <0.9.0;
// SPDX-License-Identifier: MIT 

contract HelloWorld {

function hello() public pure returns (string memory){
return 'Hello World';
}

}
```
### Create your tests

Its important to test your Smart Contracts to ensure that they do what they're supposed to do. You can do this in the "test" folder and name the test "HelloWorld.test.js". Please use the below boilerplate tests:
```javascript
const HelloWorld = artifacts.require('HelloWorld')

contract('HelloWorld', () => {

    it('should return hello world', async() => {
        const helloWorld = await HelloWorld.deployed();
        const result = await helloWorld.hello();
        assert(result === 'Hello World');
    });
});
```

### Testing your Smart Contract

Please use the below command: 
```javascript
truffle test
```

---

### Desired Result

```
Using network 'development'.


Compiling your contracts...
===========================
> Everything is up to date, there is nothing to compile.


  Contract: HelloWorld
    ✔ should return hello world (249ms)


  1 passing (339ms)

```
### Reconnecting your GETH node

Make sure your node is running, if not, return to the Celo-Blockchain project node console and the following command: 
```javascript
build/bin/geth --alfajores --http --http.api "personal,eth,web3,network,net" --allow-insecure-unlock
```

---

### Unlock Personal Account

Return to the Celo-Blockchain project console and type in the following command. This will prompt you to input your password you created previously in the "Alfajores Celo Account" instructions listed at the beginning of this tutorial.
```javascript
personal.unlockAccount(eth.accounts[0], null, 1200)
```

Now type in "exit" to leave the console. This is important before we deploy our contracts. 

---

### Truffle Migrate

Now we must deploy our Smart Contract. Please enter the following into the CLI:

```javascript
truffle migrate --reset --compile-all --network alfajores
```
---
### Desired Result


```
Compiling your contracts...
===========================
> Compiling ./contracts/HelloWorld.sol
> Compiling ./contracts/Migrations.sol
> Artifacts written to /home/joedakwa/Stabiliti/HelloWorld/build/contracts
> Compiled successfully using:
   - solc: 0.8.15+commit.e14f2714.Emscripten.clang


Starting migrations...
======================
> Network name:    'alfajores'
> Network id:      44787
> Block gas limit: 35000000 (0x2160ec0)


1_initial_migration.js
======================

   Deploying 'HelloWorld'
   ----------------------
   > transaction hash:    0x60a7176349a0199fa91a7f001546a57604ce968a6f6feb72a78009a5bd12aa72
   > Blocks: 1            Seconds: 4
   > contract address:    0xdbEd399f3351231783Eb25bdE637ba02b51E9B3e
   > block number:        14271743
   > block timestamp:     1666721615
   > account:             0x1B1fECCC011e89fA5Ce3b7c1ed1574CBeF543D3E
   > balance:             0.999648857
   > gas used:            135055 (0x20f8f)
   > gas price:           2.6 gwei
   > value sent:          0 ETH
   > total cost:          0.000351143 ETH

   > Saving artifacts
   -------------------------------------
   > Total cost:         0.000351143 ETH

Summary
=======
> Total deployments:   1
> Final cost:          0.000351143 ETH
```
#### :tada:	Congratulations :tada:	 
Your smart contract has now been deployed to Alfajores testnet. You can check the deployment status on the testnet block explorer by typing in your contract address in the top right hand corner, in the search bar. [Go to Alfajores testnet](https://explorer.celo.org/alfajores/).

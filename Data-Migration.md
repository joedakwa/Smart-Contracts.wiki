### Migration Process

#### In this section, I cover the methodology surrounding Data Migration and why its important to think about this prior to creating your projects.

* Write a function in the new contract that reads data from the old contract, using the appropriate functions and parameters.
* Write a function in the new contract that stores the data from the old contract, using the appropriate functions and parameters.
* Write a function in the new contract that checks if the data has already been migrated, and only performs the migration if it hasn't been done yet.
* Write a function in the new contract that allows the user to manually trigger the migration of data from the old contract.

#### For example
```
function migrateData(address oldContractAddress) {

  // Retrieve the data from the old contract

  ERC721 oldContract = ERC721(oldContractAddress);
  uint256[] tokenIds = oldContract.getAllTokenIds();
  for (uint256 id in tokenIds) {

    // Initialize the new contract with the data from the old contract

    string tokenUri = oldContract.tokenURI(id);
    ERC721 newContract = ERC721(msg.sender);
    newContract.initializeToken(id, tokenUri);
  }
}
```

### Other Considerations

To access data stored in a database from a smart contract on the Ethereum blockchain, you will need to use an external contract that can retrieve the data from the database and then pass it to the smart contract. This can be done by creating a separate contract that has the necessary logic to fetch the data from the database and then calling this contract from your smart contract. You can then use the data in your smart contract as you would any other piece of data.

### Data Extraction 



* Start by defining the contract that will be used to fetch data from the database. This contract should have a function that accepts the necessary parameters for fetching the desired data from the database, such as the database credentials and the query to execute.

* In this function, you can then use a library or framework that allows you to connect to and query a MySQL database from within a smart contract. For example, you could use the Truffle framework to connect to the database and execute the specified query.

* Once you have retrieved the data from the database, you can then pass it to the smart contract that will be storing the data. This can be done by calling a function on the smart contract and passing the data as arguments to the function.

* In the smart contract that is storing the data, you can then use the received data to update the contract's state or perform any other actions that are necessary.


Overall, the key to accessing data from a database in a smart contract is to use an external contract that can fetch the data and then pass it to the smart contract for storage and use. This allows you to keep the smart contract self-contained and focused on storing and manipulating data, while the external contract handles the more complex tasks of retrieving data from the database.

### Using Truffle to extract data from Database

To use the Truffle framework to connect to a MySQL database and execute a query, you will need to follow these steps:

First, you will need to install the Truffle framework and the necessary dependencies on your development machine. This typically involves running the following command:

```
npm install -g truffle
```

Next, you will need to create a new Truffle project using the truffle init command. This will create a new directory with the necessary structure and files for your project.

Within your Truffle project, you will need to install the MySQL library or framework that will be used to connect to and query the database. For example, you could use the mysql2 library, which can be installed using the following command:

```
npm install mysql2
```

Once you have installed the MySQL library, you can then create a new contract that will be used to fetch data from the database. This contract should include a function that accepts the necessary parameters for connecting to the database and executing the query.

Within this function, you can then use the MySQL library to connect to the database and execute the specified query. For example, you could use the following code to connect to the database and retrieve all rows from a table named "my_table:"

```
const mysql = require('mysql2/promise');
const connection = await mysql.createConnection({
    host: 'localhost',
    user: 'root',
    password: 'my_password',
    database: 'my_database'
});
const [rows, fields] = await connection.query('SELECT * FROM my_table');
```

Once you have retrieved the data from the database, you can then pass it to the smart contract that will be storing the data. This can be done by calling a function on the smart contract and passing the data as arguments to the function.

### Example of Data Migration Flow:

[Database] --retrieve data--> [Old ERC721 Smart Contract]

[New Upgradeable Smart Contract with Initializer] <--deploy-- [Ethereum Blockchain]

[New Upgradeable Smart Contract with Initializer] --call initializer function with data as argument--> [Ethereum Blockchain]

[New Upgradeable Smart Contract with Initializer] <--store data in storage-- [Ethereum Blockchain]

#### Here is an example of what the new upgradeable smart contract would look like, without the logic functionality

```
pragma solidity ^0.6.0;

import "https://github.com/OpenZeppelin/openzeppelin-solidity/contracts/upgradeability/Initializable.sol";
import "https://github.com/OpenZeppelin/openzeppelin-solidity/contracts/math/SafeMath.sol";

// Import any other libraries or dependencies as needed

contract NewSmartContract is Initializable {
  using SafeMath for uint256;

  // Define your contract's variables and data structures here

  constructor() public {
    // Initialize your contract's variables and data structures here
  }

  function initialize(
    // Add the arguments for the data that you want to pass into the initializer function here
  ) public initializer {
    // Store the data passed into the initializer function in the contract's storage
  }

  // Add your contract's functions and logic here
}
```
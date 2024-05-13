# DApp Development with Events

In traditional applications, we often use logs to catch and depict what’s happening at a particular time. These logs are regularly used to debug applications, detect particular events, or notify the watcher of the logs that something occurred. These logs are very useful when writing or interacting with smart contracts. So, here we discuss how Ethereum works.

An **event** is an inheritable part of a smart contract. It stores the arguments passed in transaction logs during event emission. These transaction logs are stored on the blockchain and are accessible with the contract's address until the contract is present on the blockchain. Generated events are not accessible from within contracts.

# Querying Events

Let us see how we can use Ethers to listen to our contract events. Here, we will use the previous Dapp to generate certificates on the blockchain. Let us go through the steps to get the overall idea for this exercise:

1. Add an Event to the Contract.
2. Querying Events.

## Add an Event to the Contract

We will use the Certificate contract, from our Certificate DApp.

Now, we will add an `event` to the contract. Open '**Cert.sol**' and add a new `event`, which will be triggered whenever a new certificate is added to the system.

Just as shown below.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Cert {
    address admin;

    // Event declaration
    event Issued(string course, uint256 id, string grade);

    constructor() {
        admin = msg.sender;
    }

    modifier onlyAdmin() {
        require(msg.sender == admin, "Access Denied");
        _;
    }

    struct Certificate {
        string name;
        string course;
        string grade;
        string date;
    }

    mapping(uint256 => Certificate) public Certificates;

    function issue(
        uint256 _id,
        string memory _name,
        string memory _course,
        string memory _grade,
        string memory _date
    ) public onlyAdmin {
        Certificates[_id] = Certificate(_name, _course, _grade, _date);
        // Event emission
        emit Issued(_course, _id, _grade);
    }
}
```

Now, compile and deploy the updated contract. For that, we will run the Hardhat node using the following command:

```sh
npx hardhat node
```

Next, we need to compile our contract using the Hardhat framework. For that, we will run the following command on another terminal.

```sh
npx hardhat compile
```

Deploy the compiled contract to the simulated Ethereum network using the following command.

```sh
npx hardhat ignition deploy ./ignition/modules/Cert.js --network local
```

# Introduction to DApp Development

In this section, we will build an application to store certificates on the Ethereum blockchain. We aim to create a decentralized application for storing and distributing certificates to students who pass various courses.

We will use the technology stack: **Node.js** for server-side programming, **Express** for building APIs, **Solidity** for writing smart contracts, **Hardhat** as the contract deployment tool, and simulated Ethereum network. **Ethers.js** library will be used to communicate between the client-side and the blockchain network.

Let's first list all the steps we need to finish coding the Dapp.

* Design and write the smart contract.
* Code for the server side.
* Run the Hardhat node.
* Compile and Deploy the contract.
* Coding the server side to interact with the smart contract.

# What is Ethers.js?

**Ethers.js** is a JavaScript library used to communicate with the Ethereum blockchain and the contracts deployed in the network. Ethers work by communicating with the modules of the Ethereum client exposed by the JSON-RPC and Web Socket protocols. Ethers can also be used to communicate with the light Ethereum wallet MetaMask.

Modules available in Ethers:

* Providers: Used for connecting to the Ethereum network, providing a concise, consistent interface to standard Ethereum node functionality.
* Signers: Sign messages and transactions and send signed transactions to the Ethereum Network to execute state-changing operations.
* Contract: Allows a simple way to serialize calls and transactions to an on-chain contract and deserialize their results and emitted logs.
* Utilities: Module containing utility functions like conversions, encodings, etc.

# Playing with Ether.js

We will do a little exercise to understand how the Ethers.js library works. This exercise will show how to use ethers to interact with the Ethereum blockchain. Ethers can be utilized in frontends and backends to read data from the blockchain or make transactions.

The initial step is to include creating a Node.js project.

```sh
npm init -y
```

Install `ethers` package.

```sh
npm install ethers
```

Create an '**index.mjs**' file in the root directory. Import `ethers` package on top.

```js
import { JsonRpcProvider } from "ethers";
```

`JsonRpcProvider` is a class from `ethers` that can create a connection object with a designated node.

```js
const provider = new JsonRpcProvider("http://127.0.0.1:8545");
```

Before executing the file, we need a blockchain or a simulation running at the machine's **8545** port. We can achieve this by running a Geth node or a Hardhat simulated node.

We can call the `getSigner` from the `provider` to retrieve a signer in the blockchain. But this returns a Promise. Since we are using **ESM**, we can use top-level `await` to handle the Promise.

```js
const signer = await provider.getSigner();
```

We log the signer's address into the console for debugging.

```js
console.log("Address:", signer.address);
```

To view the balance of the address, we should add the following.

```js
const balance = await provider.getBalance(signer.address);

console.log("Balance:", balance);
```

To get the chain ID of the network, add the following lines to the script.

```js
const network = await provider.getNetwork();

console.log("Chain ID:", network.chainId);
```

To fetch the latest block number, use the following.

```js
const latestBlock = await provider.getBlockNumber();

console.log("Latest Block:", latestBlock);
```

Run the file using Node.js.

```sh
node index.mjs
```

Here's the full code.

```js
import { JsonRpcProvider} from "ethers";

const provider = new JsonRpcProvider("http://127.0.0.1:8545");

const signer = await provider.getSigner();
console.log("Address:", signer.address);

const balance = await provider.getBalance(signer.address);
console.log("Balance:", balance);

const network = await provider.getNetwork();
console.log("Chain ID:", network.chainId);

const latestBlock = await provider.getBlockNumber();
console.log("Latest Block:", latestBlock);
```

_**Note**: For more ethers APIs, you can refer to [ethers documentation](https://docs.ethers.org/v6/)._

# Smart Contract Deployment

Deployment is the process of storing a contract in the Ethereum blockchain, which can be executed later. Next, we can look at the steps for deploying a contract and what happens during this.

The steps included are:

1. Write the Smart Contract
2. Compile
3. Deploy

## 1. Write the Smart Contract

Let's write a simple Storage contract.

```solidity
// SPDX-License-Identifier: MIT

pragma solidity ^0.8.20;

contract Storage {

    string message;

    function store(string memory _message) public {
        message = _message;
    }

    function retrieve() public view returns (string memory) {
        return message;
    }

}
```

## 2. Compile

Now, just like we do in other languages, we need to compile this code; we use a library called solc (a JavaScript-based library), which will provide us with the output in a JSON formatted file, which will contain Name, MetaData, ByteCode, ABI, Assembly, etc.

The important ones among these are **Bytecode**, **ABI**, and **Assembly**.

The contract will be stored in the Ethereum network in the form of **Bytecode**.

## 3. Deploy

When we store the contract in the blockchain, Ethereum will store it and generate a pointer to the stored location, called the contract address; this process is known as contract deployment.

Now that the contract is deployed in the network, how do we interact with it? What we do is create a method call with the name of the function. But how do we know all these input/output parameters of the function that we want to call? We know where the contract is deployed via the contract address, but we can't just go there and look because it's stored as a bytecode that is only readable by the machine. Here is where the Application Binary Interface (ABI) comes into play. The ABI is a JSON formatted string that contains the signature of all the functions that are accessible to an Externally Owned Account. A signature means the name of the function and the details of the input-output parameters of that function.

Now we know how to create a method call, and we also know which contract to interact with using the contract address. So, we create the method call and interact with the contract that is deployed in the network in bytecode form.

Remember, when we compiled, we also got the assembly code equivalent for our Solidity source code. Now, what's the use of this?

In Ethereum, we need to pay a cost for executing a program, specifically for executing a set of instructions. The cost for the transaction is the sum of all these costs. This cost for each instruction is calculated based on Assembly code, there is a fixed cost defined by the Ethereum community for each instruction, like for STOP is 0, ADD is 3, MUL is 5, and it goes on. The cost will vary according to the complexity of a particular instruction.

Here is the [chart](https://docs.google.com/spreadsheets/d/1n6mRqkBz3iWcOlRem_mO09GtSKEKrAsfO7Frgx18pNU/edit#gid=0) of references prepared by the Ethereum community, this is also specified in [Ethereum Yellow Paper](https://ethereum.github.io/yellowpaper/paper.pdf).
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
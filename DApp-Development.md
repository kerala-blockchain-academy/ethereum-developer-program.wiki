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
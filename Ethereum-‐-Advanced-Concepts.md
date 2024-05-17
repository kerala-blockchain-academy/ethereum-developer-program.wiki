# Oracles

Blockchain creates a restricted system environment which is separated from the real world. Smart contracts can only passively receive the data into the chain but cannot actively obtain the data out of the chain. A large number of blockchain use cases are based on retrieving and storing real-time data: like location, temperature, price, quantity, quality etc. For this, we need specific services that can feed real-time data onto smart contracts. They are termed Oracles.

Oracle is comprised of an entire system that collects off-chain data, verifies it, and transmits it to smart contracts on the blockchain. An oracle may consist of three elements.

[image]

The data source can be a sensor (measuring temperature, humidity, etc.), a Web Application Programming Interface (which provides access to data recorded in other off-chain applications like stock markets and crypto exchanges), manual data entry, etc. They are considered trusted data sources. The oracle nodes (service) collect data from the data source, certify accuracy, and convey reliable data to the smart contract. It can be a node, a group of nodes or any trusted environment. A smart contract in the blockchain will have a code that governs the processing based on input data.

These three parts may not exist separately from each other. Oracles are classified based on these entities and their tasks.

## Types of Oracles

* **Data Source**: Depending on the external data source, oracles can be classified into hardware, software, and human. Hardware oracles use specific devices like sensors and scanners to gather data. Software oracles use programmed interfaces to collect data like schedules, price data and exchange rates. Human oracles refer to the manual entry of data.

* **Trust Model**: The number of nodes in the oracle network defines the trust model of an oracle. A centralised oracle may be depending on a single source, whereas a decentralised oracle gathers data from multiple sources and reaches a decision based on a consensus mechanism. Provable and Town Crier are centralised oracles. Chainlink is a decentralised oracle which acquired Town Crier.

* **Design Pattern**: Oracles can be designed in a request-reply setup, where the smart contract initiates a request serviced by an off-chain element. In a publish-subscribe design pattern, an oracle keeps track of fluctuating data like market prices, temperature etc. Updated data will be broadcasted to its subscribers. The immediate-read pattern is helpful in quick response scenarios like academic certificates or dial codes.

* **Interactions with external data sources**: Interactions can be classified as inbound or outbound. Inbound oracles feed data from external sources to the blockchain (like reading input data from a sensor and storing it in the blockchain). In contrast, outbound oracles allow smart contracts to deliver data to the external world (like sending a notification once a blockchain payment is received).

## Oracle Implementation

### The Oracle Problem

The consensus mechanism is responsible for the trustless data on the blockchain, which confirms their reliability. At the same time, Oracles skip the consensus mechanism and get the privilege of inserting arbitrary data on the blockchain. Since oracles operate separately from the blockchain, they do not guarantee the decentralisation, immutability and transparency of the blockchain environment.

Thus the inclusion of oracles may make blockchain adoption risky for specific real-world scenarios. The centralization of oracles raises the Oracle Problem which brings the puzzle between efficiency and decentralization when oracles fetch real-world events data from external data sources . As a solution Decentralized Oracle Network concept emerged. Chainlink is an example for this.

We can communicate with Oracle in two ways

* Reference Data Method
* Request Receive Method 

First, we are going to familarize REFERENCE DATA Method. In this method, a smart contract present inside the blockchain will act as a reference point. This on-chain reference contract in blockchain, will get data updates from an off-chain oracle program. This program will collect information from an external API and populate the information into the on-chain reference contract.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract OracleV1 {
    string public ethPrice;

    function setethPriceData(string memory _ethPrice) public {  //function to set the price value
        ethPrice = _ethPrice
    }
}
```

`OracleV1` is the on-chain contract. Here, this contract will act as a reference point for other contracts in the blockchain to get real-time ether status.

Here `setethPriceData` is the function used to update the ether value in USD, which is stored as a state variable `ethPrice`. Here `ethPrice` is declared as `public`, so by default, it acts as a getter function.

```js
import "dotenv/config";
import axios from "axios";
import {abi,instance} from "./app.js";
const timer = ms => new Promise(res => setTimeout(res, ms));

initOracle();

async function initOracle () {
    while (true) {
        let data1 = await axios.get("https://minapi.cryptocompare.com/data/pricefsym=ETH&tsyms=BTC,USD,EUR") // axios to get a value from an API
        let usd = JSON.stringify(data1.data.USD); // store the value of ether in usd
        console.log("Read Data from truth point, USD rate is:", usd)
        
        let txnReceipt = await instance.setethPriceData(usd); // call the setethPriceData to set the updated value. 
        
        console.log(txnReceipt);
        console.log("Updated on-chain oracle contract");

   	await timer(30000); // to repeat the function on regular intervals
    }
}
```
# Ethereum World Computer

Ethereum is renowned as the world's first programmable blockchain that utilizes blockchain technology to sustain a decentralized network. Within its framework, Ethereum securely stores computer code vital for enabling tamper-proof applications.

![](https://github.com/ananthanir/ethereum-developer-program/blob/main/assets/images/ewc.png?raw=true)


Ethereum World Computer denotes the blockchain network formed by connecting the individual nodes spread across the globe. The blockchain ledger is equipped to store smart contracts (computer programs). Whenever a smart contract is deployed (installed on the blockchain), each node in the network also gets a copy of the smart contract. If someone tries to invoke a function in the smart contract, this information is passed to all the nodes in the network. Each node can independently execute the function with the given input in their local copy of the smart contract and verify the result. The function invocations and their results are recorded as transactions on the blockchain ledger. 

Maintaining such a decentralized computer has some challenges, which are also known as the key properties of Ethereum World Computer.
* Determinism
* Isolation
* Terminability

## Determinism

Any operation or program in Ethereum should give the same output to a given set of inputs in any two distinct blockchain nodes. If a function is invoked, and each node in the network gets a different answer, the nodes may not be able to reach a consensus regarding the outcome of the operations. As a result, there will be an inconsistency regarding the ledger entry. 


## Isolation

Being a public network, anyone can deploy smart contracts in Ethereum. If such programs contain malicious code, it may hamper the whole network. An alternative situation may arise if any program running in a node adversely affects the Ethereum network. Thus an isolated environment is required for secure functioning of Ethereum.

## Terminability

Being self-executing programs, there is no way to intervene and stop a smart contract from execution. If the code contains an infinite loop, all the nodes attempting that specific code may also get trapped in an endless loop, which would eventually cause the Ethereum network to come to a halt. 

Ethereum has an inbuilt execution environment called Ethereum Virtual Machine (EVM) to enforce determinism and isolation. Ethereum smart contracts are coded using high-level domain-specific languages such as Solidity, and they are executed on the EVM which has only a limited instruction set which supports only deterministic operations. The EVM executes smart contracts in an isolated environment which doesn't have direct access to the network, data or any other processes. A fee-meter mechanism is used to ensure program terminability. Each basic instruction in a smart contract has an estimated effort (gas) assigned to it. Consequently, each transaction execution has an associated fee corresponding to the total effort required. This pre-paid fee is represented in Ethereum’s native currency- ether. The execution stops when the cost exceeds the pre-paid fee.

To ensure the above properties, it is critical for a contract to be kept isolated in a sandbox to save the entire ecosystem from any negative effects. This sandbox environment is called an Ethereum Virtual Machine.

# Ethereum Virtual Machine (EVM)

The Ethereum Virtual Machine (EVM) is the runtime environment for smart contracts in Ethereum. It provides an execution platform for smart contracts and facilitates interactions with the Ethereum network. The EVM is implemented as a sandboxed environment, thereby allowing the execution of smart contracts in a deterministic and isolated setup.
Ethereum is much beyond a decentralized ledger, it's a transaction-based state machine. The state can be defined as the value of the parameters of a system at a specific time. Ethereum’s world state is represented by the status of all the accounts, represented as a mapping of Ethereum addresses (160-bit values) to accounts. Any network participant can initiate a transaction which may cause a state change. The other participants of the Ethereum network verify, validate and execute the transaction and finally, this state change is committed and propagated throughout the entire network. The world state is persistent. Ethereum also has a violatile machine state, which may vary from block to block according to a set of rules defined by EVM.

The data elements in EVM are
* A virtual ROM which is immutable for storing the EVM code- the binary equivalent of Ethereum smart contracts.
* The machine state is stored in volatile memory and every location is explicitly initialized to zero.
* The world state is stored in a permanent storage.  

EVM provides three storage areas:  

1. **Storage**:  Storage area indicated by each account. It stores the contract state variables. This location is allocated during the creation time of a smart contract.
2. **Memory**: The memory area holds temporary variables. Memory is only accessible at the time of contract execution and contents get removed between calls.
3. **Stack**: Stack location used for storing intermediate values in computations. Stack doesn't persist after contract execution. EVM stack can hold 1024 items, each of size 256-bit.

### Ethereum as a transaction-based state machine
When a smart contract code is executed, the EVM updates the Ethereum state by computing valid state transitions as defined by the Ethereum protocol. 
When a transaction requires the execution of smart contract code, the Ethereum Virtual Machine (EVM) initializes the data associated with the block being generated and the specific transaction. Here, Read-Only Memory (ROM) loads the code of the specific smart contract, resetting the program counter to zero. Furthermore, the storage from the contract account is loaded into storage while the memory is initialized with zeros. The gas available is set to the amount of gas paid by the transaction sender. While execution, EVM pushes the data and operands into a stack and pops them occasionally to perform operations. As code execution progresses, the gas is reduced according to the cost of the required operations. If the gas hits 0, the execution will be halted. Otherwise if the execution completes successfully, the remaining gas will be sent back to the sender, the world state will be updated to reflect the state changes.  

## Gas 
The term 'Gas' implies the unit that measures the computational effort required to execute specific operations in Ethereum. Similar to electricity measurement in ‘Units’, and fuel consumption measurement in ‘Litres’, computational effort in Ethereum is measured as ‘Gas’. Once the effort is measured in gas, the fee for those specific units of gas is calculated in Ether, the native cryptocurrency of Ethereum.
Setting a fee for transaction executions prevents malicious actors from spamming the network. It also helps to prevent accidental infinite loops and encourages developers to create optimized code for execution in the EVM. In any case, the unused gas will be returned to the user.
Gas fees are usually represented in wei, the smallest denomination of Ether.

## Ether
Ether (ETH) is the native currency of Ethereum. Ether is a metric unit that has different denominations. The smallest denomination or base unit is known as Wei. The denominations are named after the names of people who played important roles in the evolution of computer science and crypto-economics.

## Ethereum Account
An Ethereum account is an entity that can hold an ether balance, or send it to another account on the Ethereum blockchain network. There are two types of Ethereum accounts: Externally Owned Accounts (EOAs) and Contract Accounts. An account is recorded in the blockchain state when it receives ether (ETH) or gets associated with a deployed contract code.  

**Externally Owned Accounts  (EOA)**

* EOA can be created at no cost.
* Each EOA is controlled by a specific private key.
* They have no code associated with them.
* They can initiate a transaction- an ether transfer or contract execution.
* Only ether transfer can occur between EOAs.

**Contract Accounts**

* Contract accounts can be created via a special Ethereum transaction which has an associated cost.
* Contract accounts are controlled by contract code logic.
* They can only send transactions in response to another transaction.
* They have an associated code.
* Contract code execution is triggered by transactions received from other contracts or externally owned accounts.

Both account types can  

* Receive, hold and send ETH and tokens.
* Interact with deployed smart contracts.
Ethereum contracts are live inside the Ethereum Virtual Machine, always executing a particular part of code when triggered by a transaction from an Externally Owned Account.

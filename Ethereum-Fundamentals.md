# Ethereum World Computer

Ethereum is renowned as the world's first programmable blockchain that utilizes blockchain technology to sustain a decentralized network. Within its framework, Ethereum securely stores computer code vital for enabling tamper-proof applications.

![](https://github.com/ananthanir/ethereum-developer-program/blob/main/assets/images/chapter-1/1-ewc.png?raw=true)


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

<img src="https://raw.githubusercontent.com/ananthanir/ethereum-developer-program/a08037bd48b290183ba7458efd9ecfc53f411dd3/assets/images/chapter-1/2-evm-architecure%20.svg?token=AGEM5IF2R7F6MA5HT45XB5TGHNJLM" width="900" >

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

| Unit                | Wei Value  | Wei                               |
| ------------------- | ---------- | --------------------------------- |
| wei                 | 1 wei      | 1                                 |
| Kwei (babbage)      | 1e3 wei    | 1,000                             |
| Mwei (lovelace)     | 1e6 wei    | 1,000,000                         |
| Gwei (shannon)      | 1e9 wei    | 1,000,000,000                     |
| microether (szabo)  | 1e12 wei   | 1,000,000,000,000                 |
| milliether (finney) | 1e15 wei   | 1,000,000,000,000,000             |
| ether               | 1e18 wei   | 1,000,000,000,000,000,000         |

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

### Address Generation

<img src="https://github.com/ananthanir/ethereum-developer-program/blob/main/assets/images/chapter-1/3-account-generation.png?raw=true" width="600" >

In the case of externally owned accounts, the address is derived from the [public key](https://en.wikipedia.org/wiki/Digital_Signature_Algorithm), which is, in turn, derived from the [private key](https://en.wikipedia.org/wiki/Digital_Signature_Algorithm). The public key is similar to a bank account number, and the private key is similar to the secret PIN. The private key provides access to the account the same way a secret PIN does for the bank account. Ethereum uses elliptic curve cryptography which is a type of public key (asymmetric) cryptography to create the public-private key pair. A private key is just a randomly picked 256-bit number. The public key is calculated from the private key using elliptic curve multiplication, a function which is practically irreversible. EOA addresses are derived from the last 20 bytes of the Keccak-256 hash of the public key. EOAs are also termed user accounts, as these are controlled by users who own the private key.

The address of contract accounts are derived from the sender’s address (who has deployed the contract) and the nonce value associated with the sender address.

Ethereum accounts have four fields  

* **nonce** - is a counter used to keep track of the number of transactions sent from a particular account address. This ensures that transactions are only processed once. In the case of a contract account, this value keeps track of the number of contracts created by the account.
* **balance ** - the amount of Ether owned by the address, which is always specified in Wei. Wei is the smallest denomination of Ether (ETH). And 1e+18 wei is one Ether.
* **codeHash ** - refers to the hash of the code associated with an account in the Ethereum Virtual Machine. Contract accounts are the ones that have value in the codeHash field. Once assigned, this value cannot be changed. The codeHash value for externally owned accounts is the hash of an empty string.
* **storageRoot ** -  The 256-bit hash of the root node of a [Merkle Patricia Trie](https://kbaiiitmk.medium.com/merkle-patricia-trie-in-ethereum-a-silhouette-c8d04155b490), a structure used to represent the account storage.

<img src="https://github.com/ananthanir/ethereum-developer-program/blob/main/assets/images/chapter-1/4-world-state.png?raw=true" width="600" >

# Consensus
The consensus mechanism is the core of any blockchain system. It defines the rules by which the participants agree on the same copy of the ledger. Prior to the Merge, Ethereum was running on proof of work consensus. The first phase of the Serenity upgrade established the Beacon chain as a separate blockchain that runs on Proof of Stake consensus. Ethereum switched its consensus mechanism from proof of work to proof of stake once the merge was complete on September 15, 2022. Under the proof of stake consensus, a group of validators is responsible for creating blocks.

**Beacon Chain**  

The Beacon Chain is the consensus engine of Ethereum, the part that coordinates the entire system. The beacon chain randomly selects validators for a block based on a pseudorandom process called RANDAO and manages the consensus mechanism. It stores a registry of validator addresses, the state of each validator, attestations (validator votes), and blob data. The Ethereum Beacon Chain is named after the randomness beacon, a cryptographic service that provides a public source of random numbers. 

**Validator**  

One can become a validator by depositing 32 ETH using a specific transaction in the deposit contract in the Ethereum mainnet. Every time a valid deposit occurs, an event is triggered. The beacon chain references this event log. Once the deposit is made and detected by the nodes, the validator is activated. The validators are responsible for creating new blocks (block proposer) and voting on a proposed block (committee).
Validators are rewarded for honest behaviour and also penalized for dishonest behaviour. The rewards and penalties are decided based on the specific scenario. Accordingly, each validator’s deposit rises and falls with rewards and penalties.

<img src="https://github.com/ananthanir/ethereum-developer-program/blob/main/assets/images/chapter-1/5-validator-lifecycle.png?raw=true" width="900" >


**Proof of Stake (PoS)**

Time is divided into epochs, which are further subdivided into 32 slots of 12 seconds each. Before the start of an epoch, each slot is assigned a validator as a block proposer, and a specific group of validators(minimum 128) is called a committee. A validator can only be in one committee per epoch. There can also be more than one committee per slot. All the committees must be of the same size.

<img src="https://github.com/ananthanir/ethereum-developer-program/blob/main/assets/images/chapter-1/6-eth2.0-proof-of-stake.png?raw=true" width="900" >

During each slot, its block proposer will select a block to append to the existing chain, and the committee will vote to add this to the main chain. These votes are termed attestations and are weighted by the validator’s deposit. The validators broadcast their votes, and a block that gets a two-thirds majority of validator votes is accepted.

The majority is decided based on the weight of deposits rather than the number of validators. 2/3 rd majority refers to a set of validators whose total deposit size equals 2/3 of the total deposit size of that set of validators. Only epoch-boundary blocks (checkpoints) can be justified and finalized. When a checkpoint is finalized, all the blocks after the previous checkpoint and the current finalized checkpoint also become finalized.

## Block

The number of transactions in the Ethereum network at a time is very high, so these transactions are committed as batches known as blocks. A block may contain hundreds of transactions.

The blocks are strictly ordered inorder to maintain the transaction history. Every new block will have a reference to the parent block (previous block). These references are hashes that are cryptographically derived from the data of the block. This prevents fraudulent activities because any change in the block data will change the hash and this can be detected.

Ethereum uses multiple[ Merkle Patricia Tries](https://kbaiiitmk.medium.com/merkle-patricia-trie-in-ethereum-a-silhouette-c8d04155b490) to represent actual data corresponding to its state and transactions. The Keccak-256 [hash](https://kbaiiitmk.medium.com/hash-function-the-heart-of-blockchain-fa35e90e0bc1) of root of these trie structures are inserted in the blocks.

Below is the current structure of Ethereum block.

<img src="https://github.com/ananthanir/ethereum-developer-program/blob/main/assets/images/chapter-1/7-ethereum-block-structure.png?raw=true" width="700" >

**Fields in a block**  

* **slot**: the timeslot number the block belongs to
* **proposer_index**: the ID of the validator proposing the block
* **parent_root**: the hash of the preceding block
* **state_root**: identifier of the entire state of the system. 

Consensus Information part consists of fields related to the Proof of Stake algorithm.  

* **randao_reveal**: Block proposer’s sign on current epoch. A value used to randomly select the next block proposer. 
* **eth1_data**: Status of the deposit contract
* **graffiti**: Arbitrary data used by validator to tag blocks 
* **Proposer_slashings** & **attester_slashings**: List of validators to be slashed
* **attestations**: List of votes in favour of the current block
* **deposits**: List of new deposits to the deposit contract
* **voluntary_exits**: List of validators exiting the network
* **sync_aggregate**: Subset of validators used to serve light clients ( devices which have low resources)
* **bls_to_execution_changes**: Number of validators that have changed their stake withdrawal credentials from BLS format to execution address format.
* **blob_kzg_commitments**: Cryptographic commitment of data stored in blob.

The execution_payload section will consist of transactions passed from the execution client (EVM).  

* **parent_hash**: hash of the parent (previous) block
* **fee_recipient**: validator which receives the transaction fees
* **state_root**: Keccak-256 hash of root node of the state trie generated after applying changes in this block. 
* **receipts_root**: Keccak-256 hash of root node of the receipts trie, created over the receipts of all transactions included in this block.
* **logs_bloom**: data structure containing indexed log entries from transactions receipts 
* **prev_randao**: value used in random validator selection. This field replaced an earlier field mixHash, related to PoW.
* **block_number**: the number of the current block
* **gas_limit**: current maximum gas allowed for current block
* **gas_used**: the actual amount of gas used by transactions in current block
* **timestamp**: the time when the block was created 
* **extra_data**: arbitrary additional data as raw bytes
* **base_fee_per_gas**: the minimum fee per gas required for a transaction to be included in a block.
* **block_hash**: Hash of execution payload block
* **transactions_root**: The Keccak-256 root hash of root node of transactions trie, created over all the transactions included in the block
* **withdrawals**: list of validator withdrawals
* **withdrawals_root**: root hash of validator withdrawal data.
* **blob_gas_used** and **excess_blob_gas** fields have gas usages about blob storage in the consensus layer.
* **parentBeaconBlockRoot**: hash of the parent beacon block for the given execution block.
* **total_difficulty**: A field which represents the cumulative difficulty till the current block. This was relevant suring PoW stage of Ethereum.
* **transaction list**: list of transactions batched together in the block.

Several previous fields like **ommers**, **ommersHash**, **difficulty**, **mixHash**, **nonce**, etc are now deprecated and either contain default or a constant value.

**Block Size**  

The blocks are bound by a size limit. One can't create a block with a huge number of transactions. To execute a transaction, a certain cost must be paid, which is known as gas. Each block has a gas limit, which is the total  amount of gas that can be spent by all transactions in the block. Each block has a target size of 15 million gas, but the size of blocks will increase or decrease under network demands, up until the block limit of 30 million gas. This is because, an arbitrarily large  block will affect the network, due to limitations in space and speed. 

## Ethereum Transaction
Transactions are the only elements that can change or update the Ethereum state.

Ethereum transaction is an action initiated by an EOA account, normally controlled by users using the private key.

Any state-changing transaction should be broadcasted to the Ethereum network to be verified and recorded in a block.

### Transaction Structure

A basic Ethereum transaction has the following attributes.

<img src="https://github.com/ananthanir/ethereum-developer-program/blob/main/assets/images/chapter-1/8-ethereum-tx-structure.png?raw=true" width="600" >

* **Nonce**:  Nonce in a transaction is a sequence number of transactions from an Ethereum account.
* **gasLimit**: It is the maximum amount of gas user is happy to spend on a specific transaction. 
* **maxPriorityFeePerGas**: the maximum amount of gas to be included as a tip to the validator
* **maxFeePerGas**:  the maximum amount of gas willing to be paid for the transaction (inclusive of baseFeePerGas and maxPriorityFeePerGas)
* **To**: Destination account address; this is either an externally owned account (EOA) or a contract account.
* **Value**: It represents the amount of ether/wei from the sender to the receiver.
* **v** along with **r**, **s** from the digital signature.
* **Data**: Data field is for contract activities (deployment or execution of the contract).

Apart from the above basic structure, there are some specific types of transactions which have additional fields as per their purpose.

### Transaction Fee

Each transaction has an associated fee, which is paid in ether.

Gas refers to a unit that estimates the amount of computational work required for executing specific operations under the EVM. Gas cost is expressed in ether.

Gas for every single operation is fixed. However, the smart contract code can be complex. For instance, a small piece of code can generate a lot of computational work, similarly, a long piece of code can generate less computational work. Due to this factor, EVM expenses are calculated based on the measure of finished work.

**_Transaction Fee (paid in ether)  = Gas Limit *(Base fee + Tip)_**

The base fee is the minimum price per unit of gas the user has to pay. The base fee will be burnt (destroyed by removing from circulation), so users are expected to include a tip (priority fee) in their transactions. The tip incentivizes validators to process transactions in blocks and is usually set automatically by wallets. The burning of the base fees is intended to make ETH deflationary. 

**Note**: Prior to the London upgrade, the transaction fee was calculated as: Transaction Fee  = Gas Limit * Gas Price

The gas is also a way in which EVM ensures the terminable nature of **Ethereum World Computer** i.e. when the allotted gas for an operation is consumed, the operation gets stopped regardless of being completed or not.

## Account/Balance Model
Ethereum records transactions using a record-keeping model called account-balance model. This system is similar to the traditional banking system. Under the Account/Balance Model, network nodes store the world state locally rather than transferring with the blocks.

**Account/Balance Model**

The global state stores a list of accounts with balances, code, and internal storage. A transaction is valid if the sending account has enough balance to pay for it. Once the transaction is processed, the sending account is debited and the receiving account is credited with the value.

**Benefits:**

* Simplicity:  Ethereum opted for a simple record-keeping model which is helpful for developers who develop a complex smart contract, mainly the ones that require state information.
* Efficiency:  The Account/Balance Model is considered efficient as it helps in validating the sender's balance prior to transaction processing.

The Account/Balance Model may be exposed to [double-spending](https://kbaiiitmk.medium.com/the-bitcoin-double-spending-business-7b78221f501c) attacks. Such attempts are prevented using an incrementing nonce. Each account has a globally accessible nonce, which is a sequence number. Every time a transaction is made, the nonce is increased by one. Even if double spending is attempted, the nonce mismatch can be used to detect it. A block having a transaction with an incorrect nonce is considered invalid.
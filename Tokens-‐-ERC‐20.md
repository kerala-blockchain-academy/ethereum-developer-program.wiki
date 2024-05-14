# Introduction

The ERC-20 (Ethereum Request for Comments 20), proposed by Fabian Vogelsteller in November 2015, is a Token Standard that implements an API for tokens within Smart Contracts.

It provides functionalities like transferring tokens from one account to another, to get the current token balance of an account and also the total supply of the token available on the network. Besides these it also has some other functionalities like to approve that an amount of token from an account can be spent by a third party account.

# ERC-20

When it comes to Ethereum blockchain, the token standard followed is ERC-20. The standard was proposed by Vitalik Buterin in June 2015 allowing tech enthusiasts to create any kind of application and process any kind of transaction on top of the blockchain. ERC-20 token standard defines a set of rules that enables easy interaction in the network. The token standard is applicable to all ERC-20 tokens and it includes common rules like what is the total supply of token, how the tokens are transferred, etc. The ERC-20 standard contains 6 key functions that must be implemented to meet the standard.

If a Smart Contract implements the following methods and events it can be called an ERC-20 Token Contract and, once deployed, it will be responsible to keep track of the created tokens on Ethereum.

### Methods in ERC-20

```solidity

function name() public view returns (string)

function symbol() public view returns (string)

function decimals() public view returns (uint8)

function totalSupply() public view returns (uint256)

function balanceOf(address _owner) public view returns (uint256 balance)

function transfer(address _to, uint256 _value) public returns (bool success)

function transferFrom(address _from, address _to, uint256 _value) public returns (bool success)

function approve(address _spender, uint256 _value) public returns (bool success)

function allowance(address _owner, address _spender) public view returns (uint256 remaining)
```

### Events in ERC-20

```solidity
event Transfer(address indexed _from, address indexed _to, uint256 _value)

event Approval(address indexed _owner, address indexed _spender, uint256 _value)
```

Six Key Functions (Mandatory)

* `totalSupply()` – Used to get the token supply of a specific ERC-20 token.
* `balanceOf()` – This function allows a smart contract to store and return the balance of the provided address. The function accepts an address as a parameter, so it should be known that the balance of any address is public.
* `transfer()` – Upon token creation, this function can send all the tokens to one wallet or distribute them to [ICO](https://en.wikipedia.org/wiki/Initial_coin_offering) (Initial Coin Offering) investors.
* `transferFrom()` – Enables token holders to exchange tokens with one another after the initial distribution occurs.
* `approve()` – Used to “approve” other accounts to withdraw a certain amount of tokens from the account calling the function.
* `allowance()` – After approve() is used, allowance() is used to see the amount of tokens the approved account is allowed to withdraw from the original account.

Events

* **Transfer**
* **Approval**

Optional

* Token Name
* Symbol
* Decimal (up to 18)
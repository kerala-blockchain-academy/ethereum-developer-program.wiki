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
# Introduction

ERC1155 is a multi-token standard. It has adopted some properties from ERC20 & ERC721. On the case of ERC20 & ERC 721, we have to deploy different tokens to create tokens of different types. But ERC1155 makes non-fungible tokens fungible. Here with a single smart contract we can create multiple types of tokens. This is just like a non-fungible token; it has the concept of id, but there will be multiple copies of tokens of a particular id. In the case of ERC 721, the balanceOf function gives the number of different nfts a particular address holds, but in the case of ERC1155, the balanceOf function gives the balance of particular token with an id.

In the case of ERC1155 batch operations are possible. In the case of NFTs, we can transfer only one token at a time. But in the case of ERC1155, batch transactions are possible. We can generate a number of tokens of a particular id and also transfer the same.

We can utilize ERC1155 to monitor numerous items within our game, each possessing its distinct attributes. All items will be generated and allocated to the contract deployer, who can subsequently transfer them to players. Players have the autonomy to retain their tokens or engage in trading with others, treating them as they would any other asset on the blockchain!

# ERC-1155

Considering ERC1155, It was actually proposed as an Ethereum Improvement Proposal by Witek Radomski and team on the year 2018. It actually made a great change in Gaming by reducing gas cost because of this optimized contract.

Every ERC-1155 must implement ERC-165.

```solidity
function safeTransferFrom(address _from, address _to, uint256 _id, uint256 _value, bytes calldata _data) external;
  
function safeBatchTransferFrom(address _from, address _to, uint256[] calldata _ids, uint256[] calldata _values, bytes calldata _data) external;
  
function balanceOf(address _owner, uint256 _id) external view returns (uint256);

function balanceOfBatch(address[] calldata _owners, uint256[] calldata _ids) external view returns (uint256[] memory);
  
function setApprovalForAll(address _operator, bool _approved) external;
  
function isApprovedForAll(address _owner, address _operator) external view returns (bool);
```

ERC- 1155 contract must implement all the functions present in the interface.

#### `safeTransferFrom`

This Function is used to safely transfer tokens with a particular ID from owner to recipient. 

#### `safeBatchTransferFrom`

This function is used to transfer a batch of tokens from owner to recipient. Since ERC1155 makes fungible tokens this particular function is useful to transfer a set of tokens other than transferring one by one token of a particular type.

#### `balanceOf`

This Function is to get the number of tokens with a specific id the given address holds.

#### `balanceOfBatch`

This Function to get the balance of multiple account/token pairs

#### `setApprovalForAll`

This function is used to enable or disable approval for third party to manage tokens.

#### `isApprovedForAll`

This function to know the approval status of  an operator

#### Events on ERC-1155

```solidity
event TransferSingle(address indexed operator, address indexed from, address indexed to, 
                          uint256 id, uint256 value);

event TransferBatch(address indexed operator,address indexed from,address indexed to,
                         uint256[] ids,uint256[] values);
   
event ApprovalForAll(address indexed account, address indexed operator, bool approved);
   
event URI(string value, uint256 indexed id);
```

* `TransferSingle`: This event is emitted when value is transferred from the owner to recipient by an operator

* `TransferBatch`: This event is emitted when a set of tokens got transferred from owner to recipient by  an operator

* `ApprovalForAll`: This event is emitted when the owner allow/disallow an operator to manage all of his tokens

* `URI`: This event is emitted when change happens on Metadata URI
# Introduction

Many of us have known about the new game on the Ethereum blockchain called  [CryptoKitties](https://www.cryptokitties.co/). This game made several trending news within the cryptocurrency community since it is a completely different idea and it's done on the Ethereum network. **CryptoKitties** is a game where players can purchase, sell, exchange, and breed digital cats. They can be considered as "breedable Beanie Babies'' such that each cat is unique. This uniqueness makes the CryptoKitties amazingly collectible, as somebody could check out the characteristics of cats and wish to own many of them.
 

But collectibles are not limited to digital cats. People have always had a background marked by gathering things; it’s a hobby. People always love collecting things, from physical coins to Pokémon cards. The worth of a collectible thing to a collector is associated with its rareness among other things.

We can mirror rare, collectible things with Ethereum tokens, and each of these tokens follows the standard in the Ethereum community known as **ERC-721** (Ethereum Request for Comments 721), proposed by William Entriken, Dieter Shirley, Jacob Evans, Nastassia Sachs in January 2018, is a Non-Fungible Token Standard that implements an API for tokens within Smart Contracts. It's a proposed standard that would permit keen agreements to work as tradeable tokens like ERC-20. ERC-721 tokens are unique in that the tokens are 'non-fungible', hence the term **NFT**.

# ERC-721

ERC-721 tokens can be utilized in any trade, however their worth is an aftereffect of the uniqueness and extraordinariness related to each token. Every ERC-721 compliant contract must implement the ERC721 and ERC165 interfaces.

```solidity
function balanceOf(address _owner) external view returns (uint256)

function ownerOf(uint256 _tokenId) external view returns (address);

function safeTransferFrom(address _from, address _to, uint256 _tokenId, bytes data) external payable;

function safeTransferFrom(address _from, address _to, uint256 _tokenId) external payable;

function transferFrom(address _from, address _to, uint256 _tokenId) external payable;

function approve(address _approved, uint256 _tokenId) external payable;

function setApprovalForAll(address _operator, bool _approved) external;

function getApproved(uint256 _tokenId) external view returns (address);

function isApprovedForAll(address _owner, address _operator) external view returns (bool);
```

### `balanceOf`

This function is used to find the number of tokens that a given address owns.

### `ownerOf`

This function returns the address of the owner of a token. Because each ERC721 token is non-fungible and, therefore, unique, it’s referenced on the blockchain via a unique ID. We can determine the owner of a token using its ID.

### `safeTransferFrom`

There are two functions with similar names, but with different arguments. These functions internally call transferFrom function. They check if the recipient's address is valid for receiving the token or not. This helps in the security of the token.

### `TransferFrom`

It also transfers the ownership of an NFT from one address to another. However, there is a difference between this function and the safeTransferFrom function. In TransferFrom function, the caller is the one responsible to confirm that the receiver of the NFT is capable of receiving NFTs. Otherwise, the NFTs may be lost as soon as the execution of this function is completed.

### `approve`

This function is used to change or reaffirm the approved address for an NFT.

### `setApprovalForAll`

This is one of the most imperative functions as it allows the owner of the NFT to allow or prevent certain third parties, i.e., operators to manage all of his/her NFTs.

### `getApproved`

This is a simple function that provides us with the approved address for a single NFT.

### `isApprovedForAll`

This function provides us with information that whether or not an operator is authorized for another address.

### Events in ERC-721

```solidity
event Transfer(address indexed _from, address indexed _to, uint256 indexed _tokenId);

event Approval(address indexed _owner, address indexed _approved, uint256 indexed _tokenId);

event ApprovalForAll(address indexed _owner, address indexed _operator, bool _approved);
```

* `Transfer`: This event is emitted whenever the ownership of any NFT is changed from one address to another.

* `Approval`: Whenever an approved address for a particular NFT is converted or reaffirmed, the Approval Event is emitted.

* `ApprovalForAll`: This event is fired only when a third party or an operator is allowed or prevented to use the NFTs of a particular user on behalf of the user.
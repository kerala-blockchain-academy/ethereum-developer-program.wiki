<div align="justify">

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

# Contract

Every ERC-721 compliant contract must implement the ERC721 and ERC165. ERC165 interface is used to publish and detect interfaces used in a smart contract.

```solidity
interface ERC165 {
    function supportsInterface(bytes4 interfaceID) external view returns (bool);
}
```

So our contract has a function called `supportsInterface`, which receives a single argument representing interfaceID (bytes4) of an interface and returns true (bool) if that interface is supported.

We can use some of the additional interfaces for adding more features to the ERC 721 token standard. Following are the optional interfaces.

ERC721TokenReceiver:  A wallet-based application must implement this wallet interface. It will take up safe transfers.

```solidity
interface ERC721TokenReceiver {
    function onERC721Received(address _operator, address _from, uint256 _tokenId, bytes _data) external returns(bytes4);    
}
```

ERC721Metadata: This interface allows you to represent NFTs with the name and other details of the assets.

```solidity
interface ERC721Metadata {
    function name() external view returns (string _name);
    function symbol() external view returns (string _symbol);
    function tokenURI(uint256 _tokenId) external view returns (string);
}
```

ERC721Enumerable: This makes your contract publish its list of NFTs and make them discoverable.

```solidity
interface ERC721Enumerable {
    function totalSupply() external view returns (uint256);
    function tokenByIndex(uint256 _index) external view returns (uint256);
    function tokenOfOwnerByIndex(address _owner, uint256 _index) external view returns (uint256);
}
```

ERC721 Contract

Now let us take a look at the implementation of ERC-721 by OpenZeppelin. We are going to inherit multiple contracts in this contract. You can find out inherited contracts from [here](https://github.com/OpenZeppelin/openzeppelin-contracts/tree/master/contracts).

Here we imported 8 contracts

* [IERC721 Interface](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC721/IERC721.sol)
* [ERC165 Interface](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/introspection/ERC165.sol)
* [IERC721Receiver Interface](https://github.com/OpenZeppelin/openzeppelin-contracts/tree/master/contracts/token/ERC721)
* [IERC721Metadata Interface](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC721/extensions/IERC721Metadata.sol)
* [Address.sol](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/Address.sol)
* [Context.sol](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/Context.sol)
* [Strings.sol](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/Strings.sol)
* [IERC165.sol](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/introspection/IERC165.sol)

We can copy these contracts from the respective links and create files in the remix IDE.

Here Address.sol library is used for confirming whether an address is a contract or an externally owned account. Context.sol contract provides information about the current execution context, including the sender of the transaction and data through msg.sender and msg.data. If you need to perform any string operations in your contract, we can use Strings.sol library.

```solidity
import "./IERC721.sol";
import "./IERC721Receiver.sol";
import "./extensions/IERC721Metadata.sol";
import "../../utils/Address.sol";
import "../../utils/Context.sol";
import "../../utils/Strings.sol";
import "../../utils/introspection/ERC165.sol";
```

Next, we can inherit our imported contracts to the ERC721 contract and we can define mappings and state variables used in this contract.

```solidity
contract ERC721 is Context, ERC165, IERC721, IERC721Metadata {
    using Address for address;
    using Strings for uint256;

    // Token name
    string private _name;

    // Token symbol
    string private _symbol;

    // Mapping from token ID to owner address
    mapping (uint256 => address) private _owners;

    // Mapping owner address to token count
    mapping (address => uint256) private _balances;

    // Mapping from token ID to approved address
    mapping (uint256 => address) private _tokenApprovals;

    // Mapping from owner to operator approvals
    mapping (address => mapping (address => bool)) private _operatorApprovals;
}
```

```solidity
mapping (uint256 => address) private _owners;
```

This mapping created for retrieving the owner's address using token ID.

```solidity
mapping (address => uint256) private _balances;
```

Using this mapping, we can query token count using the owner's address.

```solidity
mapping (uint256 => address) private _tokenApprovals;
```

This mapping provides an approved address with respect to token ID

```solidity
mapping (address => mapping (address => bool)) private _operatorApprovals;
```

The owner can provide a privilege to an account for operating tokens. So this mapping is used for checking that operator privileges.

Next, we have a constructor for setting token name and token symbol at the time of deployment.

```solidity
constructor (string memory name_, string memory symbol_) {
    _name = name_;
    _symbol = symbol_;
}
```

Next, let us go through the functions used in the ERC721 contract implementation.

### `supportsInterface`

We already covered supportInterface under the ERC165 interface. This function will check provided interface-id is implemented in that contract or not.

```solidity
function supportsInterface(bytes4 interfaceId) public view virtual override(ERC165, IERC165) returns (bool) {
      return interfaceId == type(IERC721).interfaceId
          || interfaceId == type(IERC721Metadata).interfaceId
          || super.supportsInterface(interfaceId);
}
```

### `balanceOf`

This function will take an address as an argument and returns the uint256 value. ie, this function gives token balance with respect to the address we provide.

```solidity
function balanceOf(address owner) public view virtual override returns (uint256) {
      require(owner != address(0), "ERC721: balance query for the zero address");
      return _balances[owner];
}

### `ownerOf`

This function returns the owner of a given token.

function ownerOf(uint256 tokenId) public view virtual override returns (address) {
      address owner = _owners[tokenId];
      require(owner != address(0), "ERC721: owner query for nonexistent token");
      return owner;
}

### `name`

The name function just returns the name of your token contract.

```solidity
function name() public view virtual override returns (string memory) {
      return _name;
}
```

### `symbol`

The symbol-function just returns the symbol of your token contract.

```solidity
function symbol() public view virtual override returns (string memory) {
      return _symbol;
}
```

### `tokenURI`

This function takes tokenId as its argument and returns URI which represents metadata about that particular token. Depending on your token implementation, you can manually set the token's URI.

```solidity
function tokenURI(uint256 tokenId) public view virtual override returns (string memory) {
      require(_exists(tokenId), "ERC721Metadata: URI query for nonexistent token");
      string memory baseURI = _baseURI();
      return bytes(baseURI).length > 0
          ? string(abi.encodePacked(baseURI, tokenId.toString()))
          : '';
}
```

### `_baseURI`

This function is used for computing tokenURI. Empty by default, can be overridden in child contracts.

```solidity
function _baseURI() internal view virtual returns (string memory) {
    return "";
}

### `approve`

This function in which the owner is able to map approval to desired _spender and _value.

```solidity
function approve(address to, uint256 tokenId) public virtual override {
    address owner = ERC721.ownerOf(tokenId);
    require(to != owner, "ERC721: approval to current owner");
    require(_msgSender() == owner || isApprovedForAll(owner, _msgSender()),
       "ERC721: approve caller is not owner nor approved for all"
    );
    _approve(to, tokenId);
}
```

### `getApproved`

This function returns if tokenId is a nonexistent token otherwise it returns the address of the corresponding tokenId.

```solidity
function getApproved(uint256 tokenId) public view virtual override returns (address) {
    require(_exists(tokenId), "ERC721: approved query for nonexistent token");
    return _tokenApprovals[tokenId];
}
```

### `setApprovalforAll`

This function sets who is authorized to use all your tokens(operators).

```solidity
function setApprovalForAll(address operator, bool approved) public virtual override {
    require(operator != _msgSender(), "ERC721: approve to caller");
    _operatorApprovals[_msgSender()][operator] = approved;
    emit ApprovalForAll(_msgSender(), operator, approved);
}
```

### `isApprovedForAll`

It checks, Is that operator under that specific owner. It returns a true/false value.

```solidity
function isApprovedForAll(address owner, address operator) public view virtual override returns (bool) {
    return _operatorApprovals[owner][operator];
}
```

### `transferFrom`

This function is used for transferring a token from one address to another.

```solidity
function transferFrom(address from, address to, uint256 tokenId) public virtual override {
    //solhint-disable-next-line max-line-length
    require(_isApprovedOrOwner(_msgSender(), tokenId), "ERC721: transfer caller is not owner nor approved");
    _transfer(from, to, tokenId);
}
```

### `safeTransferFrom`

This function is almost similar to transferFrom function, except that they check whether the receiver is a valid ERC721 receiver contract.

```solidity
function safeTransferFrom(address from, address to, uint256 tokenId) public virtual override {
    safeTransferFrom(from, to, tokenId, "");
}
```

Here we have two functions with similar names, but with different arguments.

```solidity
function safeTransferFrom(address from, address to, uint256 tokenId, bytes memory _data) public virtual override {
    require(_isApprovedOrOwner(_msgSender(), tokenId), "ERC721: transfer caller is not owner nor approved");
    _safeTransfer(from, to, tokenId, _data);
}
```

### `_safeTransfer`

This function safely transfers tokens from sender to receiver, it also checks those contract receivers are knowledgeable of the ERC721 standard.

Safely transfers tokenId token from "from" to "to", checking first that contract recipients are aware of the ERC721 protocol to prevent tokens from being forever locked.

```solidity
function _safeTransfer(address from, address to, uint256 tokenId, bytes memory _data) internal virtual {
    _transfer(from, to, tokenId);
    require(_checkOnERC721Received(from, to, tokenId, _data), "ERC721: transfer to non ERC721Receiver implementer");
}
```

### `_exists`

It checks that a specific token id exists or not.

```solidity
function _exists(uint256 tokenId) internal view virtual returns (bool) {
    return _owners[tokenId] != address(0);
}
```

### `_isApprovedorOwner`

This function checks the spender account of that specific token id is the owner or approved operator.

```solidity
function _isApprovedOrOwner(address spender, uint256 tokenId) internal view virtual returns (bool) {
    require(_exists(tokenId), "ERC721: operator query for nonexistent token");
    address owner = ERC721.ownerOf(tokenId);
    return (spender == owner || getApproved(tokenId) == spender || isApprovedForAll(owner, spender));
}
```

### `_safeMint`

This function safely mints tokenId and transfers it to the provided address.

```solidity
function _safeMint(address to, uint256 tokenId) internal virtual {
    _safeMint(to, tokenId, "");
}
```

### `_mint`

It mints tokenId and send to "to" address:

```solidity
function _mint(address to, uint256 tokenId) internal virtual {
    require(to != address(0), "ERC721: mint to the zero address");
    require(!_exists(tokenId), "ERC721: token already minted");
    _beforeTokenTransfer(address(0), to, tokenId);
    _balances[to] += 1;
    _owners[tokenId] = to;
    emit Transfer(address(0), to, tokenId);
}
```

### `_burn`

If you want to destroy a specific tokenId, you can trigger this function with that particular tokenId.

```solidity
function _burn(uint256 tokenId) internal virtual {
    address owner = ERC721.ownerOf(tokenId);
    _beforeTokenTransfer(owner, address(0), tokenId);
    // Clear approvals
    _approve(address(0), tokenId);
    _balances[owner] -= 1;
    delete _owners[tokenId];
    emit Transfer(owner, address(0), tokenId);
}
```

### `_transfer`

This function is opposed to transferFrom function. Transfers tokenId from "from" address to "to" address.

```solidity
function _transfer(address from, address to, uint256 tokenId) internal virtual {
    require(ERC721.ownerOf(tokenId) == from, "ERC721: transfer of token that is not own");
    require(to != address(0), "ERC721: transfer to the zero address");
    _beforeTokenTransfer(from, to, tokenId);
    // Clear approvals from the previous owner
    _approve(address(0), tokenId);
    _balances[from] -= 1;
    _balances[to] += 1;
    _owners[tokenId] = to;
    emit Transfer(from, to, tokenId);
}
```

### `_appove`

This function approves a  'to' address to operates on a tokenId.

```solidity
function _approve(address to, uint256 tokenId) internal virtual {
    _tokenApprovals[tokenId] = to;
    emit Approval(ERC721.ownerOf(tokenId), to, tokenId);
}
```

### `_checkOnERC721Received`

This is an internal function to invoke IERC721Receiver. It checks onERC721Received on a target address. The call is not executed if the target address is not a contract.

```solidity
function _checkOnERC721Received(address from, address to, uint256 tokenId, bytes memory _data) private returns (bool) {
    if (to.isContract()) {
        try IERC721Receiver(to).onERC721Received(_msgSender(), from, tokenId, _data) returns (bytes4 retval) {
            return retval == IERC721Receiver(to).onERC721Received.selector;
        } catch (bytes memory reason) {
            if (reason.length == 0) {
                revert("ERC721: transfer to non ERC721Receiver implementer");
            } else {
                // solhint-disable-next-line no-inline-assembly
                assembly {
                   revert(add(32, reason), mload(reason))
                }
            }
        }
    } else {
        return true;
    }
}
```

### `_beforeTokenTransfer`

This is a hook called before any token transfer. This includes minting and burning

```solidity
function _beforeTokenTransfer(address from, address to, uint256 tokenId) internal virtual { }
```

Hooks are functions that are called before or after some actions take place.

The complete contract is given below.

```solidity
// SPDX-License-Identifier: MIT

pragma solidity ^0.8.0;

import "./IERC721.sol";
import "./IERC721Receiver.sol";
import "./extensions/IERC721Metadata.sol";
import "../../utils/Address.sol";
import "../../utils/Context.sol";
import "../../utils/Strings.sol";
import "../../utils/introspection/ERC165.sol";

contract ERC721 is Context, ERC165, IERC721, IERC721Metadata {
    using Address for address;
    using Strings for uint256;

    string private _name;

    string private _symbol;

    mapping (uint256 => address) private _owners;

    mapping (address => uint256) private _balances;

    mapping (uint256 => address) private _tokenApprovals;

    mapping (address => mapping (address => bool)) private _operatorApprovals;

    constructor (string memory name_, string memory symbol_) {
        _name = name_;
        _symbol = symbol_;
    }

    function supportsInterface(bytes4 interfaceId) public view virtual override(ERC165, IERC165) returns (bool) {
        return interfaceId == type(IERC721).interfaceId
            || interfaceId == type(IERC721Metadata).interfaceId
            || super.supportsInterface(interfaceId);
    }

    function balanceOf(address owner) public view virtual override returns (uint256) {
        require(owner != address(0), "ERC721: balance query for the zero address");
        return _balances[owner];
    }

    function ownerOf(uint256 tokenId) public view virtual override returns (address) {
        address owner = _owners[tokenId];
        require(owner != address(0), "ERC721: owner query for nonexistent token");
        return owner;
    }

    function name() public view virtual override returns (string memory) {
        return _name;
    }

    function symbol() public view virtual override returns (string memory) {
        return _symbol;
    }

    function tokenURI(uint256 tokenId) public view virtual override returns (string memory) {
        require(_exists(tokenId), "ERC721Metadata: URI query for nonexistent token");

        string memory baseURI = _baseURI();
        return bytes(baseURI).length > 0
            ? string(abi.encodePacked(baseURI, tokenId.toString()))
            : '';
    }

    function _baseURI() internal view virtual returns (string memory) {
        return "";
    }

    function approve(address to, uint256 tokenId) public virtual override {
        address owner = ERC721.ownerOf(tokenId);
        require(to != owner, "ERC721: approval to current owner");

        require(_msgSender() == owner || isApprovedForAll(owner, _msgSender()),
            "ERC721: approve caller is not owner nor approved for all"
        );

        _approve(to, tokenId);
    }

    function getApproved(uint256 tokenId) public view virtual override returns (address) {
        require(_exists(tokenId), "ERC721: approved query for nonexistent token");

        return _tokenApprovals[tokenId];
    }

    function setApprovalForAll(address operator, bool approved) public virtual override {
        require(operator != _msgSender(), "ERC721: approve to caller");

        _operatorApprovals[_msgSender()][operator] = approved;
        emit ApprovalForAll(_msgSender(), operator, approved);
    }

    function isApprovedForAll(address owner, address operator) public view virtual override returns (bool) {
        return _operatorApprovals[owner][operator];
    }

    function transferFrom(address from, address to, uint256 tokenId) public virtual override {
        //solhint-disable-next-line max-line-length
        require(_isApprovedOrOwner(_msgSender(), tokenId), "ERC721: transfer caller is not owner nor approved");

        _transfer(from, to, tokenId);
    }

    function safeTransferFrom(address from, address to, uint256 tokenId) public virtual override {
        safeTransferFrom(from, to, tokenId, "");
    }

    function safeTransferFrom(address from, address to, uint256 tokenId, bytes memory _data) public virtual override {
        require(_isApprovedOrOwner(_msgSender(), tokenId), "ERC721: transfer caller is not owner nor approved");
        _safeTransfer(from, to, tokenId, _data);
    }

    function _safeTransfer(address from, address to, uint256 tokenId, bytes memory _data) internal virtual {
        _transfer(from, to, tokenId);
        require(_checkOnERC721Received(from, to, tokenId, _data), "ERC721: transfer to non ERC721Receiver implementer");
    }

    function _exists(uint256 tokenId) internal view virtual returns (bool) {
        return _owners[tokenId] != address(0);
    }

    function _isApprovedOrOwner(address spender, uint256 tokenId) internal view virtual returns (bool) {
        require(_exists(tokenId), "ERC721: operator query for nonexistent token");
        address owner = ERC721.ownerOf(tokenId);
        return (spender == owner || getApproved(tokenId) == spender || isApprovedForAll(owner, spender));
    }

    function _safeMint(address to, uint256 tokenId) internal virtual {
        _safeMint(to, tokenId, "");
    }

    function _safeMint(address to, uint256 tokenId, bytes memory _data) internal virtual {
        _mint(to, tokenId);
        require(_checkOnERC721Received(address(0), to, tokenId, _data), "ERC721: transfer to non ERC721Receiver implementer");
    }

    function _mint(address to, uint256 tokenId) internal virtual {
        require(to != address(0), "ERC721: mint to the zero address");
        require(!_exists(tokenId), "ERC721: token already minted");

        _beforeTokenTransfer(address(0), to, tokenId);

        _balances[to] += 1;
        _owners[tokenId] = to;

        emit Transfer(address(0), to, tokenId);
    }

    function _burn(uint256 tokenId) internal virtual {
        address owner = ERC721.ownerOf(tokenId);

        _beforeTokenTransfer(owner, address(0), tokenId);

        // Clear approvals
        _approve(address(0), tokenId);

        _balances[owner] -= 1;
        delete _owners[tokenId];

        emit Transfer(owner, address(0), tokenId);
    }

    function _transfer(address from, address to, uint256 tokenId) internal virtual {
        require(ERC721.ownerOf(tokenId) == from, "ERC721: transfer of token that is not own");
        require(to != address(0), "ERC721: transfer to the zero address");

        _beforeTokenTransfer(from, to, tokenId);

        // Clear approvals from the previous owner
        _approve(address(0), tokenId);

        _balances[from] -= 1;
        _balances[to] += 1;
        _owners[tokenId] = to;

        emit Transfer(from, to, tokenId);
    }

    function _approve(address to, uint256 tokenId) internal virtual {
        _tokenApprovals[tokenId] = to;
        emit Approval(ERC721.ownerOf(tokenId), to, tokenId);
    }

    function _checkOnERC721Received(address from, address to, uint256 tokenId, bytes memory _data)
        private returns (bool)
    {
        if (to.isContract()) {
            try IERC721Receiver(to).onERC721Received(_msgSender(), from, tokenId, _data) returns (bytes4 retval) {
                return retval == IERC721Receiver(to).onERC721Received.selector;
            } catch (bytes memory reason) {
                if (reason.length == 0) {
                    revert("ERC721: transfer to non ERC721Receiver implementer");
                } else {
                    // solhint-disable-next-line no-inline-assembly
                    assembly {
                        revert(add(32, reason), mload(reason))
                    }
                }
            }
        } else {
            return true;
        }
    }

    function _beforeTokenTransfer(address from, address to, uint256 tokenId) internal virtual { }
}

```

</div>
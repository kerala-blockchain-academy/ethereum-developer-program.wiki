<div align="justify">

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

# Contract

Every ERC-1155 compliant contract must implement the ERC1155 and ERC165. ERC165 interface is used to publish and detect interfaces used in a smart contract.

```solidity
interface ERC165 {
    function supportsInterface(bytes4 interfaceID) external view returns (bool);
}
```

So your contract has a function called supportsInterface, which receives a single argument representing interfaceID (bytes4) of an interface and returns true (bool) if that interface is supported.

## ERC-1155 Contract

Now let us take a look at the implementation of ERC1155 by OpenZeppelin. We are going to inherit multiple contracts in this contract.

Here we imported 6 contracts

1. [IERC1155 interface](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC1155/IERC1155.sol)

2. [ERC165.sol](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/introspection/ERC165.sol)

3. [IERC1155MetadataURI interface](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC1155/extensions/IERC1155MetadataURI.sol)

4. [ERC1155Utils.sol](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/token/ERC1155/utils/ERC1155Utils.sol)

5. [Context.sol](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/Context.sol)

6. [Arrays.sol](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/utils/Arrays.sol)

7. [IERC1155Errors](https://github.com/OpenZeppelin/openzeppelin-contracts/blob/master/contracts/interfaces/draft-IERC6093.sol)

We can copy these contracts from the respective links and create files in the remix IDE.

Here Arrays.sol library is used to perform some array-specific operations like sort, swap etc. Context.sol contract provides information about the current execution context, including the sender of the transaction and data through msg.sender and msg.data.

```solidity
import {IERC1155} from "./IERC1155.sol";
import {IERC1155MetadataURI} from "./extensions/IERC1155MetadataURI.sol";
import {ERC1155Utils} from "./utils/ERC1155Utils.sol";
import {Context} from "../../utils/Context.sol";
import {IERC165, ERC165} from "../../utils/introspection/ERC165.sol";
import {Arrays} from "../../utils/Arrays.sol";
import {IERC1155Errors} from "../../interfaces/draft-IERC6093.sol";
```

Next, we can inherit our imported contracts to the ERC1155 contract and we can define mappings and state variables used in this contract.

```solidity
abstract contract ERC1155 is Context, ERC165, IERC1155, IERC1155MetadataURI, IERC1155Errors {
    using Arrays for uint256[];
    using Arrays for address[];

    // mapping from tokenid to owner's balance
    mapping(uint256 id => mapping(address account => uint256)) private _balances;

    //Mapping from owner to operator approval
    mapping(address account => mapping(address operator => bool)) private _operatorApprovals;

    // Used as the URI for all token types by relying on ID substitution, e.g. https://token-cdn-  domain/{id}.json
    string private _uri;
}
```

```solidity
mapping(uint256 id => mapping(address account => uint256)) private _balances;
```

This mapping is used to track the number of tokens of a specific id, hold by an address .

```solidity
mapping(address account => mapping(address operator => bool)) private _operatorApprovals;
```

Next, we have a constructor for setting URI of a token.

```solidity
constructor(string memory uri_) {
    _setURI(uri_);    
}
```

Next, let us go through the functions used in the ERC-1155 contract implementation.

#### `supportsInterface`

We already covered supportInterface under the ERC165 interface. This function will check provided interface-id is implemented in that contract or not.

```solidity
function supportsInterface(bytes4 interfaceId) public view virtual override(ERC165, IERC165) returns (bool) {
    return
    interfaceId == type(IERC1155).interfaceId ||
    interfaceId == type(IERC1155MetadataURI).interfaceId ||
    super.supportsInterface(interfaceId);
}
```

#### `uri`

This function will return the uri of token with given id.

```solidity
function uri(uint256 /* id */) public view virtual returns (string memory) {
    return _uri;
}
```

#### `balanceOf`

This function is used to get the number of tokens with specific id, the address holds.

```solidity
function balanceOf(address account, uint256 id) public view virtual returns (uint256) {
    return _balances[id][account];
}
```

#### `balanceOfBatch`

This function is used to get the balance of a set of tokens hold by a set of  addressess.

```solidity
function balanceOfBatch(address[] memory accounts, uint256[] memory ids ) public view virtual { 
    returns (uint256[] memory) {
        if (accounts.length != ids.length) {
            revert ERC1155InvalidArrayLength(ids.length, accounts.length);
        }

        uint256[] memory batchBalances = new uint256[](accounts.length);
        for (uint256 i = 0; i < accounts.length; ++i) {
            batchBalances[i] = balanceOf(accounts.unsafeMemoryAccess(i), ids.unsafeMemoryAccess(i));
        }

        return batchBalances;

    }
}
```

#### `setApprovalforAll`

This function sets who is authorized to use all your tokens(operators).

```solidity
function setApprovalForAll(address operator, bool approved) public virtual {
    _setApprovalForAll(_msgSender(), operator, approved);

}
```

#### `isApprovedForAll`

It checks, Is that operator under that specific owner. It returns a true/false value.

```solidity
function isApprovedForAll(address account, address operator) public view virtual returns (bool) {
    return _operatorApprovals[account][operator];
}
```

#### `safeTransferFrom`

This function is used for transferring tokens from one address to another and also  check whether the receiver is an EOA or a contract account. If it is a contract account, checks whether a  valid ERC1155 receiver contract.

```solidity
function safeTransferFrom(address from, address to, uint256 id, uint256 value, bytes memory data) public virtual {
    address sender = _msgSender();
    if (from != sender && !isApprovedForAll(from, sender)) {
        revert ERC1155MissingApprovalForAll(sender, from);
    }

    _safeTransferFrom(from, to, id, value, data);
}
```

Here we have two functions with similar names but with different arguments.

```solidity
function safeBatchTransferFrom( address from, address to, uint256[] memory ids, uint256[] memory values,  bytes memory data ) public virtual {
    address sender = _msgSender();
    if (from != sender && !isApprovedForAll(from, sender)) {
        revert ERC1155MissingApprovalForAll(sender, from);
    }

    _safeBatchTransferFrom(from, to, ids, values, data);
}
```

#### `_update`

This function is used to transfer tokens from owner to recipient. This will also mint new tokens, if 'from' is the zero address. Also this will burn new tokens, if 'to' is a zero address.

```solidity
function _update(address from, address to, uint256[] memory ids, uint256[] memory values) internal virtual {
    if (ids.length != values.length) {
        revert ERC1155InvalidArrayLength(ids.length, values.length);
    }

    address operator = _msgSender();
    for (uint256 i = 0; i < ids.length; ++i) {
        uint256 id = ids.unsafeMemoryAccess(i);
        uint256 value = values.unsafeMemoryAccess(i);
        if (from != address(0)) {
            uint256 fromBalance = _balances[id][from];
            if (fromBalance < value) {
                revert ERC1155InsufficientBalance(from, fromBalance, value, id);
            }
            unchecked {
                // Overflow not possible: value <= fromBalance
                _balances[id][from] = fromBalance - value;                
            }
        }

        if (to != address(0)) {
            _balances[id][to] += value;
        }

    }

    if (ids.length == 1) {
        uint256 id = ids.unsafeMemoryAccess(0);
        uint256 value = values.unsafeMemoryAccess(0);
        emit TransferSingle(operator, from, to, id, value);
    } else {
        emit TransferBatch(operator, from, to, ids, values);
    }

}
```

#### `_updateWithAcceptanceCheck`

This function is same as _update function. This function will do an additional check whether the contract receivers are knowledgeable of the ERC1155 standard.

```solidity
function _updateWithAcceptanceCheck(address from, address to, uint256[] memoryids, uint256[] memory values,bytes memory data ) internal virtual {
    _update(from, to, ids, values);

    if (to != address(0)) {
        address operator = _msgSender();
        if (ids.length == 1) {
            uint256 id = ids.unsafeMemoryAccess(0);
            uint256 value = values.unsafeMemoryAccess(0);
            ERC1155Utils.checkOnERC1155Received(operator, from, to, id, value, data);
        } else {
            ERC1155Utils.checkOnERC1155BatchReceived(operator, from, to, ids, values, data);
        }
    }
}
```

#### `_safeTransferFrom`

This function safely transfers tokens from sender to receiver, it also checks those contract receivers are knowledgeable of the ERC1155 standard.

Safely transfers tokenId token from "from" to "to", checking first that contract recipients are aware of the ERC1155 protocol to prevent tokens from being forever locked.

```solidity
function _safeTransferFrom(address from, address to, uint256 id, uint256 value, bytes memory data) internal {
    if (to == address(0)) {
        revert ERC1155InvalidReceiver(address(0));
    }
    if (from == address(0)) {
        revert ERC1155InvalidSender(address(0));
    }

    (uint256[] memory ids, uint256[] memory values) = _asSingletonArrays(id, value);
     _updateWithAcceptanceCheck(from, to, ids, values, data);
}
```

#### `_safeBatchTransferFrom`

This function is just like the _safeTransferFrom function, here we can transfer a batch of tokens.

```solidity
function _safeBatchTransferFrom( address from,  address to, uint256[] memory ids,
    uint256[] memory values, bytes memory data  ) internal {
    if (to == address(0)) {
        revert ERC1155InvalidReceiver(address(0));
    }
    if (from == address(0)) {
        revert ERC1155InvalidSender(address(0));
    }

    _updateWithAcceptanceCheck(from, to, ids, values, data);
}
```

#### `_setURI`

This function is used to set new URI.

```solidity
function _setURI(string memory newuri) internal virtual {
    _uri = newuri;
}
```

#### `_mint`

This function is used to mint a set of new tokens with a particular id.

```solidity
function _mint(address to, uint256 id, uint256 value, bytes memory data) internal {
    if (to == address(0)) {
        revert ERC1155InvalidReceiver(address(0));
    }

    (uint256[] memory ids, uint256[] memory values) = _asSingletonArrays(id, value);
    _updateWithAcceptanceCheck(address(0), to, ids, values, data);
}
```

#### `_mintBatch`

Function used to mint a group of tokens to a group of address.

```solidity
function _mintBatch(address to, uint256[] memory ids, uint256[] memory values, bytes memory data) internal {
    if (to == address(0)) {
        revert ERC1155InvalidReceiver(address(0));
    }

    _updateWithAcceptanceCheck(address(0), to, ids, values, data);
}
```

#### `_burn`

If you want to destroy a set of tokens of  specific tokenId.

```solidity
function _burn(address from, uint256 id, uint256 value) internal {
    if (from == address(0)) {
        revert ERC1155InvalidSender(address(0));
    }

    (uint256[] memory ids, uint256[] memory values) = _asSingletonArrays(id, value);
    _updateWithAcceptanceCheck(from, address(0), ids, values, "");
}
```

#### `_burnBatch`

Function to destroy a set of tokens with  a set of IDs.

```solidity
function _burnBatch(address from, uint256[] memory ids, uint256[] memory values) internal {
    if (from == address(0)) {
        revert ERC1155InvalidSender(address(0));
    }

    _updateWithAcceptanceCheck(from, address(0), ids, values, "");
}
```

#### `_asSingletonArrays`

Used to create array and manage the array.

```solidity
function _asSingletonArrays(uint256 element1, uint256 element2) private pure returns (uint256[] memory array1, uint256[] memory array2) {
    /// @solidity memory-safe-assembly
    assembly {
        // Load the free memory pointer
        array1 := mload(0x40)
        // Set array length to 1
        mstore(array1, 1)
        // Store the single element at the next word after the length (where content starts)
        mstore(add(array1, 0x20), element1)
        // Repeat for next array locating it right after the first array
        array2 := add(array1, 0x40)
        mstore(array2, 1)
        mstore(add(array2, 0x20), element2)
        // Update the free memory pointer by pointing after the second array
        mstore(0x40, add(array2, 0x40))
    }
}
```

This mapping is used to track the approval status of an operator.

The complete contract is given below.

```solidity
// SPDX-License-Identifier: MIT
// OpenZeppelin Contracts (last updated v5.0.0) (token/ERC1155/ERC1155.sol)

pragma solidity ^0.8.20;

import {IERC1155} from "./IERC1155.sol";
import {IERC1155MetadataURI} from "./extensions/IERC1155MetadataURI.sol";
import {ERC1155Utils} from "./utils/ERC1155Utils.sol";
import {Context} from "../../utils/Context.sol";
import {IERC165, ERC165} from "../../utils/introspection/ERC165.sol";
import {Arrays} from "../../utils/Arrays.sol";
import {IERC1155Errors} from "../../interfaces/draft-IERC6093.sol";


abstract contract ERC1155 is Context, ERC165, IERC1155, IERC1155MetadataURI, IERC1155Errors {
    using Arrays for uint256[];
    using Arrays for address[];

    mapping(uint256 id => mapping(address account => uint256)) private _balances;

    mapping(address account => mapping(address operator => bool)) private _operatorApprovals;

   
    constructor(string memory uri_) {
        _setURI(uri_);
    }

    
    function supportsInterface(bytes4 interfaceId) public view virtual override(ERC165, IERC165) returns (bool) {
        return
            interfaceId == type(IERC1155).interfaceId ||
            interfaceId == type(IERC1155MetadataURI).interfaceId ||
            super.supportsInterface(interfaceId);
    }

   
    function uri(uint256 /* id */) public view virtual returns (string memory) {
        return _uri;
    }

   
    function balanceOf(address account, uint256 id) public view virtual returns (uint256) {
        return _balances[id][account];
    }

   
    function balanceOfBatch(
        address[] memory accounts,
        uint256[] memory ids
    ) public view virtual returns (uint256[] memory) {
        if (accounts.length != ids.length) {
            revert ERC1155InvalidArrayLength(ids.length, accounts.length);
        }

        uint256[] memory batchBalances = new uint256[](accounts.length);

        for (uint256 i = 0; i < accounts.length; ++i) {
            batchBalances[i] = balanceOf(accounts.unsafeMemoryAccess(i), ids.unsafeMemoryAccess(i));
        }

        return batchBalances;
    }

    
    function setApprovalForAll(address operator, bool approved) public virtual {
        _setApprovalForAll(_msgSender(), operator, approved);
    }

    
    function isApprovedForAll(address account, address operator) public view virtual returns (bool) {
        return _operatorApprovals[account][operator];
    }

   
    function safeTransferFrom(address from, address to, uint256 id, uint256 value, bytes memory data) public virtual {
        address sender = _msgSender();
        if (from != sender && !isApprovedForAll(from, sender)) {
            revert ERC1155MissingApprovalForAll(sender, from);
        }
        _safeTransferFrom(from, to, id, value, data);
    }

    
    function safeBatchTransferFrom(
        address from,
        address to,
        uint256[] memory ids,
        uint256[] memory values,
        bytes memory data
    ) public virtual {
        address sender = _msgSender();
        if (from != sender && !isApprovedForAll(from, sender)) {
            revert ERC1155MissingApprovalForAll(sender, from);
        }
        _safeBatchTransferFrom(from, to, ids, values, data);
    }

   
    function _update(address from, address to, uint256[] memory ids, uint256[] memory values) internal virtual {
        if (ids.length != values.length) {
            revert ERC1155InvalidArrayLength(ids.length, values.length);
        }

        address operator = _msgSender();

        for (uint256 i = 0; i < ids.length; ++i) {
            uint256 id = ids.unsafeMemoryAccess(i);
            uint256 value = values.unsafeMemoryAccess(i);

            if (from != address(0)) {
                uint256 fromBalance = _balances[id][from];
                if (fromBalance < value) {
                    revert ERC1155InsufficientBalance(from, fromBalance, value, id);
                }
                unchecked {
                    // Overflow not possible: value <= fromBalance
                    _balances[id][from] = fromBalance - value;
                }
            }

            if (to != address(0)) {
                _balances[id][to] += value;
            }
        }

        if (ids.length == 1) {
            uint256 id = ids.unsafeMemoryAccess(0);
            uint256 value = values.unsafeMemoryAccess(0);
            emit TransferSingle(operator, from, to, id, value);
        } else {
            emit TransferBatch(operator, from, to, ids, values);
        }
    }

    
    function _updateWithAcceptanceCheck(
        address from,
        address to,
        uint256[] memory ids,
        uint256[] memory values,
        bytes memory data
    ) internal virtual {
        _update(from, to, ids, values);
        if (to != address(0)) {
            address operator = _msgSender();
            if (ids.length == 1) {
                uint256 id = ids.unsafeMemoryAccess(0);
                uint256 value = values.unsafeMemoryAccess(0);
                ERC1155Utils.checkOnERC1155Received(operator, from, to, id, value, data);
            } else {
                ERC1155Utils.checkOnERC1155BatchReceived(operator, from, to, ids, values, data);
            }
        }
    }

   
    function _safeTransferFrom(address from, address to, uint256 id, uint256 value, bytes memory data) internal {
        if (to == address(0)) {
            revert ERC1155InvalidReceiver(address(0));
        }
        if (from == address(0)) {
            revert ERC1155InvalidSender(address(0));
        }
        (uint256[] memory ids, uint256[] memory values) = _asSingletonArrays(id, value);
        _updateWithAcceptanceCheck(from, to, ids, values, data);
    }

    
    function _safeBatchTransferFrom(
        address from,
        address to,
        uint256[] memory ids,
        uint256[] memory values,
        bytes memory data
    ) internal {
        if (to == address(0)) {
            revert ERC1155InvalidReceiver(address(0));
        }
        if (from == address(0)) {
            revert ERC1155InvalidSender(address(0));
        }
        _updateWithAcceptanceCheck(from, to, ids, values, data);
    }

   
    function _setURI(string memory newuri) internal virtual {
        _uri = newuri;
    }

  
    function _mint(address to, uint256 id, uint256 value, bytes memory data) internal {
        if (to == address(0)) {
            revert ERC1155InvalidReceiver(address(0));
        }
        (uint256[] memory ids, uint256[] memory values) = _asSingletonArrays(id, value);
        _updateWithAcceptanceCheck(address(0), to, ids, values, data);
    }

   
    function _mintBatch(address to, uint256[] memory ids, uint256[] memory values, bytes memory data) internal {
        if (to == address(0)) {
            revert ERC1155InvalidReceiver(address(0));
        }
        _updateWithAcceptanceCheck(address(0), to, ids, values, data);
    }

       function _burn(address from, uint256 id, uint256 value) internal {
        if (from == address(0)) {
            revert ERC1155InvalidSender(address(0));
        }
        (uint256[] memory ids, uint256[] memory values) = _asSingletonArrays(id, value);
        _updateWithAcceptanceCheck(from, address(0), ids, values, "");
    }

    
    function _burnBatch(address from, uint256[] memory ids, uint256[] memory values) internal {
        if (from == address(0)) {
            revert ERC1155InvalidSender(address(0));
        }
        _updateWithAcceptanceCheck(from, address(0), ids, values, "");
    }

   
    function _setApprovalForAll(address owner, address operator, bool approved) internal virtual {
        if (operator == address(0)) {
            revert ERC1155InvalidOperator(address(0));
        }
        _operatorApprovals[owner][operator] = approved;
        emit ApprovalForAll(owner, operator, approved);
    }

    
    function _asSingletonArrays(
        uint256 element1,
        uint256 element2
    ) private pure returns (uint256[] memory array1, uint256[] memory array2) {
        /// @solidity memory-safe-assembly
        assembly {
            // Load the free memory pointer
            array1 := mload(0x40)
            // Set array length to 1
            mstore(array1, 1)
            // Store the single element at the next word after the length (where content starts)
            mstore(add(array1, 0x20), element1)

            // Repeat for next array locating it right after the first array
            array2 := add(array1, 0x40)
            mstore(array2, 1)
            mstore(add(array2, 0x20), element2)

            // Update the free memory pointer by pointing after the second array
            mstore(0x40, add(array2, 0x40))
        }
    }
}
```

</div>
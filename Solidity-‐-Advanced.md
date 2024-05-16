# Inheritance

Solidity supports multiple inheritance. The contract that inherits another contract is known as **derived** or **child contract**. The contract that gets inherited is known as the **base** or **parent contract**.

When a contract inherits from other contracts is deployed, only one contract is created; all the other base contracts are compiled into this one contract. This also means that function calls between contracts are internal.

We can only declare a state variable name in the derived contract if it does not shadow the declaration in the base contract; otherwise, it will cause an error.

The derived contract will have access to all public and internal state variables and all public, internal and external functions in the base contract to be used as its own.

`is` keyword is used to inherit another contract. The syntax is as follows,

```solidity
<derived-contract-name> is <base-contract-name>
```

In the example below, we have a contract called `BaseOne`, which contains a `struct` to store the details of a book named `Book`, and created a variable of the type `Book` named `book`. Also, we have a function called `setBook` to store values to the `book` variable.

Now we can define another contract to inherit BaseOne contract properties, let's call it DerivedOne.

```solidity
contract DerivedOne is BaseOne { }
```

Inside that, we can define a function to get the values of the struct and access it just like a variable defined in a DerivedOne contract.

Now try to run it in Remix IDE.

Now, the important thing is that in the case of inheritance, we don't need to deploy any base contract; rather, we need to deploy only the derived contract, which will contain the features of the base contract except the ones marked with appropriate access modifiers.

So just deploy the derived one and check the interaction section in Remix IDE. We can see the public function of the `BaseOne` contract and the functions available in `DerivedOne`.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract BaseOne {
   struct Book { 
        uint id;
        string title;
        string author;
   }
   
   Book public book;

   function setBook() public {
        book = Book(1001, 'Learn Blockchain Part 1', 'KBA');
   }
}

contract DerivedOne is BaseOne {
    function getBookDetails() public view returns (uint, string memory, string memory) {
        return (book.id, book.title, book.author);
   }
}
```

We don't need to write all the code in a single file; instead, we can separately write the contract in different files and use the keyword `import` to make those available in the needed file. The above example can be rewritten as two contracts shown below.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract BaseOne {
   struct Book { 
        uint id;
        string title;
        string author;
   }
   
   Book public book;

   function setBook() public {
        book = Book(1001, 'Learn Blockchain Part 1', 'KBA');
   }
}
```

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "./BaseOne.sol";

contract DerivedOne is BaseOne {
    function getBookDetails() public view returns (uint, string memory, string memory) {
        return (book.id, book.title, book.author);
   }
}
```

Using the `import` keyword we can bring in codes written in another Solidity file into our file by specifying the file name with its path.

The languages that allow multiple inheritance have to deal with some problems and one of them is called the [Diamond Problem](https://en.wikipedia.org/wiki/Multiple_inheritance#The_diamond_problem). 

Solidity uses [C3 Linearization](https://en.wikipedia.org/wiki/C3_linearization), which is an algorithmic method primarily used to get the order in which methods should be inherited if multiple inheritance are implemented.

Will see an example where this scenario occurs.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract X {}
contract A is X {}

contract C is A, X {}
```

What happens here is that Contract `C` requests Contract `X` to override Contract `A` (by specifying the inheritance order `A`, `X`), but the contradiction here is that Contract `A` itself requests to override Contract `X`. This leads to an unresolved circumstance.

The execution order of the constructor in the inheritance hierarchy will follow the linearized order.

# Function Overload

The instance in which a contract has multiple functions with the same name but different parameters is called **function overloading**.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Test {
    function sum(uint a, uint b) public pure returns(uint) {
        return a + b;
    }
    
    function sum(uint a, uint b, uint c) public pure returns(uint) {
        return a + b + c;
    }
    
    function sum(uint a, uint b, uint c, uint d) public pure returns(uint) {
        return a + b + c + d;
    }
}
```

In the below example, even though both are different types (one being contract while other being address), to an external interface, both functions will receive an address argument.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Test {
    function fun(A) public pure returns (A) { }

    function fun(address) public pure returns (address) { }
}

contract A { }
```

# Function Override

The base contract function can be overridden by the derived contract to change the behaviors of the function. For a function to be overridable, it has to be marked with the keyword `virtual`, and the overriding function has to use the `override` keyword in the function header to complete the process.

Apart from changing the process defined inside the function, the overriding function can change the function's visibility from `external` to `internal`. The function's mutability can be changed from `non-payable` to `view` and `view` to `pure`. The exception here is that `payable` functions can't be changed to any other mutability.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Test {
    function calculate(uint a, uint b) public view virtual returns(uint){
        return a + b;
    }
}

contract A is Test { 
    function calculate(uint a, uint b) public pure override returns(uint){
        return a * b;
    }
}
```

# Abstract Contract

A contract can be called an abstract contract when at least one of the functions in the contract lacks a definition. In this case, it must be marked as an abstract contract using the keyword `abstract`.

_**Note**: The contract can be marked abstract even if all the functions are defined._

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

abstract contract Test {
    function calculate(uint a, uint b) public pure returns(uint){
        return a * b;
    }
    
    function sum(uint a, uint b) public pure virtual returns(uint);
}
```

The abstract contract can't be deployed directly; it must be inherited by another contract to be deployed.

_**Note**: If the inherited contract does not define the function not defined in abstract class it too has to be marked abstract._

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

abstract contract Test {
    function calculate(uint a, uint b) public pure returns(uint) {
        return a * b;
    }
    
    function sum(uint a, uint b) public pure virtual returns(uint);
}

contract A is Test {
    function sum(uint a, uint b) public pure override returns(uint) {
        return a + b;
    }
}
```

# Constructor

The constructor is an optional function executed at the time of contract creation. The constructor can be used to run the initialization code for your contract. The keyword `constructor` is used to declare it.

If they are not initialized with the values inline, state variables are initialized with their default values before the constructor is executed.

After the constructor is run, the final code is deployed to the contract. The deployment will cost additional gas linear to the length of the code. The deployed code will include all public functions and code reachable through public functions. Constructor code and any function that is only called from the constructor will not be included in the final code.

If there is no constructor then the default one is used

```solidity
constructor() {}
```

There will be only one constructor per contract, and the constructor's visibility will be public unless it is an abstract contract. 

A specific way of using constructor is to say the address of the one who deployed the contract, which can be accessed through the global variable `msg.sender`. It always returns the address of the caller entity.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract A {
    address public owner;
    constructor () public {
        owner = msg.sender;
    }
}
```

If the constructor has arguments, they need to be passed and inherited at the time of contract creation. If a derived contract does not pass arguments, it should be marked as abstract.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.1;

contract A {
    uint number;
    constructor (uint _number) public {
        number = _number;
    }
}

contract B is A(4) { }

contract C {
    A obj = new A(4);
}

abstract contract D is A {}
```

If you want to initialize the base contract constructor inside the derived contract, it can be done as follows.

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

// Base contracts just to make this compile
contract B {
    uint x;
    
    constructor(uint _x) {
        x = _x;
    }
}
contract C {
    uint a;
    uint b;
    
    constructor(uint _a, uint _b) {
        a = _a;
        b = _b;
    }
}
contract D {
    uint y;
    
    constructor(uint _y) {
        y = _y;
    }
}

contract A is B, C, D {
    uint z;

    constructor(uint param1, uint param2, uint param3, uint param4, uint param5)
        B(param1)
        C(param2, param3)
        D(param4)
    {
        z = param5;
    }
}
```

We can also incorporate constructor with the function `modifier`. In the following example, we set the address of the entity who deploys the contract as `owner`. Using modifier, we can write a function only accessible to this particular address.

Let's try it out.

```solidity

Constructor with Function ModifierCopy
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Test {
    address public owner;
    
    constructor() {
        owner = msg.sender;    
    }
    
    modifier isOwner() {
        require(msg.sender == owner, "Not owner");
        _;
    }
    
    function changeOwner(address _owner)isOwner public {
        owner = _owner;
    }
}
```


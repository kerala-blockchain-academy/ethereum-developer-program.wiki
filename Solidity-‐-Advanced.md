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
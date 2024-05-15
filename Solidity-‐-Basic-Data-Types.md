# Integers

Integer data types are used to store numbers in Solidity contracts. There are two types of integer data types available in Solidity language.

* `uint` - is used to store unsigned integer values, which means only the positive integers along with zero. Keywords `uint8` to `uint256` in steps of 8 are used to define unsigned integer from 8 bits to 256 bits. `uint256` is the same as uint.
* `int` - is used to store signed integer values, which means both positive and negative integer numbers along with zero. Keywords `int8` to `int256` in steps of 8 are used to define signed integer from 8 bits to 256 bits. `int256` is the same as int.

Integers in Solidity are restricted into certain ranges. That is `uint32` means that it can contain values from 0 to 2**32 - 1 (** exponential, and -1 because 0 takes up one space). If any operations of two `uint32` numbers exceed these ranges, the result will be truncated which isn't good. The same is true for the `int` data type.

To declare a `uint` variable, we use the appropriate keyword for the required size then followed by the name of the variable. It is also possible to assign a value to the variable at the time of defining it.

To create a `uint` variable the following syntax is used:

```solidity
uint variable_name = value
```
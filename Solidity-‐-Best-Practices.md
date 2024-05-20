<div align="justify">

# Coding Style

This section provides current conventions for the Solidity language. The structure and many recommendations are taken from Python’s [pep8 style guide](https://www.python.org/dev/peps/pep-0008/).

The end goal is not to learn how to write or how not to write Solidity; the style conventions are solely intended to establish consistency when coding Solidity.

## Code Layout

### Indentation

Use 4 spaces per indentation level. Spaces are the preferred indentation method. Mixing tabs and spaces should be avoided.

### Blank Lines

Surround top-level declarations in the Solidity file with two blank lines. Within a contract, surround function declarations with a single blank line. Blank lines may be omitted between groups of related one-liners (such as stub functions for an abstract contract).

### Maximum Line Length

Keeping the line length to a maximum of 79 (or 99) characters, as recommended by PEP 8, helps readers easily parse the code.

Wrapped lines should conform to the following guidelines.

1. The first argument should not be attached to the opening parenthesis.
2. One, and only one, indent should be used.
3. Each argument should fall on its line.
4. The terminating element, );, should be placed on the final line by itself.

### Source File Encoding

UTF-8 or ASCII encoding is preferred.

### Order of Functions

Ordering helps readers identify which functions they can call while finding the constructor and fallback definitions easier.

Functions should be grouped according to their visibility and order:

* `constructor`
* `receive` function (if exists)
* `fallback` function (if exists)
* `external`
* `public`
* `internal`
* `private`
* Within a grouping, place the `view`, and `pure` functions last.

### Whitespace in Expressions

Avoid extraneous whitespace in the following situations:

* Immediately inside parenthesis, brackets, or braces, except for single-line function declarations.
* Immediately before a comma, semicolon.
* More than one space around an assignment or operator to align with another.
* Don’t include whitespace in the `receive` and `fallback` functions.

### Control Structures

The braces denoting the body of a contract, library, functions, and structs should:

* open on the same line as the declaration.
* close on their own line at the same indentation level as the beginning of the declaration.
* have an opening brace preceded by a single space.
* The same recommendations apply to the control structures `if`, `else`, `while`, and `for`.

Additionally, there should be a single space between the control structures `if`, `while`, and `for`, and the parenthetic block representing the conditional, as well as a single space between the conditional parenthetic block and the opening brace.

For control structures whose body contains a single statement, omitting the braces is ok if the statement is contained on a single line.

For `if` blocks that have an `else` or `else...if` clause, the `else` should be placed on the same line as the `if`’s closing brace. This is an exception compared to the rules of other block-like structures.

### Function Declaration

For short function declarations, it is recommended that the opening brace of the function body be kept on the same line as the function declaration.

The closing brace should be at the same indentation level as the function declaration.

The opening brace should be preceded by a single space.

The modifier order for a function should be:

* Visibility
* Mutability
* Virtual
* Override
* Custom modifiers

For long function declarations, it is recommended to drop each argument onto its own line at the same indentation level as the function body. The closing parenthesis and opening bracket should be placed on their own line as well at the same indentation level as the function declaration.

If a long function declaration has modifiers, then each modifier should be dropped to its own line.

Multiline output parameters and return statements should follow the same style recommended for wrapping long lines found in the Maximum Line Length section.

For constructor functions on inherited contracts whose bases require arguments, it is recommended to drop the base constructors onto new lines in the same manner as modifiers if the function declaration is long or hard to read.

When declaring short functions with a single statement, it is permissible to do it on a single line.

### Mappings

In variable declarations, do not separate the keyword mapping from its type by a space. Do not separate any nested mapping keyword from its type by whitespace.

### Variable Declarations

Declarations of array variables should not have a space between the type and the brackets.

Strings should be quoted with double quotes instead of single quotes.

_**Note**: These guidelines are intended to improve readability. Authors should use their best judgment as this unit does not try to cover all possible ways of code writing._

</div>
First compiler with state

**Done**

1. Blocks now not need to end in blank line
1. Expressions can have multiple function calls
1. Classes can now have methods, declared by `func inst` inside the class, `self` can be used inside
1. All system functions changed to methods
1. Correct handling of return values, `out` is removed
1. Array indexing works anywhere with `[index]`, `[] <type>` is removed
1. String indexing `str[index]`
1. Array and String slicing anywhere
1. Expression initialization
1. Complex else-if expressions
1. Error traceback now prints MR file information
1. Inheritance: class3es can inherit from one base class
1. Basic polymorphism: class can define `func dynamic` methods that will be overridden by inherited classes. But:
  * a class without dynamic methods should be declared using `static` instead of `class`
  * All `func dynamic` methods should have an implementation
  * All inheriting classes **must** implement all dynamic methods of it's bases - and in the same **order**
  * New dynamic methods must be added after the base class dynamic methods
1. References are automatically up-caste in simple assignment and function arguments
1. Methods can be called directly by `[class-name].[meth-name]([self], ...)`
1. `return` is added to functions end automatically - no need to add it manually
1. Basic multiple file support: allow splitting of one file to multiple files - MR2 compiler can receive multiple files and treat them as one file in the given order. Generates C file for each file where the last one includes all others.
1. Support empty references, set with `_` and test with `? [reference]`

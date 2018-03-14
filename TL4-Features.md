First "full" and "safe" compiler - all features to easily write a module, (almost) no crashes

1. Function outputs with `->` instead of `:`
1. Ignore empty lines
1. Any depth of sub-typing
1. Every reference is treated as optional
1. Specific output file
1. Generate C89 standard code
1. Enforce `var` and `copy` in primitives
1. Support `struct` and `class` types only
1. Dynamic pointer in reference
1. Function objects
1. Dynamic allocation in expression:`Type{parameters}(...)`
1. Constructors: `new(...)`
1. Managed and weak reference support
1. Use `is` and `is-not` to compare references
1. Read from stdin using `sys.getchar` and `sys.getline`
1. Add file objects `stdout`, `stdin`, `stderr`
1. Removing `EOF`, char getters now also return whether EOF reached
1. Re-support `native` to run external C code
1. Can extend generic types
1. Basic error handling 
    ```
    try
      # an error here will jump to the end of the block (and will be ignored)
    catch
      # if an error happens this block will run
    ```
1. For-each loop: `for [value] in [iterator]`, an iterator is a number, string, array, or any type with functions `has()->(Bool)`, `get()->([type])` and `next()`, [value] should be a variable of type [type]
1. Complex members
1. Change documentation to start end end with `~~~`, comment line symbol to be `;` and comment block to start with `[;` and end with `;]`
1. Verbose run-time errors, can raise with message: `raise [string expression]`
1. Multi-line strings: 
    ```
    str := "multi
        line
        string"
    ; is like
    str := "multi\nline\nstring"
    ; and
    str := "split\
        line"
    ; is like
    str := "splitline"
    ```
1. Code coverage: `mr4-compiler -t [tested-module] ...`
1. Better mocking:
    - can mock builtin functions `mock Sys.println(user String s) ...`
    - can call mocked function `func.mocked(...)`
    - can deactivate and activate mocks `func.active := false`
1. Int constants: `const Int NAME [value]`
1. Basic Enums: 
    ```
    ; decleration
    enum Name
      VALUE
      ANOTHER-VALUE
    ; usage
    Name.VALUE
    Name.length
    ```
1. Basic module system: each file should start with `module [module-name]`

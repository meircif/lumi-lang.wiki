Support features that allow writing code that will not change much in next TL steps.
This will make long-term driven coding efficient, with design, documentation, code-review and tests.

1. Support any order of decelerations - one can use stuff declared after it
1. Support any kind of expression
1. Prints clear syntax errors - with file and line of bad source code
1. Documentation
1. Automatic object initialization
1. Basic Generic types: `class Type-name{Generic-type-name}`
1. New to a reference: `new Type in expression`
1. "Special" string formatting using `*`:
    ```
    * function-name("format string with {}, execute a line for each {} in format string")
      some-function(some parameters...)
      other-function(other parameters...)
    # is same as:
    function-name("format string with ")
    some-function(some parameters...)
    function-name(", execute a line for each ")
    other-function(other parameters...)
    function-name(" in format string")
    ```
1. Line braking in functions and expressions
1. Basic Unit-tests support:
    ```
    test f-test-function-name()
      assert condition
      assert-error expression
    
    mock f-mocked-function()
      # override implementation
    ```
1. Test zero division
1. `native` is not supported
1. support `+=` and `-=`
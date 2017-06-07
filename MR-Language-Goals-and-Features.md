# Prioritized Goals

1. Enforce safe and reliable code, free from:
  * illegal memory access
  * memory corruption
  * overflows
  * unexpected crashes
  * etc...
  
2. Allow writing of efficient code, suitable for real-time embedded:

  Modern programming languages solve goal #1 by making everything dynamically allocated and garbage collected, but this is inefficient and unpredictable.  
  MR will allow as much efficiency and freedom as possible, as long as goal #1 is not harmed.
  
3. Modern, practical and convenient syntax.

# Features
* **Code generating**: MR compiler will initially generate **C code**.  
  Other "modern machine language" codes may also be generated, such as: Java (for android and other devices), iOS (for apple devices), JavaScript (for web application), and more...
* Strong typing
* [[Adaptive memory management|Memory-management]] - allowing easy trade-of between flexibility and performance by the user
* Flexible type system - allow any mix of structures and interfaces
* Exception-like error handling implemented with return values
* Strict coding conventions - all ML code should look the same
* Built-in testing and mocking support - mock function and classes can be automatically generated for tests
* Built-in documentation support
* Built-in profiling

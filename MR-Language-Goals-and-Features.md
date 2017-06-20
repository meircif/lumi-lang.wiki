# Prioritized Goals

1. **Enforce safe and reliable code**, free from:
    * illegal memory access
    * memory corruption
    * overflows
    * unexpected crashes
    * etc...

1. **Allow writing of efficient code**, suitable for real-time embedded:  
  Modern programming languages solve goal #1 by making everything dynamically allocated and garbage collected, but this is inefficient and unpredictable.  
  MR will allow as much efficiency and freedom as possible, as long as goal #1 is not harmed.

1. **Be flexible**, **easy to write**, and **easy to maintain**:  
    This goal binds together 3 different goals:
    * **Flexible** - whenever possible MR should allow choosing from a variety of options
    * **Easy to write** - Mr code should be easy to learn and writing code should be as efficient as possible
    * **Easy to maintain** - It should be easy to find an fix bugs and adding new features, even in a large and complex projects

    The above goals are bound together because no one is prioritized above the other but they sometimes contradict. MR will do its best to reach all of them with minimum harm to each one.
   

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

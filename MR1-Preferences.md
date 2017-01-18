Adding features that will make it easier to write more complex compilers:

1. better references: `user` and `owner` are generated as pointers, `var String` now initialize a pointer to `String`
1. basic classes: with only instance members
1. better expression conversion to C: `=` to `==` and `.` to `->`
1. WIP...
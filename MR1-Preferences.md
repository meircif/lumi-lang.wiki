Adding features that will make it easier to write more complex compilers:

1. better references: `user` and `owner` are generated as pointers, `var String` now initialize a pointer to `String`
1. basic classes: with only instance members
1. better expression conversion to C: `=` to `==`, `:=` to `=` and `.` to `->`, `-` can be used instead of `minus`
1. arrays support
1. update function declaration `func name ([params]): [out params]`
1. comments are copied to C
1. WIP...
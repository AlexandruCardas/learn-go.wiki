# Pointers

> A pointer in Go is a variable that holds the memory location (address) of that variable instead of a copy of its value.

Pointer type definitions are indicated with a * next to the type name

Indicate that the variable will point to a memory location

```go
var namePointer *string
```

Pointer variable values are visible with a * next to the variable name

```go
var nameValue = *namePointer
```

To read through a variable to see the pointer address use a & next to the pointer variable name

```go
var nameAddress = &namePointer
```

When you pass a variable as an argument to a function, you must pass its address `&` otherwise you are gonna pass the value only. If you pass by reference then that function can make a change to the actual value stored at that address.



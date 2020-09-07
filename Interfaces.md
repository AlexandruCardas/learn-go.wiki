# Interfaces

Do need to be enforced upon a struct

As long as we create an interface with a set of methods (contracts) which another struct satisfies, we can create functions that take in structs which abide by those rules.

## The Empty Interface

`interface {}`

- Specifies zero methods
- An empty interface may hold values of any type, these can be used by code that expects an unknown type
- Allows you to call methods and functions on types when you aren't entirely sure what will be execute
- Think the `any` type in Typescript

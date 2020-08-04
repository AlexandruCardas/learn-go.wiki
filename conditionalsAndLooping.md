# Conditionals and Looping

## `if` Statements

```go
var someVar = 9

if someVar > 10 {
    fmt.Println("Yo")
} else if someVar == 100 {
    fmt.Println("Equal to 100")
} else {
    fmt.Println("Less than 100")
}
```

```go
var city string
switch city {
case "Des Moines":
    fmt.Println("You live in Iowa")
case "Madison", "St Paul":
    fmt.Println("You live in Wisc")
default:
    fmt.Println("You are not from here")
}

var i int

switch {
case i > 10:
    fmt.Println("More than 10")
    fallthrough
case i < 10:
    fmt.Println("Less than 10")
default:
    fmt.Println("Is 10")
}

for i := 1; i < 100; i++ {
    fmt.Println(i)
}
```

In order to print out characters, you must use the correct delimiter

```go
var sentence = "This is a sentence"
for index, letter := range sentence {
    if index%2 == 0 {
        fmt.Printf("Index %d Letter %c\n", index, letter)
        fmt.Println(string(letter))
    }
}
```

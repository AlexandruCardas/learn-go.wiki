# Variables

Just like in C, you can declare variables outside of functions and they will become global.

```go
var myName, myLastName = "Alex", "Cardas"
```

```go
name := "Alex"
fmt.Print()
fmt.Println(reflect.TypeOf("Alex"))
var age int = 5
// var lol2 float64 = 4.0
// var plant string = "ficus"
// var canDrink bool = true
fmt.Printf("%s %d", "hello\n", age)
fmt.Println(reflect.TypeOf(float64(age) * 5.5))
fmt.Println(myName, myLastName)
fmt.Println(name)
```
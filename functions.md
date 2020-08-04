# Functions



You can return multiple items

You can just use the variable type once

```go
func printAge(age int) (ageOfAlex, ageOfJane int) {
    ageOfAlex = 25
    ageOfJane = 28
    return
}
```

Two variables can be assigned at the same time with multiple return statement

```go
age1, age2 := printAge(8)

```

You can return an error from a function call

```go
err := printAge(5)

if err != nil {
    fmt.Println(err.Error())
}

if err := printAge(5); err != nil {
    fmt.Println(err.Error)
}
```

## Spread Operator

Just like in JavaScript, Go also has a spread operator

```go
func main() {
    printAge(8, 22, 25, 30)
}

func printAge(ages ...int) {
    for _, value := range ages {
        fmt.Println(value)
    }
}
```

Average function

```go
func average(num1, num2, num3 float64) float64 {
    total := num1 + num2 + num3
    return total / 3
}

func main() {
    fmt.Println(average(10.0, 55, 33))
}

```

```go
func average(numbers ...float64) float64 {
    total := 0.0
    for _, number := range numbers {
        total += number
    }
    return total / float64(len(numbers))
}
```

```go
package main

import "fmt"

func average(scores [5]float64) float64 {
	total := 0.0

	for _, num := range scores {
		total += num
	}

	return total / float64(len(scores))
}

var initialPets map[string]string = map[string]string{
	"fido":     "dog",
	"penelope": "horse",
	"nancy":    "cat",
}

var initialGroceries = []string{"beans", "lemons", "chicken", "fruit"}

func doesPetExist(petName string) bool {
	_, ok := initialPets[petName]
	return ok
}

func addGroceryToList(newGroceries ...string) []string {
	foods := initialGroceries
	for _, g := range newGroceries {
		foods = append(foods, g)
	}

	return foods
}

func main() {
	// scores := [5]float64{2, 7, 8, 9}
	// fmt.Println(scores)
	//pet := "fido"
	//petExists:= doesPetExist(pet)
	//fmt.Println(petExists)

	groceryList := addGroceryToList("beets")
	fmt.Println(groceryList)
}


```
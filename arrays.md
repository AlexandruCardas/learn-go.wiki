# Arrays

These are the following array initializers

```go
func main() {
    // This array can only hold 5 elements of type float64
    var scores1 [5]float64
    // or
    var scores2 [5]float64 = [5]float64{9, 1.5, 4.5, 7, 8}
    // or
    scores3 := [5]float64{9, 1.5, 4.5, 7, 8}
    // or
    scores4:=[...]float64{9, 1.5, 4.5, 7, 8}

    fmt.Println(scores1)
    fmt.Println(scores2)
    fmt.Println(scores3)
    fmt.Println(scores4)
}
```

Iterate

```go
func main() {
    scores := [5]float64{9, 1.5, 4.5, 7, 8}

    for i, value := range scores {
        fmt.Println("index:", i, "value:", value)
    }
}

```

## Make

Make initializes and allocates space in memory for a slice, map or channel.

```go
func main() {
    // All slices are arrays
    var mySlice []int = make([]int, 5, 10)
    fmt.Println(mySlice)
    fmt.Println(len(mySlice))
    fmt.Println(cap(mySlice))
}
```

### Slicing

You can also slice like in python

```go
func main() {
    fruitArray := [5]string{"banana", "pear", "apple", "kumpquat", "peach"}

    splicedFruit := fruitArray[1:3]
    fmt.Println(splicedFruit)
    fmt.Println(len(splicedFruit)) // 2
    fmt.Println(cap(splicedFruit)) // 4
}
```

```go
func main() {
    fruitArray := [5]string{"banana", "pear", "apple", "kumpquat", "peach"}

    splicedFruit := fruitArray[1:3]

    fruitToAdd := append(splicedFruit, "cherries", "canteloupe", "lemon")

    fmt.Println(splicedFruit, fruitToAdd)
    fmt.Println(len(fruitToAdd))
    fmt.Println(cap(fruitToAdd)) // doubles once it reaches a new length by 4

}
```

## Maps

Similar to objects/maps in JavaScript

```go
func main() {
    var userEmails map[int]string = make(map[int]string)

    userEmails[1] = "user1@gmail.com"
    userEmails[2] = "user2@gmail.com"

    // modify the map
    userEmails[1] = "user3@gmail.com"

    fmt.Println(userEmails)

    // or
    users := map[int]string{
        1: "user1",
        2: "user2",
    }

    fmt.Println(users)

    // ok is used to let you know if the key:value exists or not
    firstEmail, ok := userEmails[1]
    fmt.Println(firstEmail, ok)

    if _, ok := userEmails[4]; ok {
        fmt.Println("Email exists")
    } else {
        fmt.Println("Email doesn't exists")
    }

    delete(userEmails, 2)
    fmt.Println(userEmails)
}
```
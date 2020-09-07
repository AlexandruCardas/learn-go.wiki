# GoRoutines

A Goroutine is a lightweight thread managed by the Go runtime

Implemented by adding the go keyword before executing a function

```go
func doSomethingSlow() {}

func main() {
    go doSomethingSlow()
}
```

Tells to go spin up a new thread to do that thing

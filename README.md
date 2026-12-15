```go
// over-engineered hello
hi := make(chan string, 1)
hi <- "hello?"
fmt.Println(<-hi)
```


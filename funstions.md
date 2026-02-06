we know what functions are for god's sake!

well there are some unique stuff in Go related to functions too.

```go
// basic syntax
func add(a int, b int) int {
    return a + b
}

// parameters of same type?
func add(a, b int)

// multiple returns?
func gimme() (string, string, int)
```

### variadic functions
take multiple args
```go
func sum(nums ...int) int{

}
```
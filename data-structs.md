# Arrays

```go
var nums [4]int // initializes with zero values
nums := [4]int{1,2,3}

len(nums)
```
- fixed size
- memory optimization
- constant time access

# Slices
in Go we generally use Slices instead of arrays

```go
var nums []int
// uninitialized slice is nil

nums := []int{}

var nums = make([]string, init-length, init-capacity)
```

- dynamic size
- has useful methods

# Maps

```go
m := make(map[string]int)

m := map[string]int{"sub": 10, "rub": 20}
```

> note: when accessing non-existing key, we zero value

# Range

```go
// with slice
for i, num := range nums{
    fmt.Println(num)
}

// with map
for k, v := range mapy{
    fmt.Println(k, v)
}
```
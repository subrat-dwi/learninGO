**GO doesn't have a while loop, so it is implemented using for loop.**

```go
// while loop
i := 1
for i <=3 {
    fmt.Println(i)
    i++
}

// infinite loop
for {
    fmt.Println("Hello")
}
```

## For loop

```go
for i:=0; i<5; i++ {
    fmt.Println(i)
}
```

## Range

```go
for i := range 6 {
    fmt.Println(i)
}
```

# Conditionals

```go
if condition {

} else if condtition {

} else {

}
```


# Switch Case
```go
switch i {
    case 1:
        ...
    default:
        ...
}
// break is not needed


// Type switch

whoAmI := func (i interface{}) {
    switch i.(type) {
        case int:
            fmt.Println("I'm and Integer")
    }
}
```
Why Go?
> code is compiled directly to machine code
1. less Build Time
2. fast Startup
3. Performance and Efficiency
4. Concurrency model (goroutines)
5. statically typed

# Basic Commands

Run single file > ```go run```

Run module > ```go run .```

Build binary > ```go build``` or ```go build -o app```

Initialize a module > ```go mod init <module name>```

Add/Remove Deps > ```go mod tidy```

Download dependencies > ```go mod download```

Add Dependency > ```go get example.com/pkg@vers```

Update Deps > ```go get -u```
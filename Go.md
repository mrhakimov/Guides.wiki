escape analysis
```go
var p = f()

func f() *int {
    v := 1
    return &v
}
```

zero size type (`struct{}`)
```go
p := new(int)
q := new(int)
fmt.Println(p == q) // "false"

p := new(struct{})
q := new(struct{})
fmt.Println(p == q) // "true" or "false", depending on implementation
```

Компилятор может переместить переменную со стека на кучу и с кучи на стек.

Создается новый тип, будут нужны явные касты (!= алиас)
```go
type Celsius float64
```
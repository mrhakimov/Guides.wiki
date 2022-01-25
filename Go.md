### escape analysis
```go
var p = f()

func f() *int {
    v := 1
    return &v
}
```

### zero size type (`struct{}`)
```go
p := new(int)
q := new(int)
fmt.Println(p == q) // "false"

p := new(struct{})
q := new(struct{})
fmt.Println(p == q) // "true" or "false", depending on implementation
```

### Стек и куча
Компилятор может переместить переменную со стека на кучу и с кучи на стек.

### type
Создается новый тип, будут нужны явные касты (!= алиас)
```go
type Celsius float64
```

### packages
`%v` вызывает метод `String()`, который можно переопределять.

`init` можно повторять - несколько в одном пакете или даже файле, но между `init`-ами не определен порядок.

### strings
Обращение к байту, а не символу. Длина считает количество байт.

Некорректный байт превращается в unicode replacement character '\uFFFD', поэтому строка string([]rune(s)) быть больше s.

```go
s := "abc"
b := []byte(s)
s2 := string(b)
```

тут произойдет копирование, так как строка - иммутабельная, а массив байт - мутабельный, но иногда компилятор может оптимизировать и не делать лишние копирования.

### constants
```go
const (
    a = 1
    b
    c = 2
    d
)

fmt.Println(a, b, c, d) // "1 1 2 2"

type Weekday int
const (
    Sunday Weekday = iota
    Monday
    Tuesday
)

type Flags uint
const (
    FlagUp Flags = 1 << iota // is up
    FlagBroadcast            // supports broadcast access capability
    FlagLoopback             // is a loopback interface
    FlagPointToPoint         // belongs to a point-to-point link
    FlagMulticast            // supports multicast access capability
)
```
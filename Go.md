## Basics
* В Go сделано так, что каждый файл компилируется независимо от других файлов.
* В Go стараются сделать сборщик мусора без пауз.
* В Go нет рекурсивных структур, то есть нельзя создать структуру типа:

```go
type Node struct {
	left  Node
	right Node
}
```

зато можно сделать вот так:
```go
type Node struct {
	left  *Node
	right *Node
}
```

суть в том, что с просто структурой, а не указателем, компилятор не может посчитать размер структуры. А размер любого указателя всегда понятен и константен.

#### Quotes

"Do not communicate by sharing memory. Instead, share memory by communicating."

"Semicolons are for parsers, not for people."

#### Почему тип указывается в конце, а не в начале?
In C, the declaration

```c
int* a, b;
```

declares a to be a pointer but not b; in Go

```go
var a, b *int
```

В Go нет типа float, есть только float32 или float64, потому что разработчик должен заботиться о precision. А вот int есть.

#### Различия методов T и *T
As the [Go specification](https://go.dev/ref/spec#Types) says, the method set of a type T consists of all methods with receiver type T, while that of the corresponding pointer type *T consists of all methods with receiver *T or T. That means the method set of *T includes that of T, but not the reverse.

Even in cases where the compiler could take the address of a value to pass to the method, if the method modifies the value the changes will be lost in the caller. As an example, if the Write method of [bytes.Buffer](https://go.dev/pkg/bytes/#Buffer) used a value receiver rather than a pointer, this code:

```go
var buf bytes.Buffer
io.Copy(buf, os.Stdin)
```

would copy standard input into a copy of buf, not into buf itself. This is almost never the desired behavior.

#### Почему в Go используются квадратные скобки для типов слайсов?
Чтобы без знания типов парсить такие выражения, без знания типов вот такое нельзя распарсить, например:
```cpp
a, b = w < x, y > (z)
```

### escape analysis
Компилятор может переместить переменную со стека на кучу и с кучи на стек.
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

a := [1_000_000_000]struct{}{}
fmt.Println(unsafe.Sizeof(a)) // 0
```

https://habr.com/ru/companies/oleg-bunin/articles/676332/

### type
Создается новый тип, будут нужны явные касты (!= алиас)
```go
type Celsius float64
```

В Go методы для типа можно создавать только в том пакете, где находится этот тип. В других местах нельзя.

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

### data structures
**array** - value, каждый раз копируется, **slice** - каждый раз передается по ссылке

```go
var a, b []string
fmt.Println(a == b) // invalid operation: slice can only be compared to nil
```

**map:**
В Go обращение по ключу в nil-мапе вернет нулевое значение, а set - панику.
```go
var ages map[string]int
fmt.Println(ages == nil)    // "true"
fmt.Println(len(ages) == 0) // "true"
fmt.Println(ages["alice"])  // "0"
ages["alice"] = 21          // panic
```

**set**:
```go
var s0 map[string]bool // используется по 1 лишнему биту
var s1 map[string]struct{} // не используется доп. память
```

### functions and methods
Пример **рекурсивной** анонимной функции
```go
var visit func(n *Node)
    visit = func(n *Node) {
        fmt.Fprintln(w, n.V)
        if n.L != nil {
            visit(n.L)
        }
        if n.R != nil {
            visit(n.R)
        }
    }

    visit(root)
```
* методы могут быть вызваны на nil receiver'е

### value vs pointer receivers

_**value receiver**_:
* If the receiver is a **map**, **func** or **chan**
* If the receiver is a **slice** and the method doesn't reslice or reallocate the slice, don't use a pointer to it.
* If the receiver is a small array or struct that is naturally a **value type** (for instance, something like the time.Time type), with no mutable fields and no pointers, or is just a simple basic type such as int or string, a value receiver makes sense.

_**pointer receiver**_
* If the receiver is a struct that contains a **sync.Mutex** or similar synchronizing field, the receiver must be a pointer to avoid copying.

**Note:** A value receiver can reduce the amount of garbage that can be generated; if a value is passed to a value method, an on-stack copy can be used instead of allocating on the heap. (The compiler tries to be smart about avoiding this allocation, but it can't always succeed.) Don't choose a value receiver type for this reason without profiling first.

### Embedding
* Only interfaces can be embedded within interfaces.
* Interfaces can be embedded within structs.

### Encapsulation

An example of private struct with public methods:
```go
package foobar

type foo struct {}
func (f foo) Bar() {}
func Newfoo() foo {
    return foo{}
}

// ...

package main
func main() {
    f := foobar.Newfoo()
    f.Bar()

    foobar.NewFoo().Bar()
}
```

**Note:** When memory is allocated to store a value, either through a declaration or a call of make or new, and no explicit initialization is provided, the memory is given a default initialization. Each element of such a value is set to the zero value for its type: false for booleans, 0 for integers, 0.0 for floats, "" for strings, and nil for pointers, functions, interfaces, slices, channels, and maps.

### interfaces
```go
var buf *bytes.Buffer
if debug {
    buf = new(bytes.Buffer) // enable collection of output
}
f(buf) // NOTE: subtly incorrect!

// If out is non-nil, output will be written to it.
func f(out io.Writer) {
    // ...do something...
    if out != nil {
        out.Write([]byte("done!\n"))
    }
}
```

out никогда не будет равен nil в данном примере, но если сделать тип buf - `io.Writer`, то все будет работать как задумано.
Чтобы проверка на nil работала корректно, надо чтобы и type descriptor'ы совпадали.

```go
func Foo() error {
    var err *os.PathError = nil
    // …
    return err
}

func main() {
    err := Foo()
    fmt.Println(err)        // <nil>
    fmt.Println(err == nil) // false
}
```

**Note:** An interface value is equal to nil only if both its value and dynamic type are nil. In the example above, Foo() returns [nil, *os.PathError] and we compare it with [nil, nil].

You can think of the interface value nil as typed, and nil without type doesn’t equal nil with type. If we convert nil to the correct type, the values are indeed equal.

### Type assertion
Во втором случае возникает ошибка, потому что `nil` не реализует интерфейс `io.Writer`.
```go
var w io.Writer
var rw io.ReadWriter

w = rw // io.ReadWriter is assignable to io.Writer
w = rw.(io.Writer) // fails only if rw == nil
```

### type switch
```go
func sqlQuote(x interface{}) string {
    switch v := x.(type) {
    case nil:
        return "NULL"
    case int, uint:
        return fmt.Sprintf("%d", v) // v has type interface{} here.
    case bool:
        if v {
            return "TRUE"
        }
        return "FALSE"
    case string:
        return sqlQuoteString(v) // (not shown)
    default:
        panic(fmt.Sprintf("unexpected type %T: %v", v, v))
    }
}
```

### defer
```go
func b() {
    for i := 0; i < 4; i++ {
        defer fmt.Print(i)
    }
}

fmt.Println(b()) // 3210
```

```go
func c() (i int) {
    defer func() { i++ }()
    return 1
}

fmt.Println(c()) // 2
```

В Go ошибки, которые не являются ошибками, как таковыми, называются **сентинелами**. Пример сентинела - EOF.

**defer еще полезен тем, что defer'ы могут исполняться даже в случаях, когда возникла паника, что означает, что закрытые в них ресурсы точно не утекут!!**

В случаях, когда используется recover скорее всего нужно будет использовать именованные возвращаемые значения, потому что после defer'а исполнение самой функции завершается и из defer'а нельзя ничего вернуть. А еще в defer обычно используется анонимная функция, так что return там != return из исходной функции, поэтому даже синтаксически это было бы некорректно.

defer вызывается при завершении функции и не важно где он был вызван. Поэтому надо быть осторожнее с defer'ами внутри циклов, потому что, например, соединения могут не закрываться, если цикл бесконечно крутится.

### recover
recover ловит только паники из текущей горутины, если внутри функции были созданы другие горутины, recover из текущей функции паники из этих горутин не поймает.
```go
func Parse(input string) (s *Syntax, err error) {
    defer func() {
        if p := recover(); p != nil {
            err = fmt.Errorf("internal error: %v", p)
        }
    }()
    // ...parser...
}
```

```go
func main() {
    defer func() {
        recover()
        fmt.Println("Checkpoint 1")
        panic(1)
    }()
    defer func() {
        recover()
        fmt.Println("Checkpoint 2")
        panic(2)
    }()
    panic(999)
}

// Checkpoint 2
// Checkpoint 1
// panic: 999 [recovered]
//     panic: 2 [recovered]
//     panic: 1
```

### Channels
В Go закрытый канал будет возвращать нулевое значение типа, который в нем хранится.

nil-каналы могут использоваться в select'ах. Суть в том, что пока канал имеет значение nil, селект из него никогда не срабатывает, поэтому будут срабатывать другие кейсы в селекте до того момента, пока nil-канал не перестанет быть nil.

Можно с помощью такой конструкции понять был закрыт канал или нет:
```go
go func() { // Squarer
    for {
        x, ok := <-naturals
        if !ok {
            break
        }
        squares <- x * x
    }
    close(squares)
}()
```

Абсолютно такого же поведения можно добиться используя range (он внутри как раз итерируется до тех пор, пока канал не закрыт):
```go
go func() { // Squarer
    for x := range naturals {
        squares <- x * x
    }
    close(squares)
}()
```

#### time.Tick & time.Ticker
time.Tick используется только в тех случаях, когда нужен бесконечный тикер. time.Tick это оболочка над time.Ticker, которая предоставляет только доступ в канал:

`While Tick is useful for clients that have no need to shut down the Ticker, be aware that without a way to shut it down the underlying Ticker cannot be recovered by the garbage collector; it "leaks".`

Когда у time.Ticker вызывается Stop, он не закрывает канал тикера, поэтому нужно отдельно об этом позаботиться. Короче, может быть проблема, если где-то в коде используется for на ticker.C.
```go
ticker := time.NewTicker(1 * time.Second)
done := make(chan struct{})
go func() {
    for {
        select {
        case <-done:
            return
        case <-ticker.C:
            log.Println("Hey!")
        }
    }
}()

time.Sleep(5 * time.Second)
ticker.Stop()
done <- struct{}{}
log.Println("Done")
```

В буферизованные каналы можно читать и писать из одной горутины, а в небуферизованных это вызовет дэдлок:
```go
func main() {
	ch := make(chan struct{}, 20)

	wg := sync.WaitGroup{}
	for i := 0; i < 40; i++ {
		i := i
		wg.Add(1)
		go func() {
			defer wg.Done()
			ch <- struct{}{}
			defer func() { <-ch }()
			fmt.Println(i)
			time.Sleep(100*time.Second)
		}()
	}
	wg.Wait()
}
```

## Тестирование
Так как если название файла заканчивается на _test, то такой файл будет компилироваться только вместе с тестами, и тем более он может иметь доступ, если название пакета то же (а не на _test заканчивается), можно какие-то приватные поля делать публичными для external тестов, пользуясь таким хаком:
```go
// export_test.go
package fmt

var IsSpace = isSpace
```

В тестах мы должны всегда дожидаться исполнения горутин, которые используют t *testing.T, иначе будет паника:
```go
func TestGo(t *testing.T) {
    go func() {
        for {
            time.Sleep(time.Second)
            t.Logf("tick") // This will panic
        }
    }()
}
```

## Синхронизация с общей памятью
Data race - это когда несколько горутин работают с одной переменной и хотя бы одна из них пишет в нее.
<img width="647" alt="image" src="https://github.com/mrhakimov/Guides/assets/29480849/08dba966-8fe5-49f7-81a5-09ebcb72164e">

Про второе - можно создать очередь из запросов на чтения и записи, и в отдельной горутине эту очередь разгребывать.

### sync.Cond
Реализация sync.Once через sync.Cond:
```go
type Once struct {
    done, running bool
    mu            sync.Mutex
    cond          *sync.Cond
}

func (once *Once) Do(f func()) {
    once.mu.Lock()
    defer once.mu.Unlock()
    if once.done {
        return
    }
    if once.running {
        once.cond.Wait() // releases and acquires mutex
        return
    }

    once.running = true
    once.mu.Unlock()
    f()
    once.mu.Lock()
    once.done = true
    once.cond.Broadcast()
}
```

### singleflight
В x/sync есть пакет singleflight, который позволяет дедублицировать вызовы, это как sync.Once, только дедубликация не в том смысле, что один раз на весь лайфтайм программы, а один раз на все запросы с одинаковым ключом.

### context
Контекст можно кэнселить много раз, но все следующие отмены после первого не будут иметь никакого эффекта.

## http
It is possible to not read the HTTP response body in Go. However, it is important to note that even if you do not need the response body, you should still read and discard it to ensure that the underlying network connection is properly closed and resources are freed up.

If you do not read the response body, the connection may remain open and unavailable for reuse, leading to resource waste and potential issues with scalability. Additionally, some HTTP servers may interpret the lack of a response body read as a slow client and terminate the connection prematurely.

To avoid these issues, it is recommended to always read and discard the response body, even if you do not need its contents. You can do this by calling `io.Copy(io.Discard, resp.Body)` or by simply calling `resp.Body.Close()` if you do not need to access the response body at all.

Calling `response.Body.Close()` before reading the response body will indeed cause the connection to be closed prematurely, potentially resulting in wasted resources and possibly preventing the connection from being reused for future requests. According to the documentation and best practices, the `http.Response.Body` should be closed after consuming its contents, even if those contents are ignored. 

## Runtime
### Compiler
Хорошая презентация про **Вound Check Elimination** (про то, как помогать компилятору убирать дополнительные проверки на то, что индекс лежит в пределах массива):
https://s3.amazonaws.com/bizzabo.file.upload/xJlvEwYBR1S19rJ8OZWl_A%20De%20Sarker%20-%20Common%20Patterns%20for%20Bounds%20Check%20Elimination.pdf

Пример BCE, в первом примере 4 проверки на выход за границы, во втором - одна в самом начале:
```go
func bce(b []byte, v uint32)
{
b[0] = byte(v >> 24)
b[1] = byte(v >> 16)
b[2] = byte(v >> 8)
b[3] = byte(v)
}
```

```go
func bce(b []byte, v uint32)
{
_ = b[3]
b[0] = byte(v >> 24)
b[1] = byte(v >> 16)
b[2] = byte(v >> 8)
b[3] = byte(v)
}
```

Общие правила:
* Use it ONLY to squeeze the last drop of performance
from your app. Sometimes shaving off a ms may or not
may not matter.
* Always run benchmarks.
* Check against the latest Go version. 

**ABI**:
The ABI defines how function arguments are passed, how return values are returned, and how data is laid out in memory. It also specifies how to handle data types, such as integers, floating-point numbers, and structures. The ABI is important for interoperability between different programming languages and platforms. It allows programs written in different languages to call each other's functions and exchange data in a standardized way.

ABI важен, когда нужны ассемблерные вставки в коды (например, чтобы пользоваться супер-новыми и модными инструкциями процессора и когда важна скорость), чтобы понимать как передавать аргументы в функции (через стек или регистры) и т.д..

### Garbage collector
* Есть какой-то механизм Finalizer, который позволяет, например, GC закрывать файловые дескрипторы (они в программе хранятся как просто числа и просто очистка самих этих чисел ничем не поможет).
* Есть ровно один параметр для подкручивания - GOGC - насколько процентов больше кучи может быть выделено. Если 100 - то x2 размер кучи может быть от того, что там хранится полезного. 0 вроде устанавливать нельзя, а если поставить 1, то GC будет крутиться постоянно и будет большой оверхед по CPU.
* Есть штука sync.Pool, который позволяет переиспользовать выделенные на куче объекты. Причем за ним следит GC и если долго никто не использует объект из пула, то он подчищается GC. Поэтому такую штуку самому написать нельзя - нет возможности вызвать очистку GC.
* STW - stop the world, пытаются сделать в несколько микросекунд. Для сравнения - запрос по сети может идти дольше или JSON парситься тоже дольше может.
* Mark Assist - чем больше горутина выделяет памяти на куче, тем больше она помогает GC маркировать объекты на удаление.

### Scheduler
* У шедулера GMP-модель, где G - горутина, M - тред, который может исполнять горутины, P - processors (все треды, которые выделены под нас). Все P - это суперсет всех M.
* У каждого M есть локальная очередь из горутин, которые он должен исполнить. Также есть глобальная очередь, в нее пишут, когда локальные очереди забиты.
* У шедулера есть ровно одна настройка - GOMAXPROCS (это про количество P).
* Есть work stealing - если у какого-то M закончилась очередь, он может пойти к другому M и достать и начать исполнять горутины из этой очереди.
* Если какой-то M завис на очень долгое время, то шедулер может отобрать статус M и назначить такой статус другому треду. (вспоминаем, что P >= M, поэтому можем достать какой-то другой тред из P).

Точкой прерывания любой горутины в Go может выступать вызов функции. При вызове функции вызывается morestack, который выделяет память для стека, если памяти осталось в нем мало. Внутри этого же morestack есть проверка не исполняется ли эта горутина слишком долго, если так, то она эту горутину вытеснит. А еще есть Gosched, который можно самому втыкать в код - это типа точки прерывания, которые мы сами указываем.

## sql
init вызывается, когда импортируется пакет. То есть можно импортить пакет, ничего из него не использовать, а init все равно выполнится.

Так, например, работает Open из database/sql - он регистрирует какое-то имя по импорту нужного пакета без его использования (только вызов init() нужен), которое потом можно использовать в Open.

В Go 1.10 появился OpenDB, который принимает тип Connector - лучше использовать его, где это возможно. У Open есть два существенных минуса - он использует init(), чтобы глобально в Go зарегистрировать имя драйвера, он использует DSN (строку с конфигом подключения к БД), который очень негибкий.

<img width="563" alt="image" src="https://github.com/mrhakimov/Guides/assets/29480849/e9de713d-53cf-4cd8-81bb-c13ed13414ab">

У Rows обязательно вызывать Close, иначе коннект не вернется в пул. И обязательно проверить rows.Err() в конце, чтобы убедиться, что мы смогли прочитать все-все записи, которые нам вернули.

У Exec запросов возвращаемый тип - это Result, у которого два метода LastInsertId и RowsAffected, оба driver-specific. Если LastInsertId не поддерживается, можно самому делать select for update (в конце запроса дописать `RETURNING ...`).

### Именованные аргументы и Nulls
```go
func Insert(ctx context.Context, db *sql.DB, name interface{}) {
    _, err := db.ExecContext(
        ctx,
        "INSERT INTO users(name) VALUES(@name)",
        sql.Named("name", name),
    )
    if err != nil {
        log.Fatal(err)
    }
}

...

Insert(ctx, db, nil)
Insert(ctx, db, sql.NullString{})

Insert(ctx, db, "The Shrike")
Insert(ctx, db, sql.NullString{String: "The Shrike", Valid: true})

...

var s sql.NullString
if err := rows.Scan(&s); err != nil {
    log.Fatal(err)
}

if s.Valid {
    //
} else {
    //
}
```

Connection pool, connection и транзакции все поддерживают одинаковый набор методов (PingContext, QueryContext, ...), что позволяет создавать удобные маленькие интерфейсы с нужными методами и работать со всем тремя одинаково - в одном коде.

### Транзакции
1 транзакция = 1 коннекшн из пула

Rollback у транзакции можно вызывать всегда - если произойдет Commit, то Rollback ничего не сделает. Это еще и в плане кода удобно - завел транзакцию и сразу же в defer вызвал Rollback (и не надо вставлять его после каждой проверки на ошибку).

Незавершенная транзакция (у которой не вызван Close) намного страшнее, чем невозвращенный в пул коннект. Дело в том, что БД запоминает место, где начиналась транзакция, и чем дольше висит транзакция, тем бОльший дифф БД нужно хранить => делаем транзакции максимально короткими по времени.

### Prepared statements
Плюсы: 
1) решает проблемы sql-инъекций (параметры становятся не частью запроса, они просто статичные данные и передаются в базу отдельно);
2) производительность (есть заранее распаршенный запрос и готовый план исполнения запроса, остается только подставить аргументы; по сети передается меньше данных - вместо всего запроса передается токен prepared statement'а)

Минусы: 
1) удобство;
2) производительность (2 handshakes вместо 1, поэтому для одного запроса нет смысла; иногда важно, чтобы план исполнения запроса считался каждый раз заново, чтобы исполнение было наиболее эффективным, или раньше был какой-то кэш исходя из статистики, а теперь его нет);
3) не совместимы с некоторыми режимами работы пулеров коннектов (prepared statement создается на коннект, поэтому если коннекты часто меняются - это все становится бессмысленным); stmt.QueryContext может внутри каждый раз регистрировать prepared statement для каждого нового коннекта из пула, на котором он исполняется, если он раньше не был зарегистрирован, что плохо сказывается на производительности.

### Удобства и расширения
* **github.com/jmoiron/sqlx** - есть два жирных плюса - поддерживает именованные аргументы даже в тех базах, где они не поддерживаются (PostgreSQL),  есть поддержка StructScan. Понятно, что обоих плюсов есть оверхед и не надо использовать их, если latency критичен.

* **golang.yandex/hasql** - удобная работа с многохостовыми кластерами

* **github.com/DATA-DOG/go-sqlmock** - мок базы

* **github.com/ClickHouse/clickhouse-go** - в кликхаусе нет поддержки транзакций, при этом он не любит мелкие инсерт-запросы, а хочет батчами инсертить много и редко, поэтому ребята сделали батчинг вместо транзакций (BeginTx создает пустой батч, PrepareContext и ExecContext добавляют в батч данные, Commit - отправляет запрос в кликхаус).

## Generics
* Type parameters for functions and types
* Type sets
* Type inference

Список параметров типа: [P, Q aConstraint, R anotherConstraint]. Принята конвенция, что они должны начинаться с большой буквы.

constraint = interface, но при этом type argument может быть любым типом, реализующий этот интерфейс. Скоуп type parameter от [ и до конца функции.

пример:
```go
func Sort[Elem interface{ Less(y Elem) bool }](list []Elem)
```

После вызова Sort происходит три этапа:
* подстановка (Elem заменяется на конкретный тип);
* верификация (проверка, что констрейнты выполняются);
* инстанциация (создание/кодогенерация нужных функций с нужными типами)

`Sort([]int{1, 2, 3})` просто так не заведется, потому что int - не интерфейс. Можем сделать:
```go
type myInt int

func (x myInt) Less(y myInt) bool { return x < y }
```

но это очень неудобно. Про решение будет позже.

```go
# generic interface
type Lesser[T any] interface{
  Less(y T) bool
}

# generic type
type Tree[T any] struct {
    left, right *Tree[T]
    data T
}

func (t *Tree[T]) Lookup(x T) *Tree[T] # methods can't be generic

# generic function
func min[T constraints.Ordered](x, y T) T {
    if x < y {
        return x
    }
    return y
}
```

### type sets
При добавлении дженериков, появилось такое понятие как type set - по сути расширение интерфейсов:
```go
type Ordered interface {
    Integer | Float | ~string
}
```

~T означает underlying тип T. То есть у нас мог быть `type myInt int` и для него underlying это int, эта штука как раз гарантирует, что и для myInt все будет работать, а не только для int.

Все три ниже эквивалентны:
```go
[S interface{~[]E}, E interface{}] -> [S ~[]E, E interface{}] -> [S ~[]E, E any]
```

### type inference
Рассмотрим пример:
```go
type Point []uint32

func (p Point) String() string { return "" }

func ScaleAndPrint(p Point) {
    r := Scale(p, 2)
    fmt.Println(r.String())
}
```

попробуем сделать его generic:
```go
func Scale[E constraints.Integer](s []E, c E) []E {
    r := make([]E, len(s))
    for i, v := range s {
        r[i] = v * c
    }
    return r
}
```

получим ошибку `Compiler error: (type []uint32 has no field or method String)`. Правильный вариант:
```go
func Scale[S ~[]E, E constraints.Integer](s S, c E) S
// vs
func Scale[E constraints.Integer](s []E, c E) []E
```

Есть argument type inference и constraint type inference.

В примере выше из-за первого мы понимаем, что `p is Point => S is Point`, а про 2 можем только сказать, что он `numeric`, потому что это действительно нетипизированная константа.

Соответственно, E мы понимаем уже когда делается constraint type inference, где из типа S выводится E.

Рассмотрим еще один пример:
```go
func invalid[Tx, Ty Ordered](x Tx, y Ty) Tx {
  ...
  if x < y { ...// INVALID
  ...
}
```

"<" requires that both operands have the same type

Такое тоже можно делать:
```go
func f[T any, PT interface{*T}](p PT)
```

### when to use generics
* improved static type safety
* more efficient memory use
* (significantly) better performance
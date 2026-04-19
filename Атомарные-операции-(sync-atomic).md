

### 7.1. Что такое атомарные операции

**Атомарная операция** — операция, которая выполняется как единое целое, без возможности прерывания другими горутинами или потоками. В контексте Go — это операции над примитивными типами (int, uint, pointer), которые гарантированно выполняются за один шаг на уровне процессора (или через специальные инструкции CAS).

**Пакет:** `sync/atomic`

**Назначение:** обеспечить потокобезопасный доступ к простым переменным без использования мьютексов, что даёт выигрыш в производительности.

### 7.2. Когда использовать атомики

| Сценарий | Атомик подходит? | Почему |
|----------|------------------|--------|
| Счётчик запросов | ✅ да | простая операция инкремента |
| Флаг (вкл/выкл) | ✅ да | одно значение, мало логики |
| Переключение указателя | ✅ да | CAS для lock-free структур |
| Кэш с несколькими полями | ❌ нет | нужен мьютекс или RWMutex |
| Слайс или мапа | ❌ нет | атомики не работают с коллекциями |
| Сложная бизнес-логика | ❌ нет | мьютекс проще и безопаснее |

**Общее правило:** атомики для **одного числа/указателя**, мьютекс для **всего остального**.

### 7.3. Основные функции пакета atomic (старый стиль)

Для типа `int64`:
```go
var counter int64

// Добавление (возвращает новое значение)
atomic.AddInt64(&counter, 1)
newVal := atomic.AddInt64(&counter, 5)

// Загрузка (безопасное чтение)
val := atomic.LoadInt64(&counter)

// Сохранение (безопасная запись)
atomic.StoreInt64(&counter, 100)

// Обмен (установить новое, вернуть старое)
old := atomic.SwapInt64(&counter, 200)

// Compare-And-Swap (если равно old, то установить new)
swapped := atomic.CompareAndSwapInt64(&counter, 200, 300)
```

**Для других типов:**
- `int32`: `AddInt32`, `LoadInt32`, `StoreInt32`, `SwapInt32`, `CompareAndSwapInt32`
- `uint64`: аналогично
- `uint32`, `uintptr`
- `unsafe.Pointer`: `LoadPointer`, `StorePointer`, `SwapPointer`, `CompareAndSwapPointer`
- `bool`: `LoadBool`, `StoreBool` (Go 1.19+)

**Для `int` (размерозависимый):**
```go
// int может быть 32 или 64 бита в зависимости от платформы
atomic.AddInt64(&counter, 1) // используйте конкретный размер
```

### 7.4. Типы-обёртки (Go 1.19+) — РЕКОМЕНДОВАНО

Начиная с Go 1.19, появились типобезопасные обёртки:

```go
var counter atomic.Int64
counter.Add(1)
val := counter.Load()
counter.Store(42)
old := counter.Swap(100)
swapped := counter.CompareAndSwap(100, 200)

var flag atomic.Bool
flag.Store(true)
if flag.Load() {
    // ...
}

var ptr atomic.Pointer[MyStruct]
ptr.Store(&MyStruct{})
s := ptr.Load()
```

**Преимущества обёрток:**
- Не нужно передавать указатель (методы работают со значением).
- Типобезопасность (нет риска перепутать `AddInt32` с `int64`).
- Код чище и читаемее.
- Методы те же: `Add`, `Load`, `Store`, `Swap`, `CompareAndSwap`.

### 7.5. Compare-And-Swap (CAS) — ключевая операция

**CAS** — фундаментальная операция для lock-free структур. Она атомарно проверяет, равно ли значение ожидаемому, и если да — заменяет на новое.

```go
var val atomic.Int64
val.Store(10)

// пытаемся заменить 10 на 20
if val.CompareAndSwap(10, 20) {
    fmt.Println("замена успешна")
} else {
    fmt.Println("значение изменилось кем-то другим")
}
```

**Типичный паттерн с CAS в цикле (retry loop):**
```go
var counter atomic.Int64

func increment() {
    for {
        old := counter.Load()
        new := old + 1
        if counter.CompareAndSwap(old, new) {
            break
        }
        // если не получилось, кто-то изменил между Load и CAS — пробуем снова
    }
}
```

Но для простого инкремента есть `Add`, который делает то же самое эффективнее.

**Где полезен CAS:**
- Реализация lock-free структур (очереди, стеки, счётчики ссылок).
- Атомарное обновление указателя с проверкой версии.
- Алгоритм LL/SC (load-link/store-conditional).

### 7.6. Атомики vs мьютекс: производительность

```go
// Мьютекс
var mu sync.Mutex
var counter int

func incrementMutex() {
    mu.Lock()
    counter++
    mu.Unlock()
}

// Атомик
var counter atomic.Int64

func incrementAtomic() {
    counter.Add(1)
}
```

**Сравнение (приблизительное):**
- Атомарный инкремент: ~1-5 нс (в среднем, одна инструкция CPU).
- Мьютекс (без contention): ~10-30 нс (пара syscalls? нет, futex).
- Мьютекс (с contention): может быть медленным из-за переключения контекста.

**Когда атомик может быть медленнее?**
- При сильной конкуренции (много горутин CAS-ятся) — кеш-линии прыгают между ядрами.
- Для сложных операций (несколько атомиков подряд).

**Вывод:** для простых счётчиков и флагов — атомики. Для защиты структуры данных — мьютекс.

### 7.7. Примеры использования атомиков

**Пример 1: Счётчик обработанных запросов**
```go
var processed atomic.Int64

func handler(w http.ResponseWriter, r *http.Request) {
    // обработка
    processed.Add(1)
}

func metrics() {
    ticker := time.NewTicker(10 * time.Second)
    for range ticker.C {
        fmt.Println("processed:", processed.Load())
    }
}
```

**Пример 2: Флаг остановки**
```go
var stopped atomic.Bool

func worker() {
    for !stopped.Load() {
        // работа
        time.Sleep(100 * time.Millisecond)
    }
}

func shutdown() {
    stopped.Store(true)
}
```

**Пример 3: Одноразовая инициализация (аналог sync.Once через атомик)**
```go
var initialized atomic.Bool
var config *Config

func GetConfig() *Config {
    if initialized.Load() {
        return config
    }
    // редкий случай: гонка на инициализацию
    // лучше использовать sync.Once, но можно и так:
    mu.Lock()
    defer mu.Unlock()
    if !initialized.Load() {
        config = loadConfig()
        initialized.Store(true)
    }
    return config
}
```

**Пример 4: Lock-free счётчик ссылок (очень упрощённо)**
```go
type RefCounted struct {
    refs atomic.Int32
    data string
}

func NewRefCounted(data string) *RefCounted {
    rc := &RefCounted{data: data}
    rc.refs.Store(1)
    return rc
}

func (rc *RefCounted) Retain() {
    rc.refs.Add(1)
}

func (rc *RefCounted) Release() {
    if rc.refs.Add(-1) == 0 {
        // никто больше не ссылается, можно уничтожить
    }
}
```

### 7.8. Подводные камни и ловушки

**Ловушка 1: Атомарность не означает линейную согласованность для нескольких операций**

```go
var a, b atomic.Int64

// НЕ атомарно! Между Load a и Load b может измениться
func getPair() (int64, int64) {
    return a.Load(), b.Load()
}

// НЕ атомарно! Между Store a и Store b другой поток увидит промежуточное состояние
func setPair(x, y int64) {
    a.Store(x)
    b.Store(y)
}
```

Для двух связанных переменных нужен мьютекс.

**Ловушка 2: CAS в цикле без задержки (агрессивное spinning)**

```go
for {
    old := ptr.Load()
    if ptr.CompareAndSwap(old, new) {
        break
    }
    // без GOMAXPROCS>1 может привести к livelock
    runtime.Gosched() // лучше добавить
}
```

**Ловушка 3: Использование атомиков для слайсов/мап**
```go
var slice atomic.Pointer[[]int]
// можно атомарно заменить весь слайс, но нельзя атомарно append к нему
```

**Ловушка 4: `atomic.Value` и типы**
```go
var val atomic.Value
val.Store(42)      // int
val.Store("hello") // panic: inconsistent types (int vs string)
```
`atomic.Value` требует, чтобы все сохраняемые значения были одного типа.

**Ловушка 5: `atomic.Value` и копирование больших структур**

```go
var val atomic.Value
big := make([]byte, 1024*1024) // 1 МБ
val.Store(big) // копирует структуру slice (24 байта), не данные
// хорошо: копируется заголовок, не данные
```

### 7.9. atomic.Value — контейнер для любого типа

`atomic.Value` может атомарно хранить значение любого типа (но тип должен быть согласован).

```go
var config atomic.Value
config.Store(loadConfig())

// в другой горутине
cfg := config.Load().(*Config)
```

**Методы:**
- `Store(v any)` — сохранить значение (panic, если тип не совпадает с предыдущим)
- `Load() any` — загрузить значение (возвращает nil, если Store не вызывался)
- `Swap(v any) (old any)` — обменять (Go 1.19+)
- `CompareAndSwap(old, new any) (swapped bool)` — CAS (Go 1.19+)

**Пример: потокобезопасный кэш конфигурации**
```go
type Config struct {
    Timeout time.Duration
    MaxConn int
}

var currentConfig atomic.Value

// обновление конфигурации (редко)
func UpdateConfig(cfg *Config) {
    currentConfig.Store(cfg)
}

// чтение конфигурации (часто)
func GetConfig() *Config {
    return currentConfig.Load().(*Config)
}
```

### 7.10. Сравнение: атомик vs мьютекс vs канал

| Критерий | atomic | sync.Mutex | канал |
|----------|--------|------------|-------|
| **Скорость** | очень быстро | средне (при contention медленно) | медленно (относительно) |
| **Сложность** | низкая (для простых операций) | средняя | средняя |
| **Тип данных** | только примитивы + указатели | любые | любые (через отправку) |
| **Блокировка** | не блокирует (spin loop) | блокирует | блокирует |
| **Много операций** | не подходит (нужен мьютекс) | подходит | подходит |
| **Связанные переменные** | ❌ нет | ✅ да | ✅ да (через структуру) |

### 7.11. Шпаргалка по атомикам

| Тип данных | Старый стиль | Новый стиль (Go 1.19+) |
|------------|--------------|------------------------|
| int32 | `AddInt32`, `LoadInt32`, `StoreInt32` | `atomic.Int32` |
| int64 | `AddInt64`, `LoadInt64`, `StoreInt64` | `atomic.Int64` |
| uint32 | `AddUint32`, ... | `atomic.Uint32` |
| uint64 | `AddUint64`, ... | `atomic.Uint64` |
| bool | нет (через uint32) | `atomic.Bool` |
| unsafe.Pointer | `LoadPointer`, `StorePointer` | `atomic.Pointer[T]` |
| любой тип | `atomic.Value` | `atomic.Value` |

**Базовые операции:**
```go
v.Add(delta)           // прибавить
v.Load()               // прочитать
v.Store(val)           // записать
v.Swap(new) → old      // обменять
v.CompareAndSwap(old, new) → bool // CAS
```

### 7.12. Частые вопросы на собеседовании

**Q: Чем атомик отличается от мьютекса?**  
A: Атомик работает на уровне процессора (одна инструкция), не блокирует горутину (может крутиться в CAS-цикле). Мьютекс переводит горутину в спящий режим при конкуренции.

**Q: Когда атомик быстрее мьютекса?**  
A: При низкой конкуренции и простых операциях (счётчики, флаги). При высокой конкуренции атомики могут проигрывать из-за когерентности кешей.

**Q: Что такое CAS?**  
A: Compare-And-Swap — атомарная операция, которая сравнивает значение с ожидаемым и при совпадении заменяет на новое. Основа lock-free структур.

**Q: Можно ли атомарно обновить два несвязанных поля?**  
A: Нет. Для этого нужен мьютекс или реорганизация данных (например, объединить поля в структуру и использовать `atomic.Pointer`).

**Q: Что произойдёт, если использовать `atomic.Value` с разными типами?**  
A: Panic. Тип фиксируется при первом `Store`.

**Q: Атомарны ли операции с `atomic.Value` для больших структур?**  
A: Да, сама операция атомарна, но копируется только указатель/заголовок структуры, а не сами данные.

**Q: Нужен ли мьютекс для чтения счётчика, который только инкрементится?**  
A: Нет, достаточно атомика. Но для безопасного чтения используйте `Load`.

---
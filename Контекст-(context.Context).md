### Что такое контекст

`context.Context` — стандартный интерфейс в Go для передачи **сигналов отмены**, **таймаутов/дедлайнов** и **сквозных значений** (scoped values) через границы API и между горутинами.

```go
type Context interface {
    Deadline() (deadline time.Time, ok bool)
    Done() <-chan struct{}
    Err() error
    Value(key any) any
}
```

**Методы:**
- `Done()` — возвращает канал, который закрывается, когда контекст отменён или истёк таймаут/дедлайн.
- `Err()` — причина отмены: `context.Canceled` или `context.DeadlineExceeded`.
- `Deadline()` — время, когда контекст будет автоматически отменён (если задан).
- `Value(key)` — значение, связанное с ключом (для request-scoped данных).

### Корневые контексты

```go
ctx := context.Background() // пустой корневой контекст, никогда не отменяется
ctx := context.TODO()       // когда не определились, какой контекст использовать
```

- `Background()` — используется в `main()`, тестах, инициализации.
- `TODO()` — временно, как заглушка. Линтеры подсвечивают, чтобы не забыть заменить.

### Производные контексты (функции-конструкторы)

| Функция | Назначение |
|---------|------------|
| `WithCancel(parent)` | Возвращает копию parent с возможностью ручной отмены через `cancel()` |
| `WithTimeout(parent, duration)` | Автоматическая отмена через duration |
| `WithDeadline(parent, time)` | Автоматическая отмена к определённому моменту времени |
| `WithValue(parent, key, val)` | Добавляет значение к контексту (без отмены) |

**Все они возвращают новый контекст + cancel-функцию (кроме `WithValue`).**

###  `WithCancel` — ручная отмена

```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel() // важно! предотвращает утечку

go worker(ctx)

// через какое-то время решаем отменить
if condition {
    cancel()
}
```

**Как это работает:**
- `cancel()` закрывает канал `ctx.Done()`.
- Все горутины, которые слушают `ctx.Done()`, получают сигнал.
- `cancel()` можно вызывать несколько раз (безопасно, второй и последующие вызовы ничего не делают).

**Правило:** всегда вызывайте `cancel` через `defer` (или явно), даже если контекст не предполагается отменять — это освобождает внутренние ресурсы.

### `WithTimeout` и `WithDeadline` — автоматическая отмена

```go
// отмена через 5 секунд
ctx, cancel := context.WithTimeout(parent, 5*time.Second)
defer cancel()

// отмена в конкретное время
deadline := time.Now().Add(5 * time.Second)
ctx, cancel := context.WithDeadline(parent, deadline)
defer cancel()
```

**Разница:**
- `WithTimeout` — относительный интервал.
- `WithDeadline` — абсолютное время.

**Пример использования в HTTP-запросе:**
```go
func fetchAPI(url string) error {
    ctx, cancel := context.WithTimeout(context.Background(), 3*time.Second)
    defer cancel()
    
    req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
    _, err := http.DefaultClient.Do(req)
    return err
}
```

###  Проверка отмены в горутинах

**Способ 1: `select` с `ctx.Done()` (рекомендуется)**
```go
func worker(ctx context.Context) {
    for {
        select {
        case <-ctx.Done():
            fmt.Println("отмена:", ctx.Err())
            return
        default:
            // обычная работа
            time.Sleep(100 * time.Millisecond)
        }
    }
}
```

**Способ 2: проверка `ctx.Err()`**
```go
if ctx.Err() != nil {
    return ctx.Err()
}
```

**Важно:** `ctx.Err()` возвращает `nil`, пока контекст не отменён. После отмены — `context.Canceled` или `context.DeadlineExceeded`.

### 5.7. `WithValue` — передача сквозных данных

```go
type userIDKey struct{} // уникальный тип-ключ (рекомендуется)

ctx := context.WithValue(parent, userIDKey{}, 42)
userID := ctx.Value(userIDKey{}).(int)
```

**Ключевые правила (очень важные!):**
1. **Ключи должны быть сравнимы** (`==`).
2. **Используйте собственные типы для ключей**, а не строки/инты (чтобы избежать коллизий между пакетами).
   - Плохо: `ctx.Value("userID")`
   - Хорошо: `ctx.Value(userIDKey{})`
3. **Значения должны быть иммутабельными** (не изменяемыми после создания).
4. **Не используйте `WithValue` для передачи опциональных параметров функций** — для этого есть явные аргументы.
5. `WithValue` не связан с отменой, это отдельный механизм.

**Когда использовать `WithValue`:**
- Request-scoped данные в HTTP-обработчиках (ID пользователя, ID запроса, токен аутентификации).
- Middleware, которые обогащают контекст информацией.
- Трассировка (trace ID, span ID).

**Когда не использовать:**
- Для передачи всех параметров в функцию (делайте явные аргументы).
- В библиотечном коде (если только это не стандартный паттерн типа `context`).

### Правила передачи контекста в Go

1. **Контекст всегда первый параметр функции** (по соглашению).
   ```go
   func DoSomething(ctx context.Context, arg int) error
   ```

2. **Не храните контекст в структурах** (за исключением стандартных, как `http.Request`). Контекст передаётся явно по цепочке вызовов.

3. **Не передавайте `nil` контекст**. Используйте `context.TODO()`, если не уверены.

4. **Контекст потокобезопасен**. Можно передавать в разные горутины одновременно.

5. **Контекст неизменяемый**. После создания его нельзя изменить, можно только создать новый на основе старого.

### Утечки контекста и как их избежать

**Утечка возникает, если не вызвать `cancel()`:**

```go
// УТЕЧКА: cancel не вызывается
ctx, _ := context.WithCancel(parent) // игнорируем cancel
go worker(ctx)
// worker будет висеть вечно, даже если уже не нужен
```

**Правильно:**
```go
ctx, cancel := context.WithCancel(parent)
defer cancel() // или вызвать явно, когда работа завершена
```

**Что утекает:**
- Внутренние горутины, следящие за таймаутами.
- Таймеры (для `WithTimeout`/`WithDeadline`).
- Память, выделенная под структуры контекста.

### Примеры использования в реальном коде

**Пример 1: graceful shutdown**
```go
func main() {
    ctx, cancel := context.WithCancel(context.Background())
    defer cancel()
    
    // перехват сигналов ОС
    sigCh := make(chan os.Signal, 1)
    signal.Notify(sigCh, syscall.SIGINT, syscall.SIGTERM)
    
    go func() {
        <-sigCh
        cancel() // сигнал → отмена
    }()
    
    server := &http.Server{Addr: ":8080"}
    go server.ListenAndServe()
    
    <-ctx.Done() // ждём отмены
    server.Shutdown(context.Background())
}
```

**Пример 2: отмена при ошибке в группе горутин (с errgroup)**
```go
import "golang.org/x/sync/errgroup"

func main() {
    g, ctx := errgroup.WithContext(context.Background())
    
    g.Go(func() error {
        return fetchData(ctx, "url1")
    })
    g.Go(func() error {
        return fetchData(ctx, "url2")
    })
    
    if err := g.Wait(); err != nil {
        fmt.Println("ошибка:", err) // первая ошибка отменяет контекст
    }
}
```

**Пример 3: таймаут на операцию**
```go
func withTimeout() error {
    ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
    defer cancel()
    
    ch := make(chan int)
    go longOperation(ch)
    
    select {
    case res := <-ch:
        fmt.Println("результат:", res)
        return nil
    case <-ctx.Done():
        return ctx.Err() // context.DeadlineExceeded
    }
}
```

###  Частые вопросы на собеседовании

**Q: Зачем нужен контекст?**  
A: Для отмены горутин, таймаутов, дедлайнов и передачи сквозных данных (request-scoped).

**Q: В чём разница между `context.Background()` и `context.TODO()`?**  
A: `Background` — корневой контекст для `main`, тестов. `TODO` — временная заглушка, сигнал, что нужно заменить на реальный.

**Q: Нужно ли вызывать `cancel`, если контекст создан через `WithTimeout`?**  
A: Да, через `defer cancel()` — это освобождает внутренние ресурсы (таймеры).

**Q: Можно ли использовать контекст после вызова `cancel`?**  
A: Канал `Done()` уже закрыт, `Err()` вернёт ошибку. Новых значений через `WithValue` добавить нельзя (контекст неизменяемый).

**Q: Как передать значение через контекст безопасно?**  
A: Использовать собственный тип ключа, не строку/инт. Значение должно быть иммутабельным.

**Q: Почему нельзя хранить контекст в структуре?**  
A: Это нарушает явный поток данных и может привести к неожиданным задержкам жизни контекста. Исключение — стандартные типы, такие как `http.Request`.

**Q: Что будет, если не проверить `ctx.Done()` в горутине?**  
A: Горутина не узнает об отмене и будет работать вечно → утечка.

**Q: Как отменить все дочерние горутины?**  
A: Передать им один и тот же контекст (или контекст, созданный от одного родителя). При вызове `cancel()` у родителя отменятся все дочерние.

**Q: В чём разница между `cancel` и закрытием канала?**  
A: `cancel` — стандартизированный способ, встроенный в `context`. Он закрывает канал `Done()` и устанавливает `Err()`. Но под капотом это то же закрытие канала.

### Шпаргалка по контексту

| Конструктор | Отмена | Возвращает |
|-------------|--------|------------|
| `Background()` / `TODO()` | нет | контекст |
| `WithCancel(parent)` | вручную (cancel) | ctx, cancel |
| `WithTimeout(parent, d)` | автоматически через d | ctx, cancel |
| `WithDeadline(parent, t)` | автоматически к t | ctx, cancel |
| `WithValue(parent, k, v)` | нет (наследует родителя) | ctx |

**Проверка отмены:**
```go
select {
case <-ctx.Done():
    return ctx.Err()
default:
    // продолжать работу
}
```

**Правила:**
- Контекст — всегда первый параметр.
- Всегда вызывайте `cancel` (defer).
- Не храните контекст в структурах.
- Не передавайте `nil` контекст.
- Для значений — собственный тип ключа, иммутабельные значения.

---


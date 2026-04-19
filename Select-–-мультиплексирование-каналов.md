`select` — управляющая конструкция, позволяющая горутине ожидать операций над несколькими каналами одновременно. Это аналог `switch`, но для каналов.  

Как только один из `case` готов к выполнению (чтение/запись не блокируется), `select` выполняет его. Если несколько готовы — выбирается **случайный**.


```go
select {
case msg := <-ch1:
    fmt.Println("получено из ch1:", msg)
case ch2 <- 42:
    fmt.Println("отправлено 42 в ch2")
case <-time.After(1 * time.Second):
    fmt.Println("таймаут")
default:
    fmt.Println("ни один канал не готов")
}
```


Неблокирующий `select` с `default`

Используется для проверки канала без ожидания:

```go
select {
case v := <-ch:
    fmt.Println("получили:", v)
default:
    fmt.Println("канал пуст, не блокируемся")
}
```

То же для отправки:

```go
select {
case ch <- 42:
    fmt.Println("отправили")
default:
    fmt.Println("канал полон или нет получателя, не блокируемся")
}
```

Таймауты через `select`

```go
select {
case res := <-resultChan:
    fmt.Println("результат:", res)
case <-time.After(2 * time.Second):
    fmt.Println("таймаут 2 секунды")
}
```

**Важно:** `time.After` создаёт канал, который получит значение через указанное время. Но таймер не будет собран GC, пока не сработает. В критичных по производительности местах лучше использовать `context.WithTimeout` и явно отменять контекст.

`select` с `nil`-каналами

`nil`-канал никогда не готов (чтение/запись на нём блокируются навсегда). Используется для отключения веток `select` динамически.

```go
ch1 := make(chan int)
var ch2 chan int // nil

go func() {
    time.Sleep(1 * time.Second)
    ch1 <- 42
}()

select {
case v := <-ch1:
    fmt.Println("ch1:", v)
case v := <-ch2: // эта ветка никогда не выполнится
    fmt.Println("ch2:", v)
}
```

**Паттерн «динамическое отключение»**:

```go
ch := make(chan int)
var stopCh chan struct{} // nil, пока не нужен

// позже инициализируем
stopCh = make(chan struct{})
go func() {
    time.Sleep(2 * time.Second)
    close(stopCh)
}()

for {
    select {
    case v := <-ch:
        fmt.Println(v)
    case <-stopCh: // теперь не nil, отработает
        fmt.Println("стоп")
        return
    }
}
```

### 3.9. Пустой `select{}`

```go
func main() {
    go func() {
        // делаем что-то
        time.Sleep(10 * time.Second)
    }()
    select {} // блокировка навсегда, программа не завершится
}
```

Используется в программах-демонах, где нужно держать `main` живым, пока работают фоновые горутины (но обычно лучше использовать `WaitGroup`).

### 3.10. Цикл с `select` (частая идиома)

Бесконечный цикл обработки сообщений:

```go
func worker(ctx context.Context, ch <-chan Task) {
    for {
        select {
        case <-ctx.Done():
            return
        case task, ok := <-ch:
            if !ok {
                return // канал закрыт
            }
            process(task)
        }
    }
}
```

### 3.11. Подводные камни и ловушки

**Ловушка 1: `select` в цикле без `default` может ждать вечно**

```go
for {
    select {
    case <-stop:
        return
    // нет default, если stop не готов — блокировка, цикл не продолжается
    }
}
```

**Ловушка 2: забыли проверить `ok` при чтении из закрытого канала**

```go
select {
case v := <-ch:
    // если канал закрыт, v == zero value, но мы не знаем об этом
}
```

**Ловушка 3: утечка горутины из-за таймаута**

```go
select {
case <-ch:
case <-time.After(1 * time.Second):
}
```
Если `ch` никогда не получит сигнал, таймер сработает, но `time.After` создал объект `Timer`, который будет висеть до срабатывания. В долгоживущем приложении это может накапливаться. Лучше:

```go
timer := time.NewTimer(1 * time.Second)
select {
case <-ch:
    timer.Stop()
case <-timer.C:
}
```

**Ловушка 4: `select` с `break` выходит только из `select`, а не из цикла**

```go
for {
    select {
    case <-stop:
        break // выходит из select, но не из for → бесконечный цикл
    }
}
```
Решение: использовать `return` или метку:

```go
loop:
for {
    select {
    case <-stop:
        break loop
    }
}
```
Примеры использования `select`

**Паттерн «ор-канал» (объединение сигналов)**

```go
func or(channels ...<-chan struct{}) <-chan struct{} {
    out := make(chan struct{})
    go func() {
        defer close(out)
        for {
            select {
            case <-out:
                return
            default:
                for _, ch := range channels {
                    select {
                    case <-ch:
                        return
                    default:
                    }
                }
            }
        }
    }()
    return out
}
```

**Ожидание завершения одной из нескольких горутин**

```go
done1 := make(chan struct{})
done2 := make(chan struct{})
// запускаем две горутины
select {
case <-done1:
    fmt.Println("первая завершилась")
case <-done2:
    fmt.Println("вторая завершилась")
}
```

### 3.13. Частые вопросы на собеседовании по `select`

**Q: Чем отличается `select` от `switch`?**  
A: `select` работает с каналами и блокируется, пока один из каналов не будет готов. `switch` работает со значениями и не блокируется.

**Q: Какой приоритет у `case` в `select`?**  
A: Нет приоритета. Если несколько готовы — выбирается случайный.

**Q: Можно ли использовать `select` с одним `case`?**  
A: Да, `select { case <-ch: }` — просто ожидание одного канала (эквивалентно `<-ch`).

**Q: Что произойдёт, если в `select` все каналы `nil`?**  
A: `select` заблокируется навсегда (deadlock, если нет других горутин).

**Q: Как сделать неблокирующую отправку в канал?**  
A: `select { case ch <- val: default: }`.

**Q: Можно ли использовать `select` для таймаутов без `time.After`?**  
A: Да, с `time.NewTimer` и `timer.C`, но `time.After` короче для простых случаев.

**Q: В чём разница между `select` с `default` и проверкой `len(ch)`?**  
A: `len(ch)` показывает текущую длину буфера, но между проверкой и операцией состояние может измениться (гонка). `select` с `default` атомарно проверяет и выполняет операцию, если возможно.



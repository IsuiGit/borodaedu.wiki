# Arc

```
A thread-safe reference-counting pointer. Arc stands for Atomically Reference Counted.

The type Arc<T> provides shared ownership of a value of type T, allocated in the heap. Invoking clone on Arc produces a new Arc instance, which points to the same allocation on the heap as the source Arc, while increasing a reference count. When the last Arc pointer to a given allocation is destroyed, the value stored in that allocation (often referred to as “inner value”) is also dropped.

Shared references in Rust disallow mutation by default, and Arc is no exception: you cannot generally obtain a mutable reference to something inside an Arc. If you need to mutate through an Arc, use Mutex, RwLock, or one of the Atomic types.

Note: This type is only available on platforms that support atomic loads and stores of pointers, which includes all platforms that support the `std` crate but not all those which only support alloc. This may be detected at compile time using #[cfg(target_has_atomic = "ptr")].
```

Потокобезопасный указатель подсчета ссылок. «Arc» означает «Atomically Reference Counted» (атомарный подсчет ссылок).

## Создание Arc объекта

```rust
use std::sync::Arc;
use std::thread;

let five = Arc::new(5);

for _ in 0..10 {
    let five = Arc::clone(&five);

    thread::spawn(move || {
        println!("{five:?}");
    });
}
```

# Mutex

```
При работе с многопоточными программами на Rust крайне важно защитить общие данные от одновременного доступа, который может привести к гонке данных (data race) и непредсказуемому поведению. Для управления доступа к общим ресурсам язык Rust предоставляет такой инструмент как мьютекс (mutex - сокращение от "mutual exclusion" - "взаимное исключение"). Мьютекс представляет примитив синхронизации в Rust, который помогает защитить общие данные в нескольких потоках и который гарантирует, что только один поток может одновременно получить доступ к защищенным данным, предотвращая гонку данных.

Мьютекс реализован как смарт-указатель Mutex, который присутствует в стандартной библиотеке Rust в модуле std::sync. Для управления доступом Mutex предоставляет метод lock. Когда поток получает блокировку с помощью метода lock(), это гарантирует, что никакие другие потоки не смогут одновременно изменять или получать доступ к защищенным данным. Этот механизм синхронизации необходим для предотвращения гонок за данными и обеспечения упорядоченного выполнения параллельного кода.

Кроме того, мьютекс обеспечивает защиту от потенциальных утечек ресурсов, автоматически снимая блокировку, когда блокировка мьютекса (обычно представленная в виде переменной) выходит за пределы области действия. Этот механизм автоматического снятия упрощает управление блокировками и снижает вероятность случайного возникновения взаимоблокировок или других проблем синхронизации в программах Rust.
```

# Создание Mutex

```rust
use std::sync::Mutex;
 
fn main() {
 
    let data = Mutex::new(22); //  создаем мьютекс для доступа к общему ресурсу - числу 22
 
    {
        let mut guard = data.lock().unwrap(); // блокируем мьютекс, получаем доступ к ресурсу
        *guard *= 2; // различные действия с ресурсом
    } // после завершения области действия блокировки Mutex автоматически разблокируется
 
    println!("Data: {:?}", data.lock().unwrap()); // Data: 44
}
```

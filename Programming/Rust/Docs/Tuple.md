
# `tuple` (примитивный тип)

Конечная гетерогенная последовательность вида `(T, U, ..)`.

Разберём по частям:

- **Конечная (finite).** У кортежа есть длина. Например, кортеж длины `3`:

  ```rust
  ("hello", 5, 'c');
  ```

  «Длину» здесь также иногда называют «арностью» (*arity*): каждый кортеж другой длины — это отдельный, отличный тип.

- **Гетерогенная (heterogeneous).** Это означает, что элементы кортежа могут иметь разные типы. У кортежа выше тип:

  ```rust
  (&'static str, i32, char)
  ```

- **Последовательность (sequence).** К элементам можно обращаться по позиции — это называется «индексацией кортежа» (*tuple indexing*) и выглядит так:

  ```rust
  let tuple = ("hello", 5, 'c');

  assert_eq!(tuple.0, "hello");
  assert_eq!(tuple.1, 5);
  assert_eq!(tuple.2, 'c');
  ```

Последовательная природа кортежа проявляется и в реализациях различных трейтов. Например, в [`PartialOrd`](https://doc.rust-lang.org/std/cmp/trait.PartialOrd.html) и [`Ord`](https://doc.rust-lang.org/std/cmp/trait.Ord.html) элементы сравниваются по порядку, пока не встретится первая пара неравных элементов.

Подробнее о кортежах см. в [книге](https://doc.rust-lang.org/book/ch03-02-data-types.html#the-tuple-type).

## Реализации трейтов

В документации используется сокращённая запись `(T₁, T₂, …, Tₙ)` для обозначения кортежей произвольной длины. Когда она используется, любое ограничение трейта, указанное для `T`, применяется к каждому элементу кортежа независимо. Это удобная нотация для избежания повторов в документации, а не валидный синтаксис Rust.

Из-за временного ограничения системы типов Rust следующие трейты реализованы только для кортежей арности 12 или меньше. В будущем это может измениться:

- [`PartialEq`](https://doc.rust-lang.org/std/cmp/trait.PartialEq.html)
- [`Eq`](https://doc.rust-lang.org/std/cmp/trait.Eq.html)
- [`PartialOrd`](https://doc.rust-lang.org/std/cmp/trait.PartialOrd.html)
- [`Ord`](https://doc.rust-lang.org/std/cmp/trait.Ord.html)
- [`Debug`](https://doc.rust-lang.org/std/fmt/trait.Debug.html)
- [`Default`](https://doc.rust-lang.org/std/default/trait.Default.html)
- [`Hash`](https://doc.rust-lang.org/std/hash/trait.Hash.html)
- [`From<[T; N]>`](https://doc.rust-lang.org/std/convert/trait.From.html)

Следующие трейты реализованы для кортежей любой длины. Эти реализации генерируются компилятором автоматически, поэтому не ограничены отсутствующими возможностями языка:

- [`Clone`](https://doc.rust-lang.org/std/clone/trait.Clone.html)
- [`Copy`](https://doc.rust-lang.org/std/marker/trait.Copy.html)
- [`Send`](https://doc.rust-lang.org/std/marker/trait.Send.html)
- [`Sync`](https://doc.rust-lang.org/std/marker/trait.Sync.html)
- [`Unpin`](https://doc.rust-lang.org/std/marker/trait.Unpin.html)
- [`UnwindSafe`](https://doc.rust-lang.org/std/panic/trait.UnwindSafe.html)
- [`RefUnwindSafe`](https://doc.rust-lang.org/std/panic/trait.RefUnwindSafe.html)

## Примеры

Базовое использование:

```rust
let tuple = ("hello", 5, 'c');

assert_eq!(tuple.0, "hello");
```

Кортежи часто используют как тип возвращаемого значения, когда нужно вернуть больше одного значения:

```rust
fn calculate_point() -> (i32, i32) {
    // Вычислений тут нет — это не суть примера
    (4, 5)
}

let point = calculate_point();

assert_eq!(point.0, 4);
assert_eq!(point.1, 5);

// В сочетании с сопоставлением с образцом (pattern matching) получается удобнее.

let (x, y) = calculate_point();

assert_eq!(x, 4);
assert_eq!(y, 5);
```

Однородные кортежи можно создавать из массивов подходящей длины:

```rust
let array: [u32; 3] = [1, 2, 3];
let tuple: (u32, u32, u32) = array.into();
```

## Примечания по отдельным реализациям (из API)

- **`Default` для `(T₁, ..., Tₙ)`** (до 12 элементов, где каждый `T: Default`): возвращает кортеж из значений по умолчанию для каждого элемента.
- **`Debug` / `Eq` / `Ord` / `PartialOrd` / `Hash`**: реализованы покомпонентно (до 12 элементов).
- **`From<(T₁, ..., Tₙ)> for [T; N]` и `From<[T; N]> for (T₁, ..., Tₙ)`** (до 12 элементов): преобразование между однородным кортежем и массивом той же длины.
- **`Extend<(T₁, ..., Tₙ)>` для кортежа коллекций** (где каждый элемент-кортеж коллекций реализует `Extend`): позволяет расширять сразу несколько коллекций из итератора кортежей (удобно как «обратная операция» к `Iterator::unzip`).
- **`FromIterator<(T₁, ..., Tₙ)>` для кортежа коллекций** (где элементы реализуют `Default + Extend`): собирает итератор кортежей в кортеж коллекций (компонуется с другими `FromIterator`).
- **`From<(I, u16)> for SocketAddr`** (где `I: Into<IpAddr>`): создаёт `SocketAddr` из пары `(ip, port)`.
- **`RangeBounds<T>` / `IntoBounds<T>` для `(Bound<T>, Bound<T>)`**: пара границ может использоваться как диапазон.
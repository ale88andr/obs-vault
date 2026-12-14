# `slice` (примитивный тип)

*Модуль `std::slice` также содержит сопутствующие элементы API.*

Срез (`slice`) — это динамически размеренное представление непрерывной последовательности элементов типа `[T]`.

«Непрерывная» означает, что элементы расположены в памяти так, что расстояние между соседними элементами одинаковое.

Срез — это «взгляд» на участок памяти, представленный указателем и длиной.

```rust
// срезаем Vec
let vec = vec![1, 2, 3];
let int_slice = &vec[..];

// приведение массива к срезу
let str_slice: &[&str] = &["one", "two", "three"];
```

Срезы бывают разделяемыми (shared) и изменяемыми (mutable).

- Разделяемый срез: `&[T]`
- Изменяемый срез: `&mut [T]`

где `T` — тип элемента. Например, через изменяемый срез можно менять данные в памяти, на которую он указывает:

```rust
let mut x = [1, 2, 3];
let x = &mut x[..]; // Берём полный срез `x`.
x[1] = 7;
assert_eq!(x, &[1, 7, 3]);
```

## Пустые поддиапазоны

Можно получать пустые поддиапазоны, используя пустые диапазоны (включая `slice.len()..slice.len()`):

```rust
let x = [1, 2, 3];

let empty = &x[0..0];   // подсрез перед первым элементом
assert_eq!(empty, &[]);

let empty = &x[..0];    // то же, что и &x[0..0]
assert_eq!(empty, &[]);

let empty = &x[1..1];   // пустой подсрез в середине
assert_eq!(empty, &[]);

let empty = &x[3..3];   // подсрез после последнего элемента
assert_eq!(empty, &[]);

let empty = &x[3..];    // то же, что и &x[3..3]
assert_eq!(empty, &[]);
```

Недопустимо использовать поддиапазоны, у которых нижняя граница больше `slice.len()`:

```rust
let x = vec![1, 2, 3];
let _ = &x[4..4]; // паника
```

## Размер и представление

Поскольку срез хранит длину последовательности, на которую ссылается, его размер вдвое больше размера указателя на тип фиксированного размера (`Sized`). См. также справочник по [динамически размеренным типам](https://doc.rust-lang.org/reference/dynamically-sized-types.html).

```rust
let pointer_size = size_of::<&u8>();
assert_eq!(2 * pointer_size, size_of::<&[u8]>());
assert_eq!(2 * pointer_size, size_of::<*const [u8]>());
assert_eq!(2 * pointer_size, size_of::<Box<[u8]>>());
assert_eq!(2 * pointer_size, size_of::<Rc<[u8]>>());
```

## Реализации трейтов

Некоторые трейты реализованы для срезов, если их реализует тип элемента. В том числе: [`Eq`](https://doc.rust-lang.org/std/cmp/trait.Eq.html), [`Hash`](https://doc.rust-lang.org/std/hash/trait.Hash.html) и [`Ord`](https://doc.rust-lang.org/std/cmp/trait.Ord.html).

## Итерация

Срезы реализуют `IntoIterator`. Итератор выдаёт ссылки на элементы среза.

```rust
let numbers: &[i32] = &[0, 1, 2];
for n in numbers {
    println!("{n} is a number!");
}
```

Изменяемый срез выдаёт изменяемые ссылки на элементы:

```rust
let mut scores: &mut [i32] = &mut [7, 8, 9];
for score in scores {
    *score += 1;
}
```

В этом случае тип элемента среза — `i32`, а тип элемента итератора — `&mut i32`.

- Явные методы для получения стандартных итераторов: [`.iter()`](https://doc.rust-lang.org/std/primitive.slice.html#method.iter) и [`.iter_mut()`](https://doc.rust-lang.org/std/primitive.slice.html#method.iter_mut).
- Другие методы, возвращающие итераторы: [`.split()`](https://doc.rust-lang.org/std/primitive.slice.html#method.split), [`.splitn()`](https://doc.rust-lang.org/std/primitive.slice.html#method.splitn), [`.chunks()`](https://doc.rust-lang.org/std/primitive.slice.html#method.chunks), [`.windows()`](https://doc.rust-lang.org/std/primitive.slice.html#method.windows) и др.

## Основные группы методов API

Ниже — краткая карта по API срезов (по смысловым группам).

### Доступ и разбиение
- `len`, `is_empty` — длина и проверка на пустоту.
- `first`, `last`, `first_mut`, `last_mut` — доступ к первому/последнему элементу.
- `get`, `get_mut`, `get_unchecked`, `get_unchecked_mut` — индексный доступ (безопасный/непроверяемый).
- `split_at`, `split_at_mut`, `split_at_checked`, `split_at_mut_checked` — разбиение по индексу.
- `split_first`, `split_last` и `*_mut` варианты — отделение первого/последнего элемента.
- `split`, `split_mut`, `splitn`, `rsplit`, `split_inclusive` и др. — разбиение по предикату/значению.
- `windows`, `chunks`, `chunks_exact`, `rchunks`, `array_windows`, `as_chunks` и др. — итерация окнами/чанками.

### Поиск и упорядочивание
- `contains`, `starts_with`, `ends_with` — проверки содержимого.
- `binary_search`, `binary_search_by`, `binary_search_by_key` — двоичный поиск (для отсортированных данных).
- `sort`, `sort_by`, `sort_by_key`, `sort_unstable*` — сортировки.
- `is_sorted`, `is_sorted_by`, `is_sorted_by_key` — проверка отсортированности.
- `select_nth_unstable*`, `partition_point` и др. — частичные упорядочивания/разбиения.

### Изменение содержимого
- `swap`, `reverse`, `rotate_left`, `rotate_right`.
- `fill`, `fill_with`.
- `copy_from_slice`, `clone_from_slice`, `copy_within`.
- `sort*`, `make_ascii_uppercase`, `make_ascii_lowercase` (для байтовых/ASCII-срезов).

### Преобразования и представления
- `as_ptr`, `as_mut_ptr`, `as_ptr_range`, `as_mut_ptr_range` — сырой доступ.
- `as_slice`, `as_mut_slice` — к обычным срезам.
- `to_vec`, `to_vec_in`, `concat`, `join`, `repeat` — создание новых коллекций/значений.
- Для `[u8]`: `as_ascii`, `is_ascii`, `trim_ascii*`, `escape_ascii`, `utf8_chunks` и др.

### Безопасность/`unsafe` (важно)
Методы с суффиксом `_unchecked` (например, `get_unchecked`, `split_at_unchecked`, `swap_unchecked`) не выполняют проверок границ/инвариантов и требуют от вызывающего кода вручную гарантировать корректность аргументов. Неверное использование приводит к неопределённому поведению (UB).

---
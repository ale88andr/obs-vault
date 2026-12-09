
Массив фиксированного размера, записывается как `[T; N]`, где `T` — тип элемента, а `N` — неотрицательный константный размер, известный на этапе компиляции.

Существует два синтаксических способа создать массив:

- Список элементов: `[x, y, z]`.
- Выражение повтора `[expr; N]`, где `N` — сколько раз повторить `expr` в массиве. `expr` должен быть либо:
    - значением типа, реализующего трейт [`Copy`](https://doc.rust-lang.org/std/marker/trait.Copy.html);
    - `const`-значением.

Обратите внимание: `[expr; 0]` допустимо и создаёт пустой массив. При этом `expr` всё равно будет вычислено, а полученное значение сразу уничтожено (drop), поэтому учитывайте побочные эффекты.

Массивы _любого_ размера реализуют следующие трейты, если это позволяет тип элемента:

- [`Copy`](https://doc.rust-lang.org/std/marker/trait.Copy.html)
- [`Clone`](https://doc.rust-lang.org/std/clone/trait.Clone.html)
- [`Debug`](https://doc.rust-lang.org/std/fmt/trait.Debug.html)
- [`IntoIterator`](https://doc.rust-lang.org/std/iter/trait.IntoIterator.html) (реализован для `[T; N]`, `&[T; N]` и `&mut [T; N]`)
- [`PartialEq`](https://doc.rust-lang.org/std/cmp/trait.PartialEq.html), [`PartialOrd`](https://doc.rust-lang.org/std/cmp/trait.PartialOrd.html), [`Eq`](https://doc.rust-lang.org/std/cmp/trait.Eq.html), [`Ord`](https://doc.rust-lang.org/std/cmp/trait.Ord.html)
- [`Hash`](https://doc.rust-lang.org/std/hash/trait.Hash.html)
- [`AsRef`](https://doc.rust-lang.org/std/convert/trait.AsRef.html), [`AsMut`](https://doc.rust-lang.org/std/convert/trait.AsMut.html)
- [`Borrow`](https://doc.rust-lang.org/std/borrow/trait.Borrow.html), [`BorrowMut`](https://doc.rust-lang.org/std/borrow/trait.BorrowMut.html)

Массивы размеров от 0 до 32 (включительно) реализуют трейт [`Default`](https://doc.rust-lang.org/std/default/trait.Default.html), если это позволяет тип элемента. Как временное решение, реализации трейтов статически генерируются до размера 32.

Массивы размеров от 1 до 12 (включительно) реализуют [`From<Tuple>`](https://doc.rust-lang.org/std/convert/trait.From.html), где `Tuple` — однородный [кортеж](https://doc.rust-lang.org/std/primitive.tuple.html) подходящей длины.

Массивы неявно приводятся (coerce) к [срезам (`[T]`)](https://doc.rust-lang.org/std/primitive.slice.html), поэтому методы срезов можно вызывать у массива. Фактически это даёт большую часть API для работы с массивами.

Срезы имеют динамический размер и не приводятся к массивам. Вместо этого используйте `slice.try_into().unwrap()` или `<ArrayType>::try_from(slice).unwrap()`.

Реализации `try_from(slice)` для массивов (и соответствующие `slice.try_into()` для массивов) успешны, если длина входного среза совпадает с длиной массива-результата. Они особенно хорошо оптимизируются, когда оптимизатору легко определить длину среза, например `<[u8; 4]>::try_from(&slice[4..8]).unwrap()`. Массив реализует [`TryFrom`](https://doc.rust-lang.org/std/convert/trait.TryFrom.html), возвращая:

- `[T; N]` — копирует элементы из среза;
- `&[T; N]` — ссылается на элементы исходного среза;
- `&mut [T; N]` — мутабельно ссылается на элементы исходного среза.

Можно переместить элементы из массива с помощью [шаблона среза (slice pattern)](https://doc.rust-lang.org/reference/patterns.html#slice-patterns). Если нужен один элемент, см. [`mem::replace`](https://doc.rust-lang.org/std/mem/fn.replace.html).

## Примеры

```Rust
let mut array: [i32; 3] = [0; 3];

array[1] = 1;
array[2] = 2;

assert_eq!([1, 2], &array[1..]);

// Этот цикл печатает: 0 1 2
for x in array {
    print!("{x} ");
}
```

Можно также итерироваться по ссылкам на элементы массива:

```Rust
let array: [i32; 3] = [0; 3];

for x in &array { }
```

Можно использовать `<ArrayType>::try_from(slice)` или `slice.try_into()`, чтобы получить массив из среза:

```Rust
let bytes: [u8; 3] = [1, 0, 2];
assert_eq!(1, u16::from_le_bytes(<[u8; 2]>::try_from(&bytes[0..2]).unwrap()));
assert_eq!(512, u16::from_le_bytes(bytes[1..3].try_into().unwrap()));
```

Можно использовать [шаблон среза](https://doc.rust-lang.org/reference/patterns.html#slice-patterns), чтобы переместить элементы из массива:

```Rust
fn move_away(_: String) { /* Делаем что-то интересное. */ }

let [john, roa] = ["John".to_string(), "Roa".to_string()];
move_away(john);
move_away(roa);
```

Массивы можно создавать из однородных кортежей подходящей длины:

```Rust
let tuple: (u32, u32, u32) = (1, 2, 3);
let array: [u32; 3] = tuple.into();
```

## Редакции (Editions)

До Rust 1.53 массивы не реализовывали [`IntoIterator`](https://doc.rust-lang.org/std/iter/trait.IntoIterator.html) по значению, поэтому вызов `array.into_iter()` автоматически брал ссылку и превращался в итератор по [срезу](https://doc.rust-lang.org/std/primitive.slice.html#method.iter). Сейчас старое поведение сохранено в редакциях 2015 и 2018 для совместимости (игнорируя `IntoIterator` по значению). В будущем поведение в 2015/2018 может быть сделано согласованным с более новыми редакциями.

```Rust
// Rust 2015 и 2018:

let array: [i32; 3] = [0; 3];

// Создаёт итератор по срезу, выдающий ссылки на каждое значение.
for item in array.into_iter().enumerate() {
    let (i, x): (usize, &i32) = item;
    println!("array[{i}] = {x}");
}

// Линт `array_into_iter` предлагает такую замену для будущей совместимости:
for item in array.iter().enumerate() {
    let (i, x): (usize, &i32) = item;
    println!("array[{i}] = {x}");
}

// Можно явно итерироваться по массиву по значению через IntoIterator::into_iter
for item in IntoIterator::into_iter(array).enumerate() {
    let (i, x): (usize, i32) = item;
    println!("array[{i}] = {x}");
}
```

Начиная с редакции 2021, `array.into_iter()` использует `IntoIterator` обычным образом и итерируется по значениям, а `iter()` следует использовать для итерации по ссылкам, как в предыдущих редакциях.

```Rust
// Rust 2021:

let array: [i32; 3] = [0; 3];

// Итерация по ссылкам:
for item in array.iter().enumerate() {
    let (i, x): (usize, &i32) = item;
    println!("array[{i}] = {x}");
}

// Итерация по значениям:
for item in array.into_iter().enumerate() {
    let (i, x): (usize, i32) = item;
    println!("array[{i}] = {x}");
}
```

Безопасные альтернативы для 2015/2018:

- использовать `iter()` (по ссылкам, старое поведение);
- использовать `IntoIterator::into_iter(array)` (по значениям);
- писать `for ... in array { ... }` (по значениям, Rust 1.53+).

## Основные методы

### `impl<T, const N: usize> [T; N]`

- `map<F, U>(self, f: F) -> [U; N]`  
    Возвращает массив того же размера, применяя функцию `f` к каждому элементу по порядку. Метод _жадный_ (eager): `f` вызывается для всех `N` элементов до возврата нового массива. Если новый массив не нужен, часто лучше использовать `Iterator::map`.
    
    ```Rust
    let x = [1, 2, 3];
    let y = x.map(|v| v + 1);
    assert_eq!(y, [2, 3, 4]);
    ```
    
- `try_map<R>(self, f: impl FnMut(T) -> R) -> ...` _(nightly)_  
    Fallible-версия `map`: применяет `f` к элементам по порядку и возвращает массив того же размера или первую ошибку. Для `Result<T, E>` даёт `Result<[T; N], E>`, для `Option<T>` — `Option<[T; N]>`.
    
- `as_slice(&self) -> &[T]` / `as_mut_slice(&mut self) -> &mut [T]`  
    Возвращает срез на весь массив (`&s[..]` / `&mut s[..]`).
    
- `each_ref(&self) -> [&T; N]`  
    Заимствует каждый элемент и возвращает массив ссылок того же размера. Удобно комбинировать с `map`, чтобы не перемещать исходный массив.
    
    ```Rust
    let strings = ["Ferris".to_string(), "♥".to_string(), "Rust".to_string()];
    let is_ascii = strings.each_ref().map(|s| s.is_ascii());
    assert_eq!(is_ascii, [true, false, true]);
    assert_eq!(strings.len(), 3); // исходный массив не перемещён
    ```
    
- `each_mut(&mut self) -> [&mut T; N]`  
    Мутабельно заимствует каждый элемент и возвращает массив мутируемых ссылок.
    
- `split_array_ref<const M: usize>(&self) -> (&[T; M], &[T])` _(nightly)_  
    Делит ссылку на массив на две части по индексу `M`: `[0, M)` и `[M, N)`. Паника, если `M > N`.
    
- `split_array_mut<const M: usize>(&mut self) -> (&mut [T; M], &mut [T])` _(nightly)_  
    То же, но для мутируемой ссылки.
    
- `rsplit_array_ref<const M: usize>(&self) -> (&[T], &[T; M])` _(nightly)_  
    Делит ссылку на массив на две части с конца: `[0, N - M)` и `[N - M, N)`.
    
- `rsplit_array_mut<const M: usize>(&mut self) -> (&mut [T], &mut [T; M])` _(nightly)_  
    То же, но для мутируемой ссылки.
    

### Специализированные impl

- `impl<T, const N: usize> [MaybeUninit<T>; N]`
    
    - `transpose(self) -> MaybeUninit<[T; N]>` _(nightly)_ — транспонирует массив `MaybeUninit` в `MaybeUninit` массива.
- `impl<const N: usize> [u8; N]`
    
    - `as_ascii(&self) -> Option<&[ascii::Char; N]>` _(nightly)_ — преобразует массив байтов в массив ASCII-символов или возвращает `None`, если есть не-ASCII байт.
    - `unsafe as_ascii_unchecked(&self) -> &[ascii::Char; N]` _(nightly)_ — то же без проверки (UB, если есть байты вне `0..=127`).
- `impl<T, const N: usize> [Option<T>; N]`
    
    - `transpose(self) -> Option<[T; N]>` _(nightly)_ — превращает `[Option<T>; N]` в `Option<[T; N]>` (`Some`, если все элементы `Some`, иначе `None`).

## Реализации трейтов (кратко)

- Для массивов есть реализации `Clone/Copy/Debug/Default` (с ограничениями по размеру для `Default`), `Eq/Ord/Hash`, `AsRef/AsMut/Borrow/BorrowMut`.
- `Index`/`IndexMut` работают как у срезов.
- `IntoIterator` реализован для `[T; N]`, `&[T; N]`, `&mut [T; N]` (и для `Box<[T; N]>` в соответствующих формах).
- Много реализаций `From`/`TryFrom` для преобразований между массивами, срезами, `Vec`, `Box<[T]>`, кортежами, SIMD/Mask и др.
- `PartialEq`/`PartialOrd` реализованы для сравнения с массивами/срезами/некоторыми коллекциями.
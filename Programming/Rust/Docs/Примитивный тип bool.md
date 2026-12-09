# Примитивный тип `bool`

Булев (логический) тип.

`bool` представляет значение, которое может быть только либо [`true`](https://doc.rust-lang.org/std/keyword.true.html), либо [`false`](https://doc.rust-lang.org/std/keyword.false.html). Если привести `bool` к целочисленному типу, [`true`](https://doc.rust-lang.org/std/keyword.true.html) станет `1`, а [`false`](https://doc.rust-lang.org/std/keyword.false.html) станет `0`.

## Базовое использование

`bool` реализует различные трейты, такие как [`BitAnd`](https://doc.rust-lang.org/std/ops/trait.BitAnd.html), [`BitOr`](https://doc.rust-lang.org/std/ops/trait.BitOr.html), [`Not`](https://doc.rust-lang.org/std/ops/trait.Not.html) и др., что позволяет выполнять логические операции с помощью `&`, `|` и `!`.

[`if`](https://doc.rust-lang.org/std/keyword.if.html) требует значение типа `bool` в качестве условия. [`assert!`](https://doc.rust-lang.org/std/macro.assert.html) — важный макрос в тестировании — проверяет, является ли выражение [`true`](https://doc.rust-lang.org/std/keyword.true.html), и паникует, если это не так.

```rust
let bool_val = true & false | false;
assert!(!bool_val);
```

## Примеры

Простой пример использования `bool`:

```rust
let praise_the_borrow_checker = true;

// использование условного оператора `if`
if praise_the_borrow_checker {
    println!("oh, yeah!");
} else {
    println!("what?!!");
}

// ... или сопоставление с образцом (match)
match praise_the_borrow_checker {
    true => println!("keep praising!"),
    false => println!("you should praise!"),
}
```

Также, поскольку `bool` реализует трейт [`Copy`](https://doc.rust-lang.org/std/marker/trait.Copy.html), нам не нужно беспокоиться о семантике перемещения (как и для целочисленных и чисел с плавающей точкой).

Теперь пример приведения `bool` к целочисленному типу:

```rust
assert_eq!(true as i32, 1);
assert_eq!(false as i32, 0);
```

## Реализации (методы)

### `impl bool`

#### `pub fn then_some<T>(self, t: T) -> Option<T>`

Возвращает `Some(t)`, если `bool` равен [`true`](https://doc.rust-lang.org/std/keyword.true.html), иначе — `None`.

Аргументы, переданные в `then_some`, вычисляются энергично (eagerly); если вы передаёте результат вызова функции, рекомендуется использовать [`then`](#pub-fn-thent-fself-f-f---optiont), который вычисляется лениво.

##### Примеры

```rust
assert_eq!(false.then_some(0), None);
assert_eq!(true.then_some(0), Some(0));
```

```rust
let mut a = 0;
let mut function_with_side_effects = || { a += 1; };

true.then_some(function_with_side_effects());
false.then_some(function_with_side_effects());

// `a` увеличивается дважды, потому что значение, переданное в `then_some`,
// вычисляется энергично.
assert_eq!(a, 2);
```

#### `pub fn then<T, F>(self, f: F) -> Option<T> where F: FnOnce() -> T`

Возвращает `Some(f())`, если `bool` равен [`true`](https://doc.rust-lang.org/std/keyword.true.html), иначе — `None`.

##### Примеры

```rust
assert_eq!(false.then(|| 0), None);
assert_eq!(true.then(|| 0), Some(0));
```

```rust
let mut a = 0;

true.then(|| { a += 1; });
false.then(|| { a += 1; });

// `a` увеличивается один раз, потому что замыкание вычисляется лениво
// методом `then`.
assert_eq!(a, 1);
```

#### `pub fn ok_or<E>(self, err: E) -> Result<(), E>`

Возвращает `Ok(())`, если `bool` равен [`true`](https://doc.rust-lang.org/std/keyword.true.html), иначе — `Err(err)`.

Аргументы, переданные в `ok_or`, вычисляются энергично (eagerly); если вы передаёте результат вызова функции, рекомендуется использовать [`ok_or_else`](#pub-fn-ok_or_elsee-fself-f-f---resulte-where-f-fnonce---e), который вычисляется лениво.

##### Примеры

```rust
assert_eq!(false.ok_or(0), Err(0));
assert_eq!(true.ok_or(0), Ok(()));
```

```rust
let mut a = 0;
let mut function_with_side_effects = || { a += 1; };

assert!(true.ok_or(function_with_side_effects()).is_ok());
assert!(false.ok_or(function_with_side_effects()).is_err());

// `a` увеличивается дважды, потому что значение, переданное в `ok_or`,
// вычисляется энергично.
assert_eq!(a, 2);
```

#### `pub fn ok_or_else<E, F>(self, f: F) -> Result<(), E> where F: FnOnce() -> E`

Возвращает `Ok(())`, если `bool` равен [`true`](https://doc.rust-lang.org/std/keyword.true.html), иначе — `Err(f())`.

##### Примеры

```rust
assert_eq!(false.ok_or_else(|| 0), Err(0));
assert_eq!(true.ok_or_else(|| 0), Ok(()));
```

```rust
let mut a = 0;

assert!(true.ok_or_else(|| { a += 1; }).is_ok());
assert!(false.ok_or_else(|| { a += 1; }).is_err());

// `a` увеличивается один раз, потому что замыкание вычисляется лениво
// методом `ok_or_else`.
assert_eq!(a, 1);
```

#### `pub const fn toggle(&mut self)`

Переключает `self` на месте (in-place).

- Если `self` равен [`true`](https://doc.rust-lang.org/std/keyword.true.html), устанавливает `self` в [`false`](https://doc.rust-lang.org/std/keyword.false.html).
- Если `self` равен [`false`](https://doc.rust-lang.org/std/keyword.false.html), устанавливает `self` в [`true`](https://doc.rust-lang.org/std/keyword.true.html).

Эквивалентно `value = !value`.

##### Примеры

```rust
let mut boolean = false;

boolean.toggle();
assert_eq!(boolean, true);

boolean.toggle();
assert_eq!(boolean, false);
```

## Реализации трейтов (основные)

- `Copy`, `Clone`, `Default` (по умолчанию `false`), `Debug`, `Display`
- `Eq`, `PartialEq`, `Ord`, `PartialOrd`, `Hash`
- Логические/битовые операции: `Not` (`!`), `BitAnd` (`&`), `BitOr` (`|`), `BitXor` (`^`) и соответствующие `*Assign` (`&=`, `|=`, `^=`)
- `From<bool>` для числовых типов (`u8/u16/u32/u64/u128/usize`, `i8/i16/i32/i64/i128/isize`, `f32/f64` и др.) — `false -> 0`, `true -> 1`
- `FromStr` (разбор из `"true"` / `"false"`)
- `TryFrom` для целочисленных типов (успешно только для `0`/`1`)
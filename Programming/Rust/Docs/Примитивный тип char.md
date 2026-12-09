 
Символьный тип.

Тип `char` представляет одиночный символ. Точнее, поскольку понятие «символ» в Unicode определено неоднозначно, `char` — это «[скалярное значение Unicode](https://www.unicode.org/glossary/#unicode_scalar_value)» (Unicode scalar value).

В этой документации описаны методы и реализации трейтов для типа `char`. По техническим причинам дополнительная, отдельная документация также есть в [модуле `std::char`](https://doc.rust-lang.org/std/char/index.html).

## Корректность и представление в памяти (Validity and Layout)

`char` — это «[скалярное значение Unicode](https://www.unicode.org/glossary/#unicode_scalar_value)», то есть любая «[кодовая точка Unicode](https://www.unicode.org/glossary/#code_point)», кроме [суррогатной кодовой точки](https://www.unicode.org/glossary/#surrogate_code_point). У этого есть строгое числовое определение: кодовые точки находятся в диапазоне от `0` до `0x10FFFF` включительно. Суррогатные кодовые точки, используемые в UTF-16, находятся в диапазоне от `0xD800` до `0xDFFF`.

Нельзя создать `char` (ни как литерал, ни во время выполнения), который не является скалярным значением Unicode. Нарушение этого правила приводит к неопределённому поведению (undefined behavior).

```rust
// Каждый из этих примеров — ошибка компиляции
['\u{D800}', '\u{DFFF}', '\u{110000}'];
```

```rust
// Паника; from_u32 возвращает None.
char::from_u32(0xDE01).unwrap();
```

```rust
// Неопределённое поведение
let _ = unsafe { char::from_u32_unchecked(0x110000) };
```

Скалярные значения Unicode — это также ровно тот набор значений, которые могут быть закодированы в UTF-8. Поскольку значения `char` являются скалярными значениями Unicode, а функции могут предполагать, что [входящие значения `str` являются корректным UTF-8](https://doc.rust-lang.org/std/primitive.str.html#invariant), безопасно хранить любой `char` в `str` или читать любой символ из `str` как `char`.

Компилятор знает о «разрыве» в допустимых значениях `char`, поэтому в примере ниже два диапазона покрывают весь диапазон возможных значений `char`, и ошибки о [неисчерпывающем сопоставлении](https://doc.rust-lang.org/book/ch06-02-match.html#matches-are-exhaustive) не будет.

```rust
let c: char = 'a';
match c {
    '\0' ..= '\u{D7FF}' => false,
    '\u{E000}' ..= '\u{10FFFF}' => true,
};
```

Все скалярные значения Unicode являются допустимыми значениями `char`, но не все они представляют реальный символ. Многие скалярные значения Unicode пока не назначены символам, но могут быть назначены в будущем («зарезервированные»); некоторые никогда не станут символами («noncharacters»); а некоторые могут иметь разный смысл для разных пользователей («private use»).

Гарантируется, что `char` имеет тот же размер, выравнивание и ABI вызова функций, что и `u32`, на всех платформах.

```rust
use std::alloc::Layout;
assert_eq!(Layout::new::<char>(), Layout::new::<u32>());
```

## Представление (Representation)

`char` всегда занимает четыре байта. Это отличается от представления символа внутри [`String`](https://doc.rust-lang.org/std/string/struct.String.html). Например:

```rust
let v = vec!['h', 'e', 'l', 'l', 'o'];

// пять элементов по четыре байта на каждый
assert_eq!(20, v.len() * size_of::<char>());

let s = String::from("hello");

// пять элементов по одному байту на каждый
assert_eq!(5, s.len() * size_of::<u8>());
```

Как всегда, помните: человеческая интуиция о том, что такое «символ», может не совпадать с определениями Unicode. Например, несмотря на похожий вид, символ «é» — это одна кодовая точка Unicode, а «é» — две кодовые точки Unicode:

```rust
let mut chars = "é".chars();
// U+00e9: 'latin small letter e with acute'
assert_eq!(Some('\u{00e9}'), chars.next());
assert_eq!(None, chars.next());

let mut chars = "é".chars();
// U+0065: 'latin small letter e'
assert_eq!(Some('\u{0065}'), chars.next());
// U+0301: 'combining acute accent'
assert_eq!(Some('\u{0301}'), chars.next());
assert_eq!(None, chars.next());
```

Это означает, что содержимое первой строки *поместится* в `char`, а содержимое второй — *нет*. Попытка создать символьный литерал из содержимого второй строки даёт ошибку:

```text
error: character literal may only contain one codepoint: 'é'
let c = 'é';
        ^^^
```

Ещё одно следствие фиксированного размера `char` в 4 байта: посимвольная обработка может занимать значительно больше памяти:

```rust
let s = String::from("love: ❤️");
let v: Vec<char> = s.chars().collect();

assert_eq!(12, size_of_val(&s[..]));
assert_eq!(32, size_of_val(&v[..]));
```

## Ассоциированные константы

- `pub const MIN: char = '\0'` — минимальная допустимая кодовая точка для `char`.
- `pub const MAX: char = '\u{10FFFF}'` — максимальная допустимая кодовая точка для `char`.
- `pub const MAX_LEN_UTF8: usize = 4` — максимальное число байт, нужное для кодирования `char` в UTF-8.
- `pub const MAX_LEN_UTF16: usize = 2` — максимальное число 16-битных единиц, нужное для кодирования `char` в UTF-16.
- `pub const REPLACEMENT_CHARACTER: char = '\u{FFFD}'` — символ замены `�`, используемый Unicode для обозначения ошибки декодирования.
- `pub const UNICODE_VERSION: (u8, u8, u8)` — версия Unicode, на которой основаны Unicode-части методов `char` и `str` (может меняться со временем; это не считается ломающим изменением).

## Ассоциированные функции

- `decode_utf16(iter)` — создаёт итератор по кодовым точкам UTF-16 (в нативном порядке байтов), возвращая непарные суррогаты как `Err`.
- `from_u32(i: u32) -> Option<char>` — преобразует `u32` в `char`; возвращает `None`, если значение недопустимо.
- `unsafe from_u32_unchecked(i: u32) -> char` — то же без проверки (UB при недопустимом значении).
- `from_digit(num: u32, radix: u32) -> Option<char>` — преобразует цифру в заданной системе счисления в `char` (radix 2..=36, иначе panic; `None`, если цифра вне диапазона).

## Основные методы

### Проверки и преобразования цифр
- `is_digit(self, radix) -> bool` — является ли символ цифрой в данной системе счисления (`0-9`, `a-z`, `A-Z`).
- `to_digit(self, radix) -> Option<u32>` — преобразует символ-цифру в число в данной системе счисления.

### Экранирование
- `escape_unicode(self)` — экранирование в виде `\u{NNNNNN}`.
- `escape_debug(self)` — экранирование как в `Debug` для `str`/`char`.
- `escape_default(self)` — «безопасное» экранирование (C-подобное: `\t`, `\n`, `\"`, `\\` и т.д., прочее — как Unicode-escape).

### Кодирование/длина
- `len_utf8(self) -> usize` — сколько байт займёт символ в UTF-8 (1..=4).
- `len_utf16(self) -> usize` — сколько 16-битных единиц займёт символ в UTF-16 (1 или 2).
- `encode_utf8(self, dst: &mut [u8]) -> &mut str` — кодирует в UTF-8 в буфер (буфер минимум 4 байта).
- `encode_utf16(self, dst: &mut [u16]) -> &mut [u16]` — кодирует в UTF-16 в буфер (буфер минимум 2 элемента).

### Классификация Unicode/ASCII
- `is_alphabetic(self)` — свойство Unicode `Alphabetic`.
- `is_alphanumeric(self)` — буква или цифра (Unicode).
- `is_numeric(self)` — числовой символ Unicode (шире, чем `is_digit`).
- `is_lowercase(self)` / `is_uppercase(self)` / `is_cased(self)` / `is_titlecase(self)` / `case(self)` — регистр по Unicode.
- `is_whitespace(self)` / `is_control(self)` — пробельные/управляющие символы.
- Группа `is_ascii_*` (`is_ascii`, `is_ascii_alphabetic`, `is_ascii_digit`, `is_ascii_alphanumeric`, `is_ascii_whitespace`, `is_ascii_uppercase`, `is_ascii_lowercase`, `is_ascii_hexdigit`, `is_ascii_punctuation`, `is_ascii_graphic`, `is_ascii_control` и др.) — проверки по ASCII.

### Изменение регистра и ASCII-операции
- `to_lowercase(self)` / `to_uppercase(self)` / `to_titlecase(self)` — Unicode-преобразование регистра (возвращают итератор, т.к. возможен маппинг 1->N символов).
- `to_ascii_lowercase(self)` / `to_ascii_uppercase(self)` — ASCII-преобразование регистра.
- `make_ascii_lowercase(&mut self)` / `make_ascii_uppercase(&mut self)` — изменение ASCII-регистра на месте.
- `eq_ignore_ascii_case(&self, other: &char)` — сравнение без учёта ASCII-регистра.
- `as_ascii(self)` / `as_ascii_unchecked(self)` — работа с ASCII-представлением (в зависимости от версии/доступности API).

### Прочее
- `to_u32(self)` — получение числового значения кодовой точки (`as u32`).

## Реализации трейтов (основные)

- `Copy`, `Clone`, `Debug`, `Display`, `Default` (`'\0'`)
- `Eq`/`Ord` и соответствующие `Partial*`, `Hash`
- `From<u8> for char` (любой байт — валидный ASCII/Unicode scalar)
- `From<char> for u32/u64/u128` и `TryFrom<u32/char>` в сужающие типы (`u8/u16/usize`) при возможности
- `FromStr for char` (парсинг одного символа)
- `FromIterator<char>` / `Extend<char>` для `String` и связанных типов
- `AsAscii`/`Pattern`/`Step` и др. (часть — в зависимости от контекста/std-реализаций)

*Примечание: переведены ключевые разделы и основные методы страницы; полный перечень методов/trait impls на странице обширный и включает также служебные/нестабильные элементы (nightly), SIMD/atomic-смежные и blanket-реализации.*
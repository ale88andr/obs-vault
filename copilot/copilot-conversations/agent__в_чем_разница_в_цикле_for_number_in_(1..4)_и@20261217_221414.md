---
epoch: 1797534854629
mode: agent
backendId: opencode
sessionId: "ses_d7a984befffeODXZS9Kw2rdIkx"
model: '{"baseModelId":"opencode/big-pickle","effort":null}'
tags:
  - copilot-conversation
topic: "Разница между 1..4 и 1..=3"
lastReplyAt: 1797534877541
usage: '{"usedTokens":10905,"contextWindow":200000,"updatedAt":1797534877532}'
---

**user**: в чем разница в цикле for number in (1..4) и  for a in 1..=3?
<!-- copilot-message {"notes":["Programming/Rust/The book/Управляющие конструкции.md"]} -->
[Timestamp: 2026/12/17 22:14:14]

**ai**: **Коротко:** в этом примере результат одинаковый — оба цикла пройдут по значениям `1, 2, 3`. Разница в том, включается ли верхняя граница диапазона.

- `1..4` — диапазон `Range` (полуинтервал, *исключая* конец): от `1` до `4`, но `4` не входит.  
  Эквивалентно `[1, 2, 3]` (как и отмечено в [[3. Управляющие конструкции#Цикл по элементам коллекции с помощью `for`]]).
- `1..=3` — диапазон `RangeInclusive` (включительный): от `1` до `3`, и `3` входит.

```rust
for number in 1..4 {   // 1, 2, 3
    println!("{number}");
}

for a in 1..=3 {       // 1, 2, 3
    println!("{a}");
}
```

То есть `..` задаёт границу «до, но не включая», а `..=` — «до и включая».
<!-- copilot-message {"tools":["read (read): Programming/Rust/The book/Управляющие конструкции.md"]} -->
[Timestamp: 2026/12/17 22:14:14]
# rattle-type

Тренажёр скорости печати в терминале, написанный на [Rattle](https://github.com/anthropics/rattle) (диалект Rust, без доказательств).

*A terminal typing-speed trainer written in the Rust dialect of Rattle. The phrases and the interface are in Russian.*

## Что умеет

- показывает 5 русских фраз по очереди;
- считает ошибки по расстоянию Левенштейна: пропущенная буква - одна ошибка, а не весь хвост строки;
- показывает точность, время и скорость в словах в минуту (слово = 5 верных символов);
- в конце выводит среднюю скорость. Выход - `q`.

```text
[1/5] змея гремит хвостом, когда к ней подходят слишком близко
> змея гремит хвостом, когда к ней подходят слишком близко
ошибок: 0, точность: 100.0%, скорость: 42 слов/мин, время: 16.1 с
```

## Запуск на Windows (через rustc)

Rattle работает только на x86-64 Linux. Код почти совпадает с Rust, поэтому на Windows его можно собрать обычным `rustc` (1.85 или новее), убрав строку `#![dialect(Rust)]`. PowerShell, из корня репозитория:

```powershell
New-Item -ItemType Directory -Force build | Out-Null; Get-Content -Encoding UTF8 src/main.rt | Where-Object { $_ -ne '#![dialect(Rust)]' } | Set-Content -Encoding UTF8 build/main.rs; rustc --edition 2024 -O build/main.rs -o build/rattle-type.exe; if ($?) { ./build/rattle-type.exe }
```

## Запуск на Linux (через rustc)

```bash
mkdir -p build && grep -v '^#!\[dialect(Rust)\]' src/main.rt > build/main.rs && rustc --edition 2024 -O build/main.rs -o build/rattle-type && build/rattle-type
```

## Тесты

```bash
mkdir -p build && grep -v '^#!\[dialect(Rust)\]' src/main.rt > build/main.rs && rustc --edition 2024 --test build/main.rs -o build/tests && build/tests
```

## Сборка самим Rattle

**Этой сборкой программа пока не проверялась.** Нужен x86-64 Linux и собранный компилятор из репозитория Rattle (`./bootstrap.sh`, несколько часов). Скопируй `src/main.rt` в папку `rattle/` под именем `rattle_type.rt` и оттуда:

```bash
bazel build --output_groups=code //library/{core,os,access,heap,global,alloc,std}
build/rattle build --unproved --crate-name rattle_type --output build/rattle_type \
    --library-crates core,os,access,heap,global,alloc,std \
    $(for c in core os access heap global alloc std; do echo $c=bazel-bin/library/$c/$c.rti; done) \
    rattle_type=rattle_type.rt,core,std
build/rattle_type
```

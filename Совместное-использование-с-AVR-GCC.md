# Совместное использование с AVR GCC

Компилятор Rat генерирует либо готовый машинный код (hex/бинарный), либо ассемблерный листинг в формате AVR GCC (S-файл). Второй режим (опция `-gcc`) позволяет писать на Rat только критичные участки, а остальное — на C.

## Вызов Rat-процедур из C

Все не-приватные процедуры экспортируются как `global`. Приватная — если имя начинается с `_`.

В C объявить как `extern`:

```c
uint8_t readNext();
void writeNextByte(uint8_t b);
extern uint8_t buffer;
```

## Вызов C-процедур и переменных из Rat

Директива `extern`:

```rat
extern proc readNextByte()
extern proc writeNextByte(b: r24)
extern var buffer: byte
```

## Компилятор

Написан на Java (Kotlin), кроссплатформенный. Под *nix запускается через shell-файл `ratc`.

```
Usage: ratc [options] <source_file> [<output_file>]

  OPTIONS:
    -D<macro>=<value>      Define <macro> to <value> (or 1 if <value> omitted)
    -I<dir>                Add directory to include search path
    -dev=<path>            Set path to dev-files
    -gcc                   Produce GCC Assembler file
    -list                  Produce assembler listing
    -help                  Show this usage screen
```

- Каталог `devices` содержит dev-файлы МК (размеры флеш/SRAM/EEPROM, векторы прерываний, порты). Выбор — `#define CPU`.
- По умолчанию создаются hex- и map-файлы; `-gcc` — ассемблерный код для GCC.
- Исходные файлы Rat — `.art`.
- Для совместной сборки Rat + C используется `avr-builder`.
- Плагин подсветки для NetBeans 8.2 — `misc/netbeans/ru-trolsoft-therat-avr.nbm` (v0.1).
- Пример в `samples` — частотомер-тестер кварцев на Atmega8, переписанный на Rat.

## Ссылки

- Исходники: https://github.com/trol73/the-rat-avr
- Дистрибутивы: `rat-v0.1.tar.bz2`, `rat-v0.2.tar.bz2`, `the-rat.jar` (последняя версия)
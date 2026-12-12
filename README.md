# C Labs — Lab 5 & Lab 6

Решения лабораторных работ 5 и 6 на языке C.

## Структура

```
lab5/
  lab5_exercise_1.c   — задача о минимальном количестве монет
  lab5_exercise_2.c   — выбор программы (динамическое программирование)
  lab5_exercise_3.c   — выбор чеков (жадный алгоритм + qsort)
  lab5_exercise_3.h   — заголовочный файл (#pragma once)
lab6/
  lab6_exercise_1.c   — чтение структуры из файла (malloc / realloc)
```

## Сборка и запуск

GCC:

```bash
gcc lab5/lab5_exercise_1.c -o lab5_exercise_1
./lab5_exercise_1 <filename> <amount>
```

```bash
gcc lab5/lab5_exercise_2.c -o lab5_exercise_2
./lab5_exercise_2 <filename> <amount>
```

```bash
gcc lab5/lab5_exercise_3.c -o lab5_exercise_3
./lab5_exercise_3 <input_file>
```

```bash
gcc lab6/lab6_exercise_1.c -o lab6_exercise_1
./lab6_exercise_1        # читает bss.txt из текущей папки
```

## Примечания

- Скомпилированные `.exe` в репозиторий не попадают (см. `.gitignore`).
- `lab6_exercise_1.c` — учебный черновик: код читает `bss.txt`, но ещё
  не завершён (см. комментарии/цикл чтения).

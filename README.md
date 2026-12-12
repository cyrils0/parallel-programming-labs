# Parallel Programming Labs

Лабораторные работы по дисциплине «Параллельное программирование».

В репозитории представлены последовательные и параллельные реализации вычислительных задач, а также результаты их тестирования и проверки корректности.

## Лабораторные работы

### Лабораторная работа №1 — последовательная версия

Перемножение квадратных матриц на C++ с чтением исходных данных из файлов и сохранением результата в файл.

* [Лабораторная работа №1](https://github.com/cyrils0/parallel-programming-labs/tree/master/lab1)
* [Исходный код](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab1/c%2B%2B/main.cpp)
* [Генератор тестовых данных](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab1/generate.py)
* [Проверка результата](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab1/verify.py)

### Лабораторная работа №2 — параллельная версия

* [Лабораторная работа №2](https://github.com/cyrils0/parallel-programming-labs/tree/master/lab2)
* [Исходный код](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab2/c%2B%2B/main.cpp)
* [Генератор тестовых данных](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab2/generate.py)
* [Проверка результата](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab2/verify.py)

### Лабораторная работа №3 — MPI версия

 * [Лабораторная работа №3](https://github.com/cyrils0/parallel-programming-labs/tree/master/lab3)
 * [Исходный код](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab3/c%2B%2B/main.cpp)
 * [Генератор тестовых данных](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab3/generate.py)
 * [Проверка результата](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab3/verify.py)

### Лабораторная работа №4 — CUDA версия

 * [Лабораторная работа №4](https://github.com/cyrils0/parallel-programming-labs/tree/master/lab4)
 * [Исходный код CUDA](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab4/c%2B%2B/main.cu)
 * [Генератор тестовых данных](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab4/generate.py)
 * [Проверка результата](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab4/verify.py)

### Отчеты по лабораторным работам
 * [Лабораторная работа №1](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab1/README.md)
 * [Лабораторная работа №2](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab2/README.md)
 * [Лабораторная работа №3](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab3/README.md)
 * [Лабораторная работа №4](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab4/README.md)
 * [Лабораторная работа №5](https://github.com/cyrils0/parallel-programming-labs/blob/master/lab5/README.md)


## О репозитории

Цель лабораторных работ — изучение последовательных и параллельных способов выполнения вычислительных задач и сравнение их производительности.

В первой лабораторной работе реализована последовательная версия алгоритма умножения матриц. Результаты её выполнения используются как основа для дальнейшего сравнения с параллельными реализациями.

Для каждой лабораторной работы используются одинаковые исходные данные и выполняется автоматическая проверка корректности полученного результата.

Подробные результаты экспериментов, таблицы замеров и графики находятся в соответствующей лабораторной работе.

## Структура репозитория

```text
parallel-programming-labs/
├── lab1/                  # последовательная версия
│   ├── input/             # исходные матрицы
│   ├── output/            # результат вычислений
│   ├── c++/               # исходный код C++
│   ├── generate.py        # генерация тестовых данных
│   ├── verify.py          # автоматическая проверка результата
│   ├── performance.png    # график производительности
│   └── README.md          # описание лабораторной работы
│
└── lab2/                  # следующая лабораторная работа
```

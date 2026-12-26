<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="CIS-221-82A---1.Statistician icon"></p>

<div align="center">

# Statistician

**A C++ class that keeps running statistics on a sequence of numbers.**

</div>

Coursework: assignment 1 of CIS-221-82A, Data Structures.

## What it does

Feed it numbers one at a time with `next()`, then ask for the length, sum, mean, minimum or maximum. It also supports `+`, scaling with `*`, `==`, `!=` and `reset()`. It stores only the totals, not the numbers.

## How to build

```sh
g++ -c stats.cpp
```

The repository has no `main` function or tests, so link `stats.o` with your own program.

## Credits

The class interface and its documentation in `stats.h` follow the course starter (namespace `main_savitch_2C`, from the Main and Savitch textbook). The implementation in `stats.cpp` is mine.

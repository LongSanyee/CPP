# C++ modules

**C++ · Object lifetimes · Templates · STL containers**

Six modules of independent exercises, from a command-line phone book to sorting the same input with two different containers. Each exercise has its own Makefile.

## Two quick examples

Run these commands from the repository root with Make and a C++ compiler installed.

```sh
make -C CPP/CPP00/ex00
./CPP/CPP00/ex00/Megaphone "hello 42"
# HELLO 42

make -C CPP/CPP09/ex01
./CPP/CPP09/ex01/RPN "8 9 * 9 - 9 - 9 - 4 - 1 +"
# 42
```

## Browse the exercises

| Module | Topic | Example |
| --- | --- | --- |
| [00](CPP/CPP00) | Classes and console input | [Phone book](CPP/CPP00/ex01) |
| [01](CPP/CPP01) | Allocation, references and file handling | [Text replacement](CPP/CPP01/ex04) |
| [02](CPP/CPP02) | Fixed-point numbers and operator overloading | [Point in triangle](CPP/CPP02/ex03) |
| [07](CPP/CPP07) | Function and class templates | [Generic array](CPP/CPP07/ex02) |
| [08](CPP/CPP08) | Iterators and container adapters | [Iterable stack](CPP/CPP08/ex02) |
| [09](CPP/CPP09) | Parsing and algorithms | [Reverse Polish notation](CPP/CPP09/ex01) · [PmergeMe](CPP/CPP09/ex02) |

## Compare two containers

```sh
make -C CPP/CPP09/ex02
./CPP/CPP09/ex02/PmergeMe 5 1 7 2 9
```

The program displays the input, the sorted sequence `1 2 5 7 9` and separate timings for `std::vector` and `std::deque`. Try larger permutations before drawing conclusions from the timings.

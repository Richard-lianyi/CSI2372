# CSI2372 – Advanced Programming Concepts with C++

Lab and assignment code from CSI2372 at the University of Ottawa, Fall 2024.

| Folder | Exercises | Topics |
| --- | --- | --- |
| [`assignment-1`](assignment-1) | Number formats, surface and volume menu, sorting | Types and I/O, functions, pass by value vs. reference |
| [`lab-2`](lab-2) | Pointer arithmetic, insertion sort, Pascal's triangle, string table | Pointers, dynamic 2D arrays, C strings |
| [`assignment-3`](assignment-3) | Poker hand checks, student grade list | Enums and structs, linked lists |
| [`assignment-4`](assignment-4) | Students and courses, integer set | Classes, copy constructors, destructors |
| [`assignment-5`](assignment-5) | 21 card game against the computer | Composition, headers, a small complete program |

## Build

Any C++17 compiler works. For example, the card game:

```bash
clang++ -std=c++17 -o cards assignment-5/myfile.cpp && ./cards
```

The other multi-file exercises:

```bash
clang++ -std=c++17 -o grades assignment-3/myLinkedList.cpp
clang++ -std=c++17 -o intset assignment-4/myfile2.cpp
```

## Authors

Lianyi (Richard) Chen and Kaiyuan Ye

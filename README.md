# Data Structures in Java

A portfolio repository of data structures implemented in Java, started during a Data Structures course and expanded as I continue studying computer science.

## Organization

Source code is located in `src/main/java/datastructures/`, grouped by data structure. Each directory contains Java classes and a README with a brief explanation and links to the code.

| Directory | Contents |
| --- | --- |
| [array](src/main/java/datastructures/array/README.md) | Static, dynamic, and sorted arrays |
| [list](src/main/java/datastructures/list/README.md) | Singly and doubly linked lists, including circular variants |
| [stack](src/main/java/datastructures/stack/README.md) | Stacks backed by arrays and a linked list |
| [queue](src/main/java/datastructures/queue/README.md) | Queues backed by arrays and a linked list |
| [heap](src/main/java/datastructures/heap/README.md) | Max-heaps and min-heaps |
| [tree](src/main/java/datastructures/tree/README.md) | Binary trees, binary search trees, and AVL trees |
| [graph](src/main/java/datastructures/graph/README.md) | Adjacency list and adjacency matrix graphs |

Some structures are still being implemented.

Documentation is written in English. `PLANEJAMENTO.md` is a personal planning document maintained in Portuguese.

## Conventions

- Use English for names, comments, and documentation. `PLANEJAMENTO.md` is maintained in Portuguese.
- Use lowercase package names, PascalCase for classes, and camelCase for methods and variables.
- Keep one data structure or variant per Java file.
- Group implementations by data structure.
- Keep a brief README in each data structure directory.

## Compilation

Requirements: JDK 21 and Maven.

```sh
mvn compile
```

## Related Project

[Algorithms](https://github.com/Cauasc12/Algorithms): algorithms implemented in Python.

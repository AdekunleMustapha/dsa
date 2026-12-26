# Data Structures & Algorithms in Java

Common data structures and algorithms written from scratch in plain Java, to understand how they work under the hood. No external libraries.

## Data structures

| Structure | Notes |
|---|---|
| [Dynamic array](src/structures/DynamicArray.java) | Grows and shrinks as items are added or removed |
| [Singly linked list](src/structures/SinglyLinkedList.java) | Forward-only traversal |
| [Doubly linked list](src/structures/DoublyLinkedList.java) | O(1) insertion at both ends |
| [Hash table](src/structures/HashTable.java) | Handles collisions by chaining and doubles in size at 75% load |
| [Binary search tree](src/algorithms/BinarySearchTree.java) | Insert, search, remove and in-order traversal |
| [Adjacency list](src/graphs/algorithms/AdjacencyList.java) | Directed graph with BFS and iterative DFS |
| [Adjacency matrix](src/graphs/algorithms/AdjacencyMatrix.java) | Directed graph with BFS and recursive DFS |

Both graphs implement the same [`IGraph`](src/graphs/interfaces/IGraph.java) interface, so the two approaches are easy to compare.

## Algorithms

| Algorithm | Best | Average | Worst | Extra space |
|---|---|---|---|---|
| [Binary search](src/algorithms/searching/BinarySearch.java) | O(1) | O(log n) | O(log n) | O(1) |
| [Bubble sort](src/algorithms/sorting/BubbleSort.java) (descending) | O(n²) | O(n²) | O(n²) | O(1) |
| [Selection sort](src/algorithms/sorting/SelectionSort.java) | O(n²) | O(n²) | O(n²) | O(1) |
| [Insertion sort](src/algorithms/sorting/InsertionSort.java) | O(n) | O(n²) | O(n²) | O(1) |
| [Merge sort](src/algorithms/sorting/MergeSort.java) | O(n log n) | O(n log n) | O(n log n) | O(n) |
| [Quick sort](src/algorithms/sorting/QuickSort.java) | O(n log n) | O(n log n) | O(n²) | O(log n) average |

## Run it

Requires a JDK (17 or later).

```bash
javac -d out -sourcepath src src/Main.java
java -cp out Main
```

`Main.java` is a small demo. Edit it to try the other structures.

## Known issues

- Removing a binary search tree node that has children can fail.
- `AdjacencyList.removeEdge` does not remove the edge yet.
- Some linked list removals fail at the edges, such as removing the only item in the doubly linked list.

## Next steps

- Fix the known issues and add unit tests for every structure
- Heaps, tries and shortest-path algorithms

# C++ Programming Language STL Containers & Algorithms Interview Questions — Medium Notes

> **C++ programming language STL interview questions** — vector, map, set, iterators, and algorithms.

**Related:** [Templates basics](templates-basics.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## STL Overview

**Standard Template Library** — containers, iterators, algorithms, functors.

```cpp
#include <vector>
#include <map>
#include <algorithm>
```

---

## Sequence Containers

| Container | Use |
|-----------|-----|
| vector | Default dynamic array |
| deque | Double-ended queue |
| list | Doubly linked list |
| array | Fixed-size (C++11) |

---

## Associative Containers

```cpp
std::map<std::string, int> scores;
scores["Alice"] = 95;
scores["Bob"] = 87;

std::set<int> uniqueNums = {3, 1, 4, 1};  // {1, 3, 4}
```

| map | unordered_map |
|-----|---------------|
| Ordered (tree) | Hash table |
| O(log n) | O(1) avg |

---

## Iterators

```cpp
std::vector<int> v = {3, 1, 4};
auto it = v.begin();
while (it != v.end()) {
    std::cout << *it++;
}
```

Categories: input, output, forward, bidirectional, random access.

---

## Common Algorithms

```cpp
#include <algorithm>

std::sort(v.begin(), v.end());
auto it = std::find(v.begin(), v.end(), 42);
std::reverse(v.begin(), v.end());
int count = std::count_if(v.begin(), v.end(), [](int x) { return x > 0; });
```

---

## Complexity Cheat Sheet

| Operation | vector | list | map |
|-----------|--------|------|-----|
| Access | O(1) | O(n) | O(log n) |
| Insert end | O(1)* | O(1) | O(log n) |
| Search | O(n) | O(n) | O(log n) |

*amortized

---

## Interview Talk Track

> "Default to vector for sequences. map for key-value lookups when order matters; unordered_map for speed. Algorithms work on iterator ranges — sort, find, transform. Know Big-O for common operations."

---

## Practice Drills

1. Count word frequency with map  
2. Remove duplicates using set  
3. Sort vector of pairs by second element  

**Next:** [Smart pointers (advanced)](../03-advanced/smart-pointers-raii.md)

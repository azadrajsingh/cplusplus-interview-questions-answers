# C++ Programming Language Arrays, Strings & STL Intro Interview Questions — Easy Notes

> **C++ programming language strings interview questions** — std::string, std::vector, arrays, and STL basics.

**Related:** [Functions & overloading](functions-overloading.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## C-Style Arrays

```cpp
int arr[5] = {1, 2, 3, 4, 5};
int n = sizeof(arr) / sizeof(arr[0]);
```

Fixed size. Prefer STL containers in modern C++.

---

## std::string

Dynamic string — replaces C char arrays for most use.

```cpp
#include <string>

std::string s = "Hello";
s += " World";
std::cout << s.length() << std::endl;
std::cout << s.substr(0, 5) << std::endl;
```

---

## std::vector (Dynamic Array)

```cpp
#include <vector>

std::vector<int> v = {1, 2, 3};
v.push_back(4);
v.size();
v[0];           // no bounds check
v.at(0);        // bounds check — throws
```

**Default container choice** — cache friendly, O(1) amortized push_back.

---

## vector vs array

| std::array (fixed) | std::vector |
|--------------------|-------------|
| Stack, fixed size | Heap, dynamic |
| Known compile-time size | Grows at runtime |

---

## Basic STL Iterators

```cpp
for (auto it = v.begin(); it != v.end(); ++it) {
    std::cout << *it;
}
// or range-for
for (int x : v) std::cout << x;
```

---

## string vs C string

| std::string | char* |
|-------------|-------|
| Automatic memory | Manual |
| +, length, find | strlen, strcpy |
| Safer | Buffer overflow risk |

Use `c_str()` when C API needed: `printf("%s", s.c_str());`

---

## Interview Talk Track

> "Modern C++ uses std::string and std::vector instead of C arrays. vector is the default sequential container. Use at() when bounds checking matters. Range-for with auto simplifies iteration."

---

## Practice Drills

1. Reverse a std::string  
2. Find max element in vector (manual loop)  
3. vector vs C array — trade-offs  

**Next:** [OOP classes (medium)](../02-medium/oop-classes-objects.md)

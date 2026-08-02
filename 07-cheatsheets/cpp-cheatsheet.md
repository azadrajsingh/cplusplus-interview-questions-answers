# C++ Programming Language Cheatsheet — Interview Quick Revision

> One-page **C++ programming language interview cheatsheet** — OOP, STL, smart pointers, and modern C++.

**Full Q&A:** [C++ Interview Questions and Answers](../cplusplus-interview-questions-and-answers.md)

---

## C vs C++

C++ adds: classes, templates, STL, references, RAII, exceptions, namespaces.

---

## Reference vs Pointer

| Reference | Pointer |
|-----------|---------|
| Must init | Can be null |
| No rebind | Reassignable |

---

## OOP Keywords

`class` · `struct` · `public/private/protected` · `virtual` · `override` · `final` · `= 0` pure virtual

---

## Memory

```cpp
stack: auto x = 5;
heap: auto p = std::make_unique<int>(5);
RAII: destructor cleans up
```

---

## Smart Pointers

| Type | Ownership |
|------|-----------|
| unique_ptr | Exclusive |
| shared_ptr | Shared |
| weak_ptr | Observer |

---

## Rule of Three/Five/Zero

Custom resource class → define/copy/move/destruct OR use Rule of Zero with RAII members.

---

## STL Containers

| Container | Use |
|-----------|-----|
| vector | Default array |
| map | Sorted key-value |
| unordered_map | Hash map |
| set | Unique sorted |

---

## virtual / vtable

Runtime polymorphism. **Virtual destructor** in base class.

---

## Move Semantics

`std::move` casts to rvalue — enables move ctor. Cheaper than copy for heavy objects.

---

## const

`const T&` param · `const` method · `constexpr` compile-time

---

## Thread Safety

`std::mutex` + `lock_guard` · `std::atomic` for simple counters

---

## Compile

```bash
g++ -Wall -Wextra -std=c++17 -g file.cpp -o out
valgrind --leak-check=full ./out
```

---

## Interview One-Liners

- **RAII** — resource tied to object lifetime  
- **Slicing** — assign derived to base by value loses data  
- **Iterator invalidation** — vector insert may invalidate  
- **make_unique** — prefer over raw new  

**Code practice:** [05-code-notes/](../05-code-notes/)

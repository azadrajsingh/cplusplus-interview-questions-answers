# C++ Programming Language Smart Pointers & RAII Interview Questions — Advanced Notes

> **C++ programming language smart pointers interview questions** — unique_ptr, shared_ptr, weak_ptr, and RAII.

**Related:** [Pointers & memory (medium)](../02-medium/pointers-references-memory.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## RAII Recap

**Resource Acquisition Is Initialization** — acquire in constructor, release in destructor. Core modern C++ idiom.

```cpp
{
    std::lock_guard<std::mutex> lock(mtx);
    // critical section
}  // mutex unlocked automatically
```

---

## unique_ptr — Exclusive Ownership

```cpp
#include <memory>

auto p = std::make_unique<int>(42);
// std::unique_ptr<int> p(new int(42));  // prefer make_unique

auto p2 = std::move(p);  // transfer ownership — p is null
```

Cannot copy — only move. Zero overhead vs raw pointer.

---

## shared_ptr — Shared Ownership

```cpp
auto sp1 = std::make_shared<int>(100);
auto sp2 = sp1;  // ref count = 2
// destroyed when last shared_ptr goes away
```

Reference counting overhead. Use when shared lifetime needed.

---

## weak_ptr — Break Cycles

```cpp
std::weak_ptr<int> wp = sp1;
if (auto locked = wp.lock()) {
    // use *locked safely
}
```

Non-owning observer — prevents circular shared_ptr leaks.

---

## make_unique / make_shared

- Exception safe  
- Single allocation (make_shared)  
- Preferred over raw new  

---

## When Which Pointer?

| Type | Use |
|------|-----|
| unique_ptr | Default single owner |
| shared_ptr | Shared resource lifetime |
| weak_ptr | Cache, break cycles |
| raw pointer | Non-owning observation only |

---

## Interview Talk Track

> "RAII ties resource lifetime to object scope. unique_ptr for sole ownership with zero overhead. shared_ptr when multiple owners — watch cycles with weak_ptr. Never use raw owning pointers in modern C++."

---

## Practice Drills

1. Fix shared_ptr circular reference with weak_ptr  
2. unique_ptr vs shared_ptr performance  
3. Implement simple RAII file wrapper  

**Next:** [move-semantics-modern-cpp.md](move-semantics-modern-cpp.md)

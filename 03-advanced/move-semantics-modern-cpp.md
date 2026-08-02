# C++ Programming Language Move Semantics & Modern C++ Interview Questions — Advanced Notes

> **C++ programming language move semantics interview questions** — rvalue references, move constructor, std::move, and Rule of Five.

**Related:** [Smart pointers](smart-pointers-raii.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## lvalue vs rvalue

| lvalue | rvalue |
|--------|--------|
| Has name, address | Temporary, expiring |
| `int x = 5;` | `42`, return value |

```cpp
int& ref = x;           // lvalue reference
int&& rref = 42;        // rvalue reference (C++11)
```

---

## Move Constructor

Transfer resources from temporary instead of copying.

```cpp
class Buffer {
    int* data;
    size_t size;
public:
    Buffer(Buffer&& other) noexcept
        : data(other.data), size(other.size) {
        other.data = nullptr;
        other.size = 0;
    }
};
```

---

## std::move

Casts to rvalue — **does not move by itself**, enables move constructor/assignment.

```cpp
std::vector<int> v2 = std::move(v1);  // v1 empty but valid
```

---

## Move Assignment

```cpp
Buffer& operator=(Buffer&& other) noexcept {
    if (this != &other) {
        delete[] data;
        data = other.data;
        size = other.size;
        other.data = nullptr;
    }
    return *this;
}
```

---

## Rule of Five

If you define any of:
- Destructor  
- Copy constructor  
- Copy assignment  
- Move constructor  
- Move assignment  

Consider all five — or use **Rule of Zero** with RAII members.

---

## noexcept

Move operations should be `noexcept` — enables STL optimizations (e.g. vector reallocation).

---

## Modern C++ Features (Awareness)

| Standard | Features |
|----------|----------|
| C++11 | move, auto, lambda, smart ptr, nullptr |
| C++14 | generic lambdas, make_unique |
| C++17 | structured bindings, optional, string_view |
| C++20 | concepts, ranges, coroutines |

---

## Interview Talk Track

> "Move semantics steals resources from temporaries — cheap transfer vs expensive copy. std::move casts to rvalue. Rule of Five governs resource-managing classes. Prefer Rule of Zero with standard containers and smart pointers."

---

## Practice Drills

1. Explain when copy vs move called  
2. Write move ctor for string-like class  
3. What does std::move actually do?  

**Next:** [advanced-templates-metaprogramming.md](advanced-templates-metaprogramming.md)

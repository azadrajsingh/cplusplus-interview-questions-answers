# C++ Programming Language Interview Questions and Answers

> Complete **C++ programming language interview questions with answers** for students and engineers — OOP, STL, templates, smart pointers, and modern C++.

**Related:** [Code notes](05-code-notes/) · [Cheatsheet](07-cheatsheets/cpp-cheatsheet.md) · [Navigation](NAVIGATION.md)

---

## Conceptual Questions

### Q1: What is the C++ programming language?

**Answer:** A **multi-paradigm** extension of C supporting **procedural, OOP, generic, and functional** programming. Created by Bjarne Stroustrup. Strong performance, direct hardware access, rich standard library (STL).

---

### Q2: C++ vs C?

| C | C++ |
|---|-----|
| Procedural | OOP + templates + STL |
| malloc/free | new/delete + smart pointers |
| No namespaces | namespace, classes |
| C-style I/O | iostream, RAII |

Most valid C compiles as C++ with minor adjustments.

---

### Q3: What is a reference vs pointer?

| Reference | Pointer |
|-----------|---------|
| Must be initialized | Can be null |
| Cannot rebind | Can point elsewhere |
| No arithmetic | Pointer arithmetic |
| Syntax: `int& r = x` | Syntax: `int* p = &x` |

References often preferred for function parameters when non-null guaranteed.

---

### Q4: new vs malloc?

| new/delete | malloc/free |
|------------|-------------|
| Calls constructor/destructor | Raw memory only |
| Type-safe | Returns void* |
| Can throw bad_alloc | Returns NULL |
| C++ style | C style — avoid in modern C++ |

---

### Q5: What is RAII?

**Resource Acquisition Is Initialization** — bind resource lifetime to object lifetime. Constructor acquires, destructor releases. Enables automatic cleanup (files, locks, memory).

```cpp
{
    std::ifstream file("data.txt");
}  // file closed automatically
```

---

### Q6: Virtual function and vtable?

`virtual` enables **runtime polymorphism**. Compiler builds **vtable** (array of function pointers) per class. Derived override called through base pointer/reference.

```cpp
class Base { public: virtual void foo() {} };
class Derived : public Base { public: void foo() override {} };
Base* b = new Derived();
b->foo();  // Derived::foo
```

---

### Q7: Pure virtual function / abstract class?

```cpp
class Shape {
public:
    virtual double area() const = 0;  // pure virtual
};
```

Class with pure virtual = **abstract** — cannot instantiate.

---

### Q8: Smart pointers?

| Type | Ownership |
|------|-----------|
| `unique_ptr` | Exclusive |
| `shared_ptr` | Shared (reference counted) |
| `weak_ptr` | Non-owning observer |

Prefer over raw `new`/`delete`.

---

### Q9: Rule of Three / Five / Zero?

- **Rule of Three:** If you define destructor, copy ctor, or copy assignment — define all three  
- **Rule of Five:** Add move ctor + move assignment (C++11)  
- **Rule of Zero:** Use RAII types — compiler-generated special members suffice  

---

### Q10: std::vector vs std::list?

| vector | list |
|--------|------|
| Dynamic array | Doubly linked list |
| O(1) random access | O(n) access |
| O(1) amortized push_back | O(1) insert anywhere |
| Cache friendly | Not cache friendly |

Default choice: **vector**.

---

### Q11: What is a template?

Compile-time generic programming — write code once for any type.

```cpp
template<typename T>
T max(T a, T b) { return a > b ? a : b; }
```

---

### Q12: const correctness?

```cpp
void foo(const std::string& s);  // won't modify s
class Widget {
    int getValue() const;  // won't modify *this
};
```

---

### Q13: Move semantics?

Transfer resources from temporary (rvalue) instead of copying — avoids expensive deep copies.

```cpp
std::vector<int> v2 = std::move(v1);  // v1 left empty
```

---

### Q14: STL main components?

- **Containers** — vector, map, set, deque  
- **Iterators** — traverse containers  
- **Algorithms** — sort, find, transform  
- **Functors** — callable objects  

---

### Q15: Mutex and thread safety?

```cpp
std::mutex mtx;
std::lock_guard<std::mutex> lock(mtx);
// critical section
```

`lock_guard` RAII — unlocks on scope exit.

---

## Coding Questions

### Q16: Implement swap with references

```cpp
void swap(int& a, int& b) {
    int temp = a;
    a = b;
    b = temp;
}
```

### Q17: Reverse a std::string

Use two-pointer swap or `std::reverse(s.begin(), s.end())`.

### Q18: When unique_ptr vs shared_ptr?

**unique_ptr** for single owner. **shared_ptr** when multiple owners need same resource — watch circular references (use weak_ptr).

---

**Next:** [Easy notes](01-easy/cpp-basics-overview.md) · [Code notes](05-code-notes/)

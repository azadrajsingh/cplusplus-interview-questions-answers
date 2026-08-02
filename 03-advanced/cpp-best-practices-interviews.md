# C++ Programming Language Best Practices for Interviews — Advanced Notes

> **C++ programming language interview best practices** — Rule of Zero, const correctness, debugging, and common pitfalls.

**Related:** [Move semantics](move-semantics-modern-cpp.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## Rule of Zero

If class members manage resources via RAII types (string, vector, unique_ptr), **don't define** destructor/copy/move — compiler-generated ones are correct.

```cpp
class Employee {
    std::string name;
    std::vector<int> scores;
    // no custom destructor needed
};
```

---

## const Correctness

- Pass read-only large objects by `const&`  
- Mark non-modifying methods `const`  
- Prefer `const` variables when value won't change  

---

## Avoid Raw Owning Pointers

```cpp
// Bad
Foo* f = new Foo();
delete f;

// Good
auto f = std::make_unique<Foo>();
```

---

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Memory leak | Smart pointers, RAII |
| Dangling reference | Don't bind to temporaries |
| Slicing | Use virtual + pointer/reference |
| Non-virtual destructor | virtual ~Base() |
| Iterator invalidation | Know container rules |

---

## Object Slicing

```cpp
Derived d;
Base b = d;  // slices — loses Derived part
Base& ref = d;  // OK — polymorphic
Base* ptr = &d; // OK
```

---

## Compile & Debug

```bash
g++ -Wall -Wextra -std=c++17 -g -O0 program.cpp -o program
valgrind --leak-check=full ./program
gdb ./program
```

AddressSanitizer: `-fsanitize=address`

---

## Interview Design Questions

| System | Key C++ classes |
|--------|-----------------|
| Memory allocator | Block, Pool, Allocator interface |
| Smart pointer | Control block, ref count |
| String class | Buffer, size, capacity, SSO |

---

## Interview Talk Track

> "Modern C++ favors Rule of Zero, const correctness, and smart pointers. Virtual destructor for polymorphic bases. Know slicing, iterator invalidation, and RAII. Compile with warnings and run sanitizers for memory bugs."

---

## Practice Drills

1. Identify Rule of Five violation in sample class  
2. Explain object slicing fix  
3. List checks before submitting C++ interview code  

**Next:** [Advanced code notes](../05-code-notes/03-advanced-code.md)

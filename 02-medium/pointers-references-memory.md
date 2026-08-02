# C++ Programming Language Pointers, References & Memory Interview Questions — Medium Notes

> **C++ programming language memory interview questions** — new/delete, stack vs heap, dangling pointers, and memory leaks.

**Related:** [Smart pointers (advanced)](../03-advanced/smart-pointers-raii.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## Stack vs Heap

| Stack | Heap |
|-------|------|
| Automatic locals | new / make_unique |
| Fast, limited | Flexible size |
| Auto cleanup | Must delete (or smart ptr) |

```cpp
int x = 10;                    // stack
int* p = new int(20);            // heap
delete p;                        // manual free
```

---

## new and delete

```cpp
int* arr = new int[10];
delete[] arr;   // array form

MyClass* obj = new MyClass(args);
delete obj;     // calls destructor
```

Pair every `new` with `delete`. Prefer smart pointers in modern C++.

---

## Dangling Pointer

```cpp
int* p;
{
    int x = 5;
    p = &x;
}  // x destroyed
// p dangling — undefined behavior
```

Don't return pointer to local variable.

---

## Memory Leak

```cpp
void leak() {
    int* p = new int(42);
    // forgot delete
}
```

Use Valgrind, AddressSanitizer, or smart pointers.

---

## Reference vs Pointer (Memory)

- Reference — alias, no extra indirection syntax  
- Pointer — nullable, reassignable, explicit dereference  

For optional/nullable ownership → pointer or optional<T>.

---

## nullptr (C++11)

```cpp
int* p = nullptr;  // not NULL macro
if (p == nullptr) { }
```

Type-safe null pointer constant.

---

## Interview Talk Track

> "Stack for automatic scope-limited objects. Heap when lifetime exceeds scope — prefer make_unique/make_shared over raw new. Every manual new needs delete. Dangling pointers and leaks are top C++ interview topics — RAII solves both."

---

## Practice Drills

1. Fix memory leak in function returning raw pointer  
2. new/delete vs malloc/free  
3. Explain dangling reference scenario  

**Next:** [templates-basics.md](templates-basics.md)

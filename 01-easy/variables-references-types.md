# C++ Programming Language Variables, References & Data Types Interview Questions — Easy Notes

> **C++ programming language data types interview questions** — auto, references, const, and type modifiers.

**Related:** [Basics overview](cpp-basics-overview.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## Fundamental Types

Same as C: `int`, `float`, `double`, `char`, `bool`, `void` — sizes platform-dependent. Use `<cstdint>` for fixed sizes (`int32_t`).

---

## auto (C++11)

Compiler deduces type from initializer.

```cpp
auto x = 42;           // int
auto y = 3.14;         // double
auto s = std::string("hi");
```

Must initialize. Use when type is obvious or verbose (iterators).

---

## References

Alias for existing variable — must bind at declaration.

```cpp
int x = 10;
int& ref = x;
ref = 20;   // x is now 20
```

**Use:** function parameters to avoid copy and allow modification.

```cpp
void increment(int& n) { n++; }
```

---

## const

```cpp
const int MAX = 100;
const std::string& name = getName();  // efficient read-only param

class Widget {
    int getValue() const { return value; }  // won't modify object
};
```

`const` reference preferred for large read-only parameters.

---

## Pointer vs Reference (Interview)

| | Pointer | Reference |
|---|---------|-----------|
| Null | Can be nullptr | Cannot |
| Rebind | Yes | No |
| Syntax | `*p`, `&x` | Like alias |

---

## enum vs enum class

```cpp
enum Color { RED, GREEN };           // old — leaks names
enum class Status { Ok, Error };     // scoped — Status::Ok
```

Prefer **enum class** (strongly typed).

---

## sizeof and typeid

```cpp
std::cout << sizeof(int) << std::endl;
std::cout << typeid(x).name() << std::endl;
```

---

## Interview Talk Track

> "C++ adds references as safer aliases than pointers for parameters. const enforces immutability at compile time. auto reduces verbosity. Prefer const references for read-only large objects and enum class over plain enum."

---

## Practice Drills

1. Pass by value vs reference vs const reference  
2. Why reference must be initialized?  
3. const pointer vs pointer to const  

**Next:** [operators-control-flow.md](operators-control-flow.md)

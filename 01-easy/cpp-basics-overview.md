# C++ Programming Language Basics & Overview Interview Questions — Easy Notes

> Free **C++ programming language interview questions** on history, compilation, namespaces, and C vs C++.

**Related:** [Variables & references](variables-references-types.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## What is the C++ programming language?

- Extension of **C** with OOP, templates, exceptions, STL  
- **Multi-paradigm** — procedural + object-oriented + generic  
- **Compiled** — high performance, systems + application code  
- Standards: C++98/03, C++11/14/17/20/23  

Created by **Bjarne Stroustrup** (1979, originally "C with Classes").

---

## C vs C++

| Feature | C | C++ |
|---------|---|-----|
| Paradigm | Procedural | Multi-paradigm |
| I/O | printf/scanf | iostream |
| Memory | malloc/free | new/delete, smart pointers |
| Strings | char arrays | std::string |
| Generics | Macros | Templates |

---

## Hello World

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```

Compile: `g++ -Wall -std=c++17 hello.cpp -o hello`

---

## Namespace

Avoid global name collisions.

```cpp
#include <iostream>

int main() {
    std::cout << "Hi\n";           // qualified
    using std::cout;
    cout << "Hi again\n";
    return 0;
}
```

`using namespace std;` — OK in small programs; avoid in headers.

---

## Header vs Source

| File | Purpose |
|------|---------|
| `.h` / `.hpp` | Declarations |
| `.cpp` | Definitions |

```cpp
// math_utils.h
#pragma once
int add(int a, int b);

// math_utils.cpp
#include "math_utils.h"
int add(int a, int b) { return a + b; }
```

---

## Compilation

```bash
g++ -Wall -Wextra -std=c++17 -c file.cpp -o file.o
g++ file.o -o program
```

Or single step: `g++ -std=c++17 main.cpp utils.cpp -o app`

---

## Interview Talk Track

> "C++ extends C with classes, templates, and the STL while keeping low-level control. Code compiles to native binaries. Namespaces organize names. Modern C++ emphasizes RAII and smart pointers over manual memory management."

---

## Practice Drills

1. Explain why C++ is multi-paradigm  
2. What does `#pragma once` do?  
3. Difference between `#include <iostream>` and `#include "local.h"`  

**Next:** [variables-references-types.md](variables-references-types.md)

# C++ Programming Language Production Patterns — Interview Notes

> Patterns commonly used in production **C++ programming language** applications.

**Related:** [Best practices (advanced)](../03-advanced/cpp-best-practices-interviews.md) · [Code notes](../05-code-notes/)

---

## Project Layout

```
project/
  include/
    mylib/
      widget.h
  src/
    widget.cpp
    main.cpp
  tests/
  CMakeLists.txt
```

Separate interface (headers) from implementation.

---

## CMake Basics

```cmake
cmake_minimum_required(VERSION 3.14)
project(MyApp CXX)
set(CMAKE_CXX_STANDARD 17)
add_executable(app src/main.cpp src/widget.cpp)
target_include_directories(app PRIVATE include)
```

Industry standard build system for C++.

---

## PIMPL Idiom

Hide implementation details — faster compile times, ABI stability.

```cpp
// widget.h
class Widget {
    struct Impl;
    std::unique_ptr<Impl> pImpl;
public:
    Widget();
    ~Widget();
    void doWork();
};
```

---

## Dependency Injection

```cpp
class Logger { virtual void log(const std::string&) = 0; };

class Service {
    Logger& logger;
public:
    Service(Logger& l) : logger(l) {}
};
```

Test with mock logger.

---

## Error Handling

| Style | Use |
|-------|-----|
| Exceptions | Recoverable errors |
| std::optional | Missing value |
| std::expected (C++23) | Value or error |
| Error codes | Embedded / no-except paths |

Know project convention — Google style often avoids exceptions.

---

## const and noexcept

Mark non-throwing move operations `noexcept`. Const-correct APIs throughout.

---

## Interview Talk Track

> "Production C++ uses CMake, clear module boundaries, and PIMPL for encapsulation. Prefer smart pointers and RAII. DI enables testing. Know whether team uses exceptions or error codes."

---

## Practice Drills

1. Sketch CMake for two-file project  
2. Explain PIMPL benefits  
3. When optional vs exception?  

**Next:** [C++ cheatsheet](../07-cheatsheets/cpp-cheatsheet.md)

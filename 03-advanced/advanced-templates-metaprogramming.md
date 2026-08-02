# C++ Programming Language Advanced Templates Interview Questions — Advanced Notes

> **C++ programming language templates interview questions** — SFINAE, constexpr, variadic templates, and concepts preview.

**Related:** [Templates basics (medium)](../02-medium/templates-basics.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## Variadic Templates (C++11)

```cpp
template<typename... Args>
void log(Args... args) {
    (std::cout << ... << args) << '\n';  // C++17 fold expression
}

log(1, " ", 3.14);
```

---

## constexpr (Compile-Time)

```cpp
constexpr int square(int x) { return x * x; }
constexpr int val = square(5);  // computed at compile time
```

C++14+ constexpr functions can include loops. C++20 `consteval` — must compile-time.

---

## SFINAE (Substitution Failure Is Not An Error)

Template overload resolution fails silently — enables compile-time type traits.

```cpp
template<typename T>
typename std::enable_if<std::is_integral<T>::value, T>::type
process(T value) { return value * 2; }
```

Modern replacement: **concepts** (C++20).

---

## Concepts (C++20 Preview)

```cpp
template<std::integral T>
T add(T a, T b) { return a + b; }
```

Constrains template parameters — clearer errors.

---

## Template Metaprogramming (Awareness)

Compile-time computation via templates — e.g. `std::tuple`, type traits in `<type_traits>`.

```cpp
static_assert(std::is_same_v<int, int>);
```

Heavy TMP less common in application code — know it exists.

---

## typename in Dependent Context

```cpp
template<typename T>
void foo(T obj) {
    typename T::iterator it;  // typename required
}
```

---

## Interview Talk Track

> "Advanced templates include variadic packs, constexpr for compile-time logic, and SFINAE for conditional APIs. C++20 concepts simplify constraints. For interviews, know basics plus awareness of type traits and static_assert."

---

## Practice Drills

1. Write variadic template sum  
2. constexpr vs const — difference?  
3. What problem do concepts solve?  

**Next:** [concurrency-multithreading.md](concurrency-multithreading.md)

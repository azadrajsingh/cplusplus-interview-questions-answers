# C++ Programming Language Functions & Overloading Interview Questions — Easy Notes

> **C++ programming language functions interview questions** — overloading, default arguments, inline, and pass by reference.

**Related:** [Operators & control flow](operators-control-flow.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## Function Overloading

Same function name, **different parameter list** — resolved at compile time.

```cpp
int add(int a, int b) { return a + b; }
double add(double a, double b) { return a + b; }
int add(int a, int b, int c) { return a + b + c; }
```

Return type alone does NOT overload.

---

## Default Arguments

```cpp
void greet(const std::string& name, const std::string& prefix = "Hello") {
    std::cout << prefix << ", " << name << std::endl;
}

greet("Alice");
greet("Bob", "Hi");
```

Defaults must be trailing parameters. Define defaults in header (one place).

---

## Pass by Value / Reference / Pointer

```cpp
void byValue(std::string s);              // copy — expensive
void byRef(std::string& s);               // can modify
void byConstRef(const std::string& s);    // read-only, no copy — preferred
void byPtr(std::string* s);               // optional/nullable
```

---

## inline Functions

Suggestion to compiler to expand at call site — reduces call overhead for small functions.

```cpp
inline int square(int x) { return x * x; }
```

Modern compilers often ignore hint; still useful in headers to avoid ODR violations when defined in header.

---

## Function Templates (Preview)

```cpp
template<typename T>
T minimum(T a, T b) {
    return a < b ? a : b;
}
```

Full coverage in [templates-basics](../02-medium/templates-basics.md).

---

## Lambda Expressions (C++11)

```cpp
auto fn = [](int x) { return x * 2; };
std::sort(v.begin(), v.end(), [](int a, int b) { return a > b; });
```

---

## Interview Talk Track

> "C++ supports function overloading and default parameters unlike C. Pass large objects by const reference. inline helps small header functions. Lambdas are anonymous function objects — heavily used with STL algorithms."

---

## Practice Drills

1. Overload print for int, double, string  
2. Why const reference for read-only string param?  
3. Write lambda to filter even numbers  

**Next:** [arrays-strings-stl-intro.md](arrays-strings-stl-intro.md)

# C++ Programming Language Templates Basics Interview Questions — Medium Notes

> **C++ programming language templates interview questions** — function templates, class templates, and typename.

**Related:** [STL containers](stl-containers-algorithms.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## Function Template

```cpp
template<typename T>
T maximum(T a, T b) {
    return a > b ? a : b;
}

int m1 = maximum(3, 5);
double m2 = maximum(2.5, 1.1);
```

Compiler **instantiates** per type used — compile-time generics.

---

## Class Template

```cpp
template<typename T>
class Box {
    T value;
public:
    Box(T v) : value(v) {}
    T get() const { return value; }
};

Box<int> intBox(42);
Box<std::string> strBox("hi");
```

STL containers are class templates: `std::vector<int>`.

---

## template vs typename

In template parameter lists, `class` and `typename` are equivalent:

```cpp
template<class T>  // same as typename T
```

Inside template, `typename` disambiguates dependent types.

---

## Template Specialization

```cpp
template<>
class Box<bool> {
    // special logic for bool
};
```

Custom behavior for specific type.

---

## Non-Type Template Parameters

```cpp
template<int N>
struct Array {
    int data[N];
};

Array<10> arr;
```

---

## Limitations (Interview)

- Code bloat — each instantiation generates code  
- Must be in header typically (compiler needs full definition)  
- Error messages can be verbose  

---

## Interview Talk Track

> "Templates enable generic programming at compile time. Function templates for algorithms, class templates for containers like vector. STL is built on templates. Specialization customizes behavior for specific types."

---

## Practice Drills

1. Write template swap function  
2. vector<int> — what template args?  
3. Why templates often defined in headers?  

**Next:** [stl-containers-algorithms.md](stl-containers-algorithms.md)

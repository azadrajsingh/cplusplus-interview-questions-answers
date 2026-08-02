# C++ Programming Language Inheritance & Polymorphism Interview Questions — Medium Notes

> **C++ programming language polymorphism interview questions** — inheritance, virtual functions, override, vtable, and abstract classes.

**Related:** [OOP classes](oop-classes-objects.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## Inheritance

```cpp
class Animal {
public:
    virtual void speak() const {
        std::cout << "...\n";
    }
    virtual ~Animal() = default;  // virtual destructor!
};

class Dog : public Animal {
public:
    void speak() const override {
        std::cout << "Woof\n";
    }
};
```

---

## virtual and override

- **virtual** — dynamic dispatch at runtime  
- **override** (C++11) — explicit override, compiler checks signature  
- **final** — prevent further override  

---

## vtable Mechanism

Compiler creates **virtual table** per polymorphic class — array of function pointers. Object has vptr to vtable. Base pointer calls correct derived method.

---

## Virtual Destructor (Critical)

```cpp
Animal* a = new Dog();
delete a;  // without virtual ~Animal(), undefined behavior
```

**Rule:** Base class destructor must be virtual if deleting derived through base pointer.

---

## Pure Virtual / Abstract Class

```cpp
class Shape {
public:
    virtual double area() const = 0;
    virtual ~Shape() = default;
};
```

Cannot instantiate Shape — must subclass.

---

## Runtime Polymorphism

```cpp
std::vector<std::unique_ptr<Animal>> zoo;
zoo.push_back(std::make_unique<Dog>());
for (const auto& a : zoo) {
    a->speak();
}
```

---

## Interview Talk Track

> "virtual enables runtime polymorphism via vtable. Always virtual destructor in polymorphic base. override catches signature mistakes. Pure virtual defines interface — abstract class. Prefer unique_ptr for owned polymorphic objects."

---

## Practice Drills

1. Explain vtable in 30 seconds  
2. Why virtual destructor?  
3. Design Shape hierarchy with area()  

**Next:** [pointers-references-memory.md](pointers-references-memory.md)

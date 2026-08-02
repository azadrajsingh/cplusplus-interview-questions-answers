# C++ Programming Language OOP — Classes & Objects Interview Questions — Medium Notes

> **C++ programming language OOP interview questions** — classes, constructors, destructors, this, and access specifiers.

**Related:** [Inheritance](inheritance-polymorphism.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## Class Definition

```cpp
class Rectangle {
private:
    double width, height;

public:
    Rectangle(double w, double h) : width(w), height(h) {}

    double area() const {
        return width * height;
    }
};
```

---

## Access Specifiers

| Specifier | Access |
|-----------|--------|
| private | Class only (default for class) |
| protected | Class + derived |
| public | Everyone |

`struct` — default **public** members.

---

## Constructor & Destructor

```cpp
class FileHandler {
public:
    FileHandler(const std::string& path) {
        // open file
    }
    ~FileHandler() {
        // close file — RAII
    }
};
```

Destructor called automatically when object goes out of scope.

---

## Member Initializer List

```cpp
class Person {
    std::string name;
    int age;
public:
    Person(const std::string& n, int a) : name(n), age(a) {}
};
```

Required for const members, references, and base class construction. More efficient than assignment in body.

---

## this Pointer

Pointer to current object instance.

```cpp
void setName(const std::string& name) {
    this->name = name;
}
```

---

## const Member Functions

```cpp
int getAge() const { return age; }  // promises not to modify *this
```

const object can only call const methods.

---

## Interview Talk Track

> "C++ classes bundle data and behavior with access control. Constructors initialize via initializer lists. Destructors enable RAII. const member functions guarantee read-only access on const objects."

---

## Practice Drills

1. Write BankAccount with private balance  
2. Why initializer list over assignment in constructor?  
3. Explain this pointer use case  

**Next:** [inheritance-polymorphism.md](inheritance-polymorphism.md)

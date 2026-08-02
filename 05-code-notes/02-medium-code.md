# C++ Programming Language Medium Coding Interview Questions — Implementations

> **C++ programming language coding interview** problems with OOP, inheritance, and STL.

**Next:** [Advanced code](03-advanced-code.md)

---

## 1. BankAccount Class

```cpp
class BankAccount {
    double balance = 0;
public:
    void deposit(double amount) {
        if (amount > 0) balance += amount;
    }
    bool withdraw(double amount) {
        if (amount > balance) return false;
        balance -= amount;
        return true;
    }
    double getBalance() const { return balance; }
};
```

---

## 2. Inheritance — Shape Hierarchy

```cpp
class Shape {
public:
    virtual double area() const = 0;
    virtual ~Shape() = default;
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}
    double area() const override { return 3.14159 * radius * radius; }
};

class Rectangle : public Shape {
    double w, h;
public:
    Rectangle(double w, double h) : w(w), h(h) {}
    double area() const override { return w * h; }
};
```

---

## 3. Polymorphic Print

```cpp
void printAreas(const std::vector<std::unique_ptr<Shape>>& shapes) {
    for (const auto& s : shapes)
        std::cout << s->area() << "\n";
}
```

---

## 4. Word Frequency with map

```cpp
#include <map>
#include <string>

std::map<std::string, int> wordCount(const std::vector<std::string>& words) {
    std::map<std::string, int> freq;
    for (const auto& w : words)
        ++freq[w];
    return freq;
}
```

---

## 5. Template max

```cpp
template<typename T>
T myMax(T a, T b) {
    return a > b ? a : b;
}
```

---

## 6. Stack with vector

```cpp
#include <vector>
#include <stdexcept>

class Stack {
    std::vector<int> data;
public:
    void push(int x) { data.push_back(x); }
    int pop() {
        if (data.empty()) throw std::runtime_error("empty stack");
        int val = data.back();
        data.pop_back();
        return val;
    }
};
```

---

## Practice Drills

1. Implement operator+ for complex number class  
2. Sort vector of pairs by second element  
3. Abstract Animal with Dog, Cat speak()  

**Next:** [03-advanced-code.md](03-advanced-code.md)

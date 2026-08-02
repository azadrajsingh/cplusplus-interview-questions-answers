# C++ Programming Language Code Cheatsheet — Quick Snippets

> Copy-paste **C++ programming language interview code** snippets.

---

## I/O

```cpp
#include <iostream>
std::cout << x << std::endl;
std::cin >> x;
```

---

## vector

```cpp
#include <vector>
std::vector<int> v = {1, 2, 3};
v.push_back(4);
v.size();
```

---

## string

```cpp
#include <string>
std::string s = "hello";
s += " world";
s.length();
```

---

## Reference & const

```cpp
void foo(const std::string& s);
int& ref = x;
const int* p;   // const data
int* const p;   // const pointer
```

---

## Class

```cpp
class Foo {
public:
    Foo(int x) : val(x) {}
    int get() const { return val; }
private:
    int val;
};
```

---

## virtual / override

```cpp
virtual void foo();
void foo() override;
virtual ~Base() = default;
```

---

## Smart pointers

```cpp
#include <memory>
auto p = std::make_unique<int>(42);
auto sp = std::make_shared<int>(100);
std::weak_ptr<int> wp = sp;
```

---

## Move

```cpp
std::vector<int> v2 = std::move(v1);
Buffer(Buffer&& other) noexcept;
```

---

## STL algorithms

```cpp
#include <algorithm>
std::sort(v.begin(), v.end());
std::find(v.begin(), v.end(), x);
std::reverse(v.begin(), v.end());
```

---

## Thread & mutex

```cpp
#include <thread>
#include <mutex>
std::thread t(func);
t.join();
std::lock_guard<std::mutex> lock(mtx);
```

---

## Compile

```bash
g++ -Wall -Wextra -std=c++17 -g main.cpp -o main
```

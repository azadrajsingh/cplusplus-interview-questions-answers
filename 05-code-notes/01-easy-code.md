# C++ Programming Language Easy Coding Interview Questions — Implementations

> Beginner **C++ programming language coding interview** problems with solutions.

**Next:** [Medium code](02-medium-code.md)

---

## 1. Reverse a std::string

```cpp
#include <algorithm>
#include <string>

void reverseString(std::string& s) {
    std::reverse(s.begin(), s.end());
}

// manual
void reverseManual(std::string& s) {
    int lo = 0, hi = (int)s.size() - 1;
    while (lo < hi) std::swap(s[lo++], s[hi--]);
}
```

---

## 2. Find Maximum in vector

```cpp
#include <vector>
#include <algorithm>

int findMax(const std::vector<int>& v) {
    return *std::max_element(v.begin(), v.end());
}
```

---

## 3. Swap with References

```cpp
void swap(int& a, int& b) {
    int temp = a;
    a = b;
    b = temp;
}
```

---

## 4. Count Vowels in string

```cpp
#include <cctype>

int countVowels(const std::string& s) {
    int count = 0;
    for (char c : s) {
        c = std::tolower(c);
        if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u')
            ++count;
    }
    return count;
}
```

---

## 5. Fibonacci (Iterative)

```cpp
long long fib(int n) {
    if (n <= 1) return n;
    long long a = 0, b = 1;
    for (int i = 2; i <= n; ++i) {
        long long tmp = a + b;
        a = b;
        b = tmp;
    }
    return b;
}
```

---

## 6. Factorial

```cpp
unsigned long factorial(unsigned n) {
    unsigned long result = 1;
    for (unsigned i = 2; i <= n; ++i)
        result *= i;
    return result;
}
```

---

## 7. FizzBuzz

```cpp
#include <iostream>

void fizzBuzz(int n) {
    for (int i = 1; i <= n; ++i) {
        if (i % 15 == 0) std::cout << "FizzBuzz\n";
        else if (i % 3 == 0) std::cout << "Fizz\n";
        else if (i % 5 == 0) std::cout << "Buzz\n";
        else std::cout << i << "\n";
    }
}
```

---

## Practice Drills

1. Check palindrome with string  
2. Sum all elements in vector  
3. Remove spaces from string  

**Next:** [02-medium-code.md](02-medium-code.md)

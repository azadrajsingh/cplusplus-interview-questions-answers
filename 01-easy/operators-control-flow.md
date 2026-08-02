# C++ Programming Language Operators & Control Flow Interview Questions — Easy Notes

> **C++ programming language control flow interview questions** — operators, if/else, loops, switch, and range-for.

**Related:** [Variables & references](variables-references-types.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## Operators (C + C++ extras)

C++ adds: `<<` `>>` (stream), `new` `delete`, `::` (scope), `.*` `->*` (member pointers).

Same as C: arithmetic, relational, logical, bitwise, assignment, ternary.

---

## Control Flow

```cpp
if (score >= 90) grade = 'A';
else if (score >= 80) grade = 'B';
else grade = 'C';

for (int i = 0; i < n; i++) { }
while (condition) { }
do { } while (condition);

switch (x) {
    case 1: /* ... */ break;
    default: break;
}
```

---

## Range-Based for (C++11)

```cpp
std::vector<int> nums = {1, 2, 3};
for (int n : nums) {
    std::cout << n << " ";
}

for (const auto& item : container) {  // avoid copy
    // read-only access
}
```

Preferred over index loops for containers.

---

## break, continue, return

Same semantics as C. In C++ also use with range-for and algorithms.

---

## Short-Circuit Evaluation

`&&` and `||` don't evaluate second operand if result determined — important for safety:

```cpp
if (ptr != nullptr && ptr->isValid()) { }
```

---

## Operator Precedence

Know: `()` `[]` `->` highest, assignment lowest. Use parentheses when unclear.

---

## Interview Talk Track

> "C++ control flow matches C with additions like range-for for cleaner iteration over STL containers. Prefer const auto& in range-for to avoid copies. Short-circuit logic prevents null dereference."

---

## Practice Drills

1. Rewrite index loop as range-for  
2. switch vs if-else chain — when each?  
3. Explain short-circuit with example  

**Next:** [functions-overloading.md](functions-overloading.md)

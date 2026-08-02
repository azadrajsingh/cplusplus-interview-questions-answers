# C++ Programming Language Concurrency & Multithreading Interview Questions — Advanced Notes

> **C++ programming language multithreading interview questions** — std::thread, mutex, lock_guard, and async.

**Related:** [Smart pointers & RAII](smart-pointers-raii.md) · [Full Q&A](../cplusplus-interview-questions-and-answers.md)

---

## std::thread

```cpp
#include <thread>

void worker(int id) {
    std::cout << "Thread " << id << std::endl;
}

int main() {
    std::thread t1(worker, 1);
    t1.join();  // wait for completion
    return 0;
}
```

Always **join** or **detach** — destructor calls std::terminate if still joinable.

---

## Mutex & lock_guard

```cpp
#include <mutex>

std::mutex mtx;
int counter = 0;

void increment() {
    std::lock_guard<std::mutex> lock(mtx);
    ++counter;
}  // unlock on scope exit — RAII
```

---

## unique_lock

More flexible — defer, try_lock, timed lock. Required for condition_variable.

```cpp
std::unique_lock<std::mutex> lock(mtx);
cv.wait(lock, [] { return ready; });
```

---

## Race Condition

Undefined behavior when threads access shared data without synchronization.

**Fix:** mutex, atomic, or careful lock-free design.

---

## std::atomic

```cpp
#include <atomic>

std::atomic<int> counter{0};
counter.fetch_add(1);
```

Lock-free for simple counters — know memory ordering basics for senior roles.

---

## std::async / std::future

```cpp
auto fut = std::async(std::launch::async, [] { return compute(); });
int result = fut.get();
```

---

## Interview Talk Track

> "C++11 added thread library — thread, mutex, atomic, async. Always protect shared mutable state. lock_guard for simple RAII locking. Join threads to avoid leaks. atomics for lock-free counters when appropriate."

---

## Practice Drills

1. Fix race condition in counter example  
2. lock_guard vs unique_lock  
3. Explain deadlock and prevention  

**Next:** [cpp-best-practices-interviews.md](cpp-best-practices-interviews.md)

# C++ Programming Language Advanced Coding Interview Questions — Implementations

> Advanced **C++ programming language coding interview** — smart pointers, move semantics, and RAII.

**Related:** [Smart pointers](../03-advanced/smart-pointers-raii.md)

---

## 1. RAII File Wrapper

```cpp
#include <fstream>
#include <string>

class FileReader {
    std::ifstream file;
public:
    explicit FileReader(const std::string& path) : file(path) {}
    ~FileReader() { if (file.is_open()) file.close(); }
    bool isOpen() const { return file.is_open(); }
    std::ifstream& get() { return file; }
};
```

---

## 2. unique_ptr Factory

```cpp
#include <memory>

std::unique_ptr<Shape> createShape(const std::string& type) {
    if (type == "circle") return std::make_unique<Circle>(5.0);
    if (type == "rect") return std::make_unique<Rectangle>(3, 4);
    return nullptr;
}
```

---

## 3. Move-Enabled Buffer

```cpp
class Buffer {
    int* data;
    size_t size;
public:
    Buffer(size_t n) : data(new int[n]), size(n) {}
    ~Buffer() { delete[] data; }

    Buffer(Buffer&& other) noexcept
        : data(other.data), size(other.size) {
        other.data = nullptr;
        other.size = 0;
    }

    Buffer& operator=(Buffer&& other) noexcept {
        if (this != &other) {
            delete[] data;
            data = other.data;
            size = other.size;
            other.data = nullptr;
            other.size = 0;
        }
        return *this;
    }

    Buffer(const Buffer&) = delete;
    Buffer& operator=(const Buffer&) = delete;
};
```

---

## 4. Thread-Safe Counter

```cpp
#include <mutex>
#include <atomic>

class AtomicCounter {
    std::atomic<int> count{0};
public:
    void increment() { count.fetch_add(1); }
    int get() const { return count.load(); }
};

// or with mutex
class MutexCounter {
    std::mutex mtx;
    int count = 0;
public:
    void increment() {
        std::lock_guard<std::mutex> lock(mtx);
        ++count;
    }
};
```

---

## 5. Singleton (Meyers — C++11)

```cpp
class Config {
public:
    static Config& instance() {
        static Config inst;
        return inst;
    }
    Config(const Config&) = delete;
    Config& operator=(const Config&) = delete;
private:
    Config() = default;
};
```

---

## 6. LRU Cache Sketch (Interview)

Use `std::list` + `std::unordered_map` for O(1) get/put — common senior design question.

---

## Practice Drills

1. Implement shared_ptr use case with weak_ptr break cycle  
2. Write move-only class (deleted copy)  
3. Thread pool sketch with queue + mutex  

**Next:** [code-cheatsheet.md](code-cheatsheet.md)

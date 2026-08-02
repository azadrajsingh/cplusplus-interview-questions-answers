# Publish This Folder on GitHub (Manual — You Create the Repo)

This folder is **git-repo ready**. You create the GitHub repository yourself.

---

## 1. Create Repository

https://github.com/new

| Field | Value |
|-------|-------|
| **Name** | `cplusplus-interview-questions-answers` |
| **Description** | `Free C++ programming language interview questions & answers — OOP, STL, templates, smart pointers, move semantics & modern C++ (easy to advanced) with code notes. Open source.` |
| **Visibility** | Public |
| **Initialize** | Leave unchecked: README, .gitignore, license |

---

## 2. Topics

```
cplusplus
cpp
c-plus-plus
cpp-interview-questions
cpp-programming-language
stl
oop
smart-pointers
templates
modern-cpp
interview-preparation
open-source
```

---

## 3. Push (You Run)

```powershell
cd d:\Interview-preparation\cplusplus-interview-questions-answers

git init
git add .
git status
git commit -m "Initial commit: C++ programming language interview questions and answers — open source"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/cplusplus-interview-questions-answers.git
git push -u origin main
```

---

## 4. Optional: GitHub Pages

Settings → Pages → branch `main` → `/ (root)`.

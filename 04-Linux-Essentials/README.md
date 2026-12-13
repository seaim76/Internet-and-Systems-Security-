# Reverse Engineering — Assignment 04
## 📌 Overview

This assignment focuses on practical reverse engineering and static analysis of Linux ELF executables.

Through hands-on investigations, I analysed compiled programs, examined their validation logic, followed character transformations and explored how encrypted data can be recovered using the correct decryption parameters.

The exercises involved understanding program behaviour by inspecting compiled binaries rather than relying on their source code.

## 📂 Assignment Documents

| Document | Description |
|---|---|
| `04-reverse-engineering-exercise.pdf` | Original Master Sheet 4 — Reverse Engineering exercise instructions (sanitised copy) |
| `04-reverse-engineering-answers.md` | My completed investigation, technical findings and explanations |

## 🛠️ Topics Covered

### 1. ELF Binary Analysis
- ELF executable file format
- 64-bit Linux executables
- Stripped and non-stripped binaries
- Static binary inspection
- Disassembly and program structure

### 2. Reverse Engineering
- Analysing program control flow
- Understanding input validation
- Identifying character transformations
- Investigating string comparisons
- Reversing transformation algorithms
- Understanding byte-level operations

### 3. Data Transformation & Validation
- Character encoding and transformation
- Index-based character reordering
- Arithmetic operations on bytes
- Bitwise operations
- Understanding validation routines

### 4. Encryption & Decryption
- OpenSSL encryption
- Encrypted archive analysis
- AES-256-OFB cipher mode
- PBKDF2 key derivation
- Identifying encryption parameters

### 5. Binary Analysis Tools
- `file` — Identifying executable formats
- `objdump` — Disassembly and instruction analysis
- OpenSSL — Encryption and decryption operations

## 🎯 Learning Objectives

Through this assignment, I developed an understanding of:

- How to inspect and analyse compiled Linux executables.
- How to follow program control flow and understand validation logic.
- How character transformations and byte-level operations work.
- How to reverse simple algorithms by deriving their inverse operations.
- How to identify encrypted data and investigate encryption parameters.
- How to analyse program behaviour without access to its original source code.

## 💻 Practical Skills Developed

- ELF executable inspection.
- Static analysis and disassembly.
- Reverse engineering of input validation routines.
- Understanding character and byte transformations.
- Analysing program logic and comparisons.
- Investigating encrypted archives.
- Working with OpenSSL encryption tools.

## 🔧 Tools & Technologies

`Linux` · `ELF` · `file` · `objdump` · `OpenSSL` · `AES-256-OFB` · `PBKDF2`

## 📈 Learning Outcomes

This assignment strengthened my understanding of low-level Linux program behaviour, binary analysis, algorithmic transformations and encryption.

It also improved my ability to investigate compiled software, understand how internal validation mechanisms work and systematically derive the logic behind an executable.

---

*Part of my ongoing Linux and Systems Security practical learning portfolio at the University of Kassel.*

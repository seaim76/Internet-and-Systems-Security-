## 📌 Overview

This assignment focuses on advanced Linux internals and system security, with particular emphasis on privilege management, dynamic linking, shared libraries and shell execution.

Through hands-on exercises and security investigations, I explored how Linux programs operate across privilege boundaries and how insecure configurations or programming practices can introduce vulnerabilities.

## 📂 Assignment Documents

| Document | Description |
|---|---|
| `03-advanced-linux-exercise.pdf` | Original Master Sheet 3 — Advanced Linux exercise instructions (sanitised copy) |
| `03-advanced-linux-answers.pdf` | My completed practical investigation, findings and technical explanations (sanitised copy) |

## 🛠️ Topics Covered

### 1. Dynamic Linking & Shared Libraries
- Shared library loading
- Runtime library selection
- RUNPATH configuration
- Dynamic linking behaviour
- Library loading with `dlopen()`

### 2. Linux Privilege Management
- SUID executables
- Sudo permissions and security policies
- Environment variable handling
- Privilege boundaries
- Secure execution behaviour

### 3. Linux Security Vulnerabilities
- Unsafe dynamic library loading
- Writable library directories
- Shell injection vulnerabilities
- Improper input validation
- Information disclosure
- Insecure privileged program configurations

### 4. Shell Security & Command Execution
- Bash command interpretation
- Shell expansion and special characters
- Input filtering limitations
- User-controlled command execution
- Secure process execution

### 5. Binary Analysis & Investigation Tools
- ELF binary inspection
- `readelf` — ELF and dynamic section analysis
- `nm` — Symbol inspection
- `strings` — Extracting readable strings
- `GCC` — Compiling shared libraries
- Linux permissions and ownership

## 🎯 Learning Objectives

Through this assignment, I developed an understanding of:

- How dynamic linking and runtime library selection influence program behaviour.
- How SUID programs and delegated commands cross user privilege boundaries.
- Why insecure library loading can compromise privileged applications.
- Why validating input before passing it to a shell does not guarantee safe execution.
- How observable program behaviour can reveal otherwise hidden information.
- How to identify security weaknesses and understand appropriate mitigation techniques.

## 💻 Practical Skills Developed

- Linux command-line investigation and troubleshooting.
- ELF binary inspection and static analysis.
- Dynamic library and runtime dependency investigation.
- Linux privilege and permission analysis.
- Shell security and command execution analysis.
- Vulnerability identification and root-cause investigation.
- Security mitigation and defensive configuration.

## 🔧 Tools & Technologies

`Linux` · `Bash` · `GCC` · `readelf` · `nm` · `strings` · `Sudo` · `SSH` · `ELF` · `Dynamic Linking`

## 📈 Learning Outcomes

This assignment strengthened my practical understanding of Linux internals, privilege management, dynamic linking and secure command execution.

It also helped me develop a structured approach to investigating vulnerabilities, understanding their root causes and identifying appropriate defensive measures.

---

*Part of my ongoing Linux and Systems Security practical learning portfolio at the University of Kassel.*

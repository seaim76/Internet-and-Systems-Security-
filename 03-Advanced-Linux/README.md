## Assignment Overview

This assignment focuses on Linux internals and security, exploring how programs interact with system privileges, dynamic libraries and command interpreters.

Through practical exercises and technical investigations, I explored how security weaknesses in privileged programs, library loading and shell execution can affect Linux system security.

## Topics Covered

### 1. Dynamic Linking & Shared Libraries
- Shared library loading and execution
- Runtime library selection
- RUNPATH configuration
- `LD_PRELOAD` environment variable
- Dynamic library loading with `dlopen()`

### 2. Linux Privilege Management
- SUID and SGID executables
- Sudo permissions and security policies
- Environment variable security
- User privilege boundaries
- Secure execution behaviour

### 3. Linux Security & Vulnerabilities
- Unsafe dynamic library loading
- Writable library directories
- Shell injection vulnerabilities
- Improper input validation
- Information disclosure and leakage

### 4. Shell Security & Command Execution
- Bash command interpretation
- Shell expansion and special characters
- Input filtering limitations
- Secure command execution
- Risks of executing user-controlled input

### 5. Binary Analysis & Security Tools
- ELF binary inspection
- `readelf` — ELF and dynamic section analysis
- `nm` — Symbol inspection
- `strings` — Extracting readable strings
- `GCC` — Compiling shared libraries
- Linux file permissions and ownership

## Learning Objectives

By completing this assignment, I developed an understanding of:

- How dynamic linking and runtime library selection influence program behaviour.
- How SUID programs and delegated commands can cross user privilege boundaries.
- How insecure library loading can introduce security vulnerabilities.
- Why validating user input before passing it to a shell is not sufficient to prevent command injection.
- How program responses can expose information that should remain protected.
- How to identify security weaknesses and understand appropriate mitigation techniques.

## Practical Skills Developed

- Linux command-line investigation and troubleshooting.
- Inspecting ELF binaries and analysing program behaviour.
- Investigating dynamic libraries and runtime dependencies.
- Understanding Linux privilege escalation mechanisms.
- Identifying insecure shell execution patterns.
- Analysing security misconfigurations.
- Evaluating vulnerabilities and recommending defensive solutions.

## Tools & Technologies

`Linux` · `Bash` · `GCC` · `readelf` · `nm` · `strings` · `Sudo` · `SSH` · `Dynamic Linking` · `ELF`

## Key Takeaway

This assignment strengthened my practical understanding of Linux internals, privilege management, dynamic linking and secure command execution. It also helped me develop a structured approach to investigating security vulnerabilities, understanding their root causes and identifying appropriate defensive measures.

---

*Part of my ongoing Linux and Systems Security practical learning portfolio at the University of Kassel.*

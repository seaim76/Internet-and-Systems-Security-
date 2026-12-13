# Linux CVE Investigation — Assignment 05
## 📌 Overview

This assignment focuses on practical Linux vulnerability research and security investigation.

Through hands-on exercises in an authorised university lab environment, I investigated two independent security vulnerabilities involving delegated privileges and an exposed file-transfer service.

The investigation involved identifying unusual system configurations, checking software versions, researching known CVEs and understanding how vulnerable configurations could be exploited.

## 📂 Assignment Documents

| Document | Description |
|---|---|
| `05-linux-cves-exercise.pdf` | Original Master Sheet 5 — Linux CVEs exercise instructions (sanitised copy) |
| `05-linux-cves-answers.md` | My completed vulnerability investigation, findings and technical explanations |

## 🛠️ Vulnerabilities Investigated

### 1. CVE-2019-14287 — Sudo Security Bypass

Investigated a sudo security vulnerability involving user ID handling and restricted sudoers permissions.

**Key concepts:**
- Sudo privilege management
- Sudoers configuration
- User ID and root privileges
- Security policy validation
- Privilege escalation
- Vulnerability identification and mitigation

### 2. CVE-2015-3306 — ProFTPD mod_copy

Investigated an authentication bypass vulnerability in the ProFTPD FTP server involving its `mod_copy` module.

**Key concepts:**
- FTP service investigation
- ProFTPD configuration
- Authentication boundaries
- Server-side file copying
- Service permissions
- Unauthenticated file access
- Vulnerability remediation

## 🔍 Topics Covered

### Linux Vulnerability Research
- CVE identification and investigation
- Software version enumeration
- Comparing installed versions with known vulnerabilities
- Understanding vulnerability root causes
- Security impact assessment

### Linux Privilege Escalation
- Sudo configuration and permissions
- User identity and privilege boundaries
- Root access security
- Misconfigured delegated permissions

### Network Service Security
- FTP service enumeration
- ProFTPD investigation
- Authentication and authorization
- Exposed service capabilities
- Filesystem access boundaries

### Security Analysis & Investigation
- System enumeration
- Process and service inspection
- Software installation verification
- Configuration analysis
- Vulnerability exploitation in an authorised lab
- Security mitigation strategies

## 🎯 Learning Objectives

Through this assignment, I developed an understanding of:

- How to identify potentially vulnerable software installations.
- How to investigate installed software versions against public CVE information.
- How incorrect sudo configurations can undermine privilege restrictions.
- How exposed service functionality can create authentication vulnerabilities.
- How operating-system permissions influence vulnerability impact.
- How to investigate security weaknesses and understand appropriate defensive measures.

## 💻 Practical Skills Developed

- Linux system enumeration.
- Software version identification.
- CVE research and vulnerability analysis.
- Sudo and privilege configuration investigation.
- Network service inspection.
- FTP service security analysis.
- Root-cause investigation.
- Security risk assessment and mitigation.

## 🔧 Tools & Technologies

`Linux` · `Bash` · `Sudo` · `SSH` · `FTP` · `ProFTPD` · `Python` · `Socket Programming` · `CVE Research`

## 📈 Learning Outcomes

This assignment strengthened my practical understanding of Linux security, privilege management and network service vulnerabilities.

It also helped me develop a systematic vulnerability investigation approach:

1. Enumerate the target system.
2. Identify unusual configurations and exposed services.
3. Determine installed software versions.
4. Research relevant security vulnerabilities.
5. Analyse the root cause and security impact.
6. Evaluate appropriate defensive measures.

## 🔐 Security & Ethical Scope

All practical investigations were conducted within the authorised university laboratory environment.

This documentation focuses on technical learning, vulnerability analysis and defensive security awareness. Sensitive credentials, personal identifiers and private lab access information are intentionally excluded.

---

*Part of my ongoing Linux and Systems Security practical learning portfolio at the University of Kassel.*

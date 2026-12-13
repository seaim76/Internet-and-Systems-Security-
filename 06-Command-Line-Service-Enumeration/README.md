# Command-Line Service Enumeration — Assignment 06
## 📌 Overview

This assignment focuses on practical network service discovery and enumeration using Linux command-line tools.

Through hands-on exercises in an authorised university laboratory environment, I investigated network services, identified unfamiliar protocols, explored hidden web resources and examined TLS certificates to understand how services identify and communicate with clients.

The practical investigation involved progressing through six levels, using information discovered at each stage to determine the next step.

## 📂 Assignment Documents

| Document | Description |
|---|---|
| `06-service-enumeration-exercise.pdf` | Original Master Sheet 6 — Command-Line Service Enumeration exercise instructions (sanitised copy) |
| `06-service-enumeration-answers.pdf` | My completed practical investigation and technical findings (sanitised copy) |

## 🛠️ Topics Covered

### 1. Network Port & Service Enumeration
- TCP port discovery
- Listening service identification
- Network socket inspection
- Service version detection
- Understanding unfamiliar network services

### 2. HTTP Service Enumeration
- HTTP request and response analysis
- HTTP response headers
- Custom authentication headers
- Hidden web directory discovery
- Unlinked web resources
- Web application endpoint investigation

### 3. Custom Text Protocol Investigation
- Direct TCP service interaction
- Using Netcat for protocol investigation
- Understanding service commands and responses
- Protocol identification
- Authentication and command handling

### 4. Virtual Host Enumeration
- HTTP Host header manipulation
- Name-based virtual hosting
- Virtual host discovery
- Wordlist-based hostname enumeration
- Understanding hostname-dependent responses

### 5. TLS & Certificate Analysis
- TLS service identification
- Certificate inspection
- Subject and issuer verification
- Subject Alternative Names (SAN)
- Server Name Indication (SNI)
- Hostname-based service identification
- Self-signed certificate investigation

### 6. Command-Line Investigation & Troubleshooting
- Service discovery using Linux utilities
- Targeted network scanning
- HTTP requests using Curl
- Directory enumeration
- Direct protocol interaction
- Following application-level clues
- Systematic troubleshooting

## 🎯 Learning Objectives

Through this assignment, I developed an understanding of:

- How to discover TCP services and identify unfamiliar network protocols.
- How to investigate network services beyond basic port scanning.
- How HTTP response headers can reveal additional application resources.
- How to interact with custom text-based protocols.
- How to discover hidden web directories and endpoints.
- How virtual hosts use hostnames to deliver different application responses.
- How TLS certificates reveal service identities and hostname information.
- How SNI and HTTP Host headers influence hostname-based service selection.

## 💻 Practical Skills Developed

- Network socket inspection and service discovery.
- TCP port scanning and service identification.
- HTTP request and response analysis.
- Custom protocol investigation using Netcat.
- Web directory enumeration.
- Virtual host discovery.
- TLS certificate inspection.
- Command-line network troubleshooting.
- Structured technical investigation and documentation.

## 🔧 Tools & Technologies

`Linux` · `Bash` · `Nmap` · `Netcat` · `Curl` · `Gobuster` · `OpenSSL` · `ss` · `TCP/IP` · `HTTP` · `HTTPS` · `TLS`

## 📈 Learning Outcomes

This assignment strengthened my practical understanding of network services, application-layer protocols, web enumeration and TLS-based service identification.

It also helped me develop a systematic approach to network investigation:

1. Identify listening network services.
2. Determine which protocols the services use.
3. Investigate application responses and protocol documentation.
4. Discover hidden resources and virtual hosts.
5. Analyse TLS certificates and service identities.
6. Follow verified findings to determine the next investigation step.

## 🔐 Security & Ethical Scope

All practical investigations were conducted within the authorised University of Kassel laboratory environment.

Network scanning and service enumeration were restricted to the assigned challenge environment.

Personal identifiers, passwords, private access information and challenge credentials are intentionally excluded from this public documentation.

---

*Part of my ongoing Linux, Networking and Systems Security practical learning portfolio at the University of Kassel.*

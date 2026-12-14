 <p align="center">
  <img
    src="https://raw.githubusercontent.com/samuelmuchirasec/sammuchirasec/main/Cybersecurity%20Practitioner%20Neon%20SOC%20Banner.png"
    alt="Samuel Murimi Muchira - Cybersecurity and IT Support Professional"
    width="100%"
  />
</p>

<h1 align="center">Linux Internal Network Security Assessment</h1>

<h3 align="center">Linux Administration | Network Security | Cybersecurity Assessment</h3>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3000&pause=1000&color=00F7FF&center=true&vCenter=true&width=850&lines=Linux+Network+Security+Assessment;Network+Discovery+%26+Reconnaissance;TCP+Port+Scanning+with+Nmap;Linux+Service+Enumeration;HTTP+%26+HTTPS+Security+Analysis;Security+Assessment+%26+Reporting" alt="Typing SVG" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Environment-Linux-black?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/Focus-Network_Security-00BCD4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Assessment-Hands--On_Lab-7B1FA2?style=for-the-badge" />
</p>

<p align="center">
  <a href="https://github.com/samuelmuchirasec">
    <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github" />
  </a>
  <a href="https://www.linkedin.com/in/samuel-murimi-39a3b53a4/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" />
  </a>
</p>

---

## 🔎 Project Overview

The **Linux Internal Network Security Assessment** is a hands-on cybersecurity project focused on examining network exposure, identifying accessible services, and reviewing potential security weaknesses within a controlled lab environment.

Using Kali Linux and network assessment utilities, this project follows a structured workflow covering network discovery, TCP port scanning, service enumeration, HTTP/HTTPS validation, security analysis, and technical reporting.

The project demonstrates practical application of Linux command-line operations, networking fundamentals, reconnaissance techniques, evidence collection, and cybersecurity documentation.

## 🎯 Project Objectives

- Examine and document the assessment environment.
- Review network configuration and connectivity.
- Perform host discovery and network reconnaissance.
- Identify accessible TCP ports.
- Enumerate discovered network services.
- Investigate service and operating system indicators.
- Validate HTTP and HTTPS responses.
- Review relevant web security headers.
- Research potential security weaknesses.
- Document observations and recommendations.

## 🛠️ Technical Skills & Tools

### 💻 Linux & Networking

- Kali Linux
- Linux command-line operations
- Network configuration and troubleshooting
- IP addressing and subnet fundamentals
- TCP/IP networking
- Network connectivity testing
- Linux service identification

### 🔐 Cybersecurity

- Network reconnaissance
- Host discovery
- TCP port scanning
- Service enumeration
- Basic operating system fingerprinting
- HTTP/HTTPS inspection
- Security-header analysis
- Vulnerability research
- Security risk assessment
- Evidence collection
- Technical reporting

### 🧰 Tools & Technologies

<p>
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux" />
  <img src="https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge" />
  <img src="https://img.shields.io/badge/cURL-073551?style=for-the-badge&logo=curl" />
  <img src="https://img.shields.io/badge/OpenSSL-721412?style=for-the-badge&logo=openssl" />
  <img src="https://img.shields.io/badge/Linux-000000?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github" />
</p>

---

## 🚀 Assessment Methodology

The assessment followed a structured technical workflow:

| Phase | Activity | Purpose |
|:---:|---|---|
| 01 | Planning | Define assessment objectives and scope |
| 02 | Discovery | Examine network configuration and connectivity |
| 03 | Reconnaissance | Identify reachable hosts |
| 04 | Scanning | Discover accessible TCP ports |
| 05 | Enumeration | Investigate exposed network services |
| 06 | Validation | Examine service responses and security headers |
| 07 | Analysis | Research potential security weaknesses |
| 08 | Reporting | Document findings and recommendations |

## 📊 Key Assessment Findings

The assessment identified a web service associated with NessusWWW during service enumeration.

| Assessment Area | Observation |
|---|---|
| Identified service | NessusWWW-associated HTTPS service |
| Port | TCP 8834 |
| HTTP response | HTTP 200 OK |
| Exact software version | Not established |
| Confirmed exploitable vulnerability | None identified |
| Assessment technique | Non-destructive |

### 🔍 Web Security Analysis

The assessment included examination of security-related HTTP headers:

- HTTP Strict Transport Security (HSTS)
- Content Security Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options
- Other HTTP response headers

These observations provide opportunities for further configuration review. The presence or absence of individual headers does not independently establish exploitability.

### ⚠️ Important Technical Observation

The assessment evidence requires further validation of the target's identity and network separation from the Kali assessment machine.

An observed IP address overlap means the results should not be presented as definitive evidence of a separate Linux target until the environment is verified.

---

## 📁 Repository Structure

```text
linux-internal-assessment/
│
├── discovery/
│   └── Network discovery records
│
├── enumeration/
│   └── Service enumeration results
│
├── evidence/
│   └── Assessment screenshots and evidence
│
├── planning/
│   └── Scope and assessment planning
│
├── reports/
│   └── Technical assessment reports
│
├── scans/
│   └── Network scanning outputs
│
├── vulnerability-research/
│   └── Security research and observations
│
└── README.md
```

## 📸 Evidence & Documentation

The repository maintains supporting evidence to document the assessment process and technical observations.

Evidence categories include:

- Network configuration
- Host discovery
- Connectivity testing
- TCP port scanning
- Service enumeration
- HTTP/HTTPS validation
- Operating system identification
- Security analysis

## 📑 Assessment Reports

Technical documentation and assessment findings are maintained in the `reports/` directory.

The reports directory contains the project's assessment documentation, findings, and supporting analysis.

---

## ⚠️ Assessment Scope & Limitations

This project used non-destructive assessment techniques within a controlled lab environment.

Important limitations:

- Exploitation testing was not performed.
- No confirmed exploitable vulnerability was identified.
- The exact Nessus software version was not established.
- Some operating system identification observations require further verification.
- Remediation was not independently validated.
- Target identity and separation from the Kali assessment machine require verification.
- Findings should be interpreted within the limitations of the available assessment evidence.

The documented observations represent the evidence collected during this assessment. They are not a substitute for a complete penetration test or security audit.

## 🔧 Future Improvements

- Verify target host identity and network separation.
- Resolve overlapping assessment and target IP addresses.
- Improve operating system identification validation.
- Expand service and TLS configuration analysis.
- Conduct additional authorized vulnerability validation.
- Document remediation recommendations.
- Perform remediation verification.
- Extend testing to additional Linux lab environments.

---

## 🎓 Professional Skills Demonstrated

This project demonstrates practical development in:

- Linux system administration
- Network configuration and troubleshooting
- TCP/IP networking
- Network reconnaissance
- Nmap scanning and enumeration
- Service identification and validation
- HTTP/HTTPS security analysis
- Vulnerability research
- Cybersecurity assessment methodology
- Evidence collection and technical reporting

## 🎯 Career Interests

Interested in entry-level opportunities and practical experience in:

- IT Support Technician
- IT Help Desk Analyst
- Technical Support Specialist
- Junior Network Support Technician
- Junior Linux Administrator
- Junior SOC Analyst
- Junior Cybersecurity Analyst
- IT Security Support

---

## 🤝 Let's Connect

I am continuously developing practical technical skills in Linux administration, IT support, networking, and cybersecurity through hands-on projects and structured learning.

<p align="center">
  <a href="https://github.com/samuelmuchirasec">
    <img src="https://img.shields.io/badge/GitHub-Connect-181717?style=for-the-badge&logo=github" />
  </a>
  <a href="https://www.linkedin.com/in/samuel-murimi-39a3b53a4/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" />
  </a>
</p>

<p align="center">
  <i>Discovering. Investigating. Analyzing. Securing.</i>
</p>

<p align="center">
  <sub>© 2026 Samuel Murimi Muchira | Linux Internal Network Security Assessment</sub>
</p>

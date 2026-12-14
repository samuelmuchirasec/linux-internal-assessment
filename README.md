 <p align="center">
  <img
    src="assets/linux-internal-assessment-banner.png"
    alt="Linux Internal Network Security Assessment Banner"
    width="100%"
  />
</p>

<h1 align="center">Linux Internal Network Security Assessment</h1>

<h3 align="center">
  Linux Administration | Network Reconnaissance | Cybersecurity
</h3>

<p align="center">
  <img
    src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3000&pause=1000&color=00F7FF&center=true&vCenter=true&width=850&lines=Linux+Network+Security+Assessment;Network+Discovery+%26+Reconnaissance;TCP+Port+Scanning+with+Nmap;Linux+Service+Enumeration;HTTP+%26+HTTPS+Security+Analysis;Technical+Reporting+%26+Documentation"
    alt="Animated project description"
  />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux"/>
  <img src="https://img.shields.io/badge/Focus-Network_Security-00BCD4?style=for-the-badge" alt="Network Security"/>
  <img src="https://img.shields.io/badge/Tool-Nmap-4682B4?style=for-the-badge" alt="Nmap"/>
  <img src="https://img.shields.io/badge/Environment-Linux-black?style=for-the-badge&logo=linux" alt="Linux"/>
  <img src="https://img.shields.io/badge/Project-Hands--On_Lab-7B1FA2?style=for-the-badge" alt="Hands-on Lab"/>
</p>

<p align="center">
  <a href="https://github.com/samuelmuchirasec">
    <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github" alt="GitHub Profile"/>
  </a>
  <a href="https://www.linkedin.com/in/samuel-murimi-39a3b53a4/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn"/>
  </a>
</p>

---

## 🔎 Project Overview

The **Linux Internal Network Security Assessment** is a practical cybersecurity project documenting a structured assessment of network exposure and service security within a controlled lab environment.

The project demonstrates the use of Kali Linux and network assessment tools to examine network configuration, identify reachable hosts, discover exposed ports, enumerate services, validate service responses, and investigate potential security weaknesses.

It follows a practical security assessment workflow, from initial planning and reconnaissance to technical analysis, evidence collection, and final reporting.

The repository contains assessment documentation, scan outputs, supporting evidence, vulnerability research, and technical reports.

## 🎯 Assessment Objectives

- Examine and document the assessment environment.
- Establish the assessment scope and objectives.
- Review network configuration and connectivity.
- Identify reachable network hosts.
- Perform TCP port discovery and scanning.
- Enumerate discovered network services.
- Investigate service versions and operating system indicators.
- Validate HTTP and HTTPS service responses.
- Review relevant web security headers.
- Research potential security weaknesses.
- Document observations and security recommendations.

## 🛠️ Technical Skills & Tools

### 💻 Linux & Network Administration

- Kali Linux
- Linux command-line operations
- Network configuration and troubleshooting
- IP addressing fundamentals
- TCP/IP networking
- Host connectivity testing
- Linux service identification

### 🔐 Cybersecurity & Network Assessment

- Network reconnaissance
- Host discovery
- TCP port scanning
- Service and version enumeration
- Basic operating system fingerprinting
- HTTP/HTTPS inspection
- SSL/TLS security inspection
- Web security-header analysis
- Vulnerability research
- Security risk assessment
- Evidence collection and technical reporting

### 🧰 Tools & Technologies

<p>
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux"/>
  <img src="https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge" alt="Nmap"/>
  <img src="https://img.shields.io/badge/Curl-073551?style=for-the-badge&logo=curl&logoColor=white" alt="cURL"/>
  <img src="https://img.shields.io/badge/OpenSSL-721412?style=for-the-badge&logo=openssl&logoColor=white" alt="OpenSSL"/>
  <img src="https://img.shields.io/badge/Linux-000000?style=for-the-badge&logo=linux&logoColor=white" alt="Linux"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
</p>

---

## 🚀 Assessment Workflow

The project followed a structured assessment process to ensure that activities were documented and observations could be traced to supporting evidence.

| Phase | Activity | Description |
|:---:|---|---|
| 01 | Planning | Established assessment objectives and scope. |
| 02 | Discovery | Examined network configuration and host connectivity. |
| 03 | Scanning | Conducted network and TCP port discovery using Nmap. |
| 04 | Enumeration | Investigated discovered network services. |
| 05 | Validation | Examined service responses using supporting tools. |
| 06 | Analysis | Reviewed security observations and potential risks. |
| 07 | Reporting | Documented findings, evidence, and recommendations. |

## 📊 Key Assessment Observations

The assessment identified a web service associated with NessusWWW during service enumeration.

| Assessment Area | Observation |
|---|---|
| Identified service | NessusWWW-associated HTTPS service |
| Port | TCP 8834 |
| HTTP response | HTTP 200 OK |
| Exact software version | Not established |
| Confirmed exploitable vulnerability | None identified |
| Assessment approach | Non-destructive |

### 🔍 Web Security Observations

The assessment included a review of HTTP security-related headers, including:

- HTTP Strict Transport Security (HSTS)
- Content Security Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options
- Legacy security headers

These observations provide areas for further security configuration review. Header observations alone do not establish that a service is vulnerable or exploitable.

## 📁 Repository Structure

```text
linux-internal-assessment/
│
├── discovery/
│   └── Host discovery and network records
│
├── enumeration/
│   └── Service enumeration results
│
├── evidence/
│   └── Screenshots and assessment evidence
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

The `evidence/` directory contains supporting records intended to demonstrate the assessment process.

Evidence areas include:

- Assessment planning and scope
- Kali Linux network configuration
- Target connectivity testing
- Host discovery
- TCP port scanning
- Full port scanning
- Service version detection
- Service validation
- Operating system identification
- Service enumeration

The evidence supports the assessment workflow and provides a basis for reviewing the documented technical observations.

## 📑 Technical Reports

The `reports/` directory contains the technical documentation produced during the assessment.

- [Final Assessment Report](reports/04-final-report.md)
- [Additional Assessment Reports](reports/)

## ⚠️ Scope & Limitations

This project was conducted using non-destructive assessment techniques within a controlled lab environment.

The following limitations apply:

- Exploitation testing was not performed.
- No confirmed exploitable vulnerability was established.
- The exact Nessus software version was not verified.
- Some operating system identification observations require further validation.
- Remediation was not independently tested.
- The identity and separation of the assessment target should be verified before treating the results as an assessment of a separate Linux host.

The results represent documented assessment observations and should not be interpreted as a complete security audit or penetration test.

## 🔧 Future Improvements

- Verify the target host's identity and network configuration.
- Resolve any overlapping Kali and target IP addresses.
- Revalidate operating system identification results.
- Expand service and TLS configuration analysis.
- Conduct further authorized vulnerability validation.
- Document remediation recommendations in greater detail.
- Perform remediation verification.
- Expand the assessment using additional controlled Linux lab environments.

---

## 🎓 Skills Developed Through This Project

This practical project contributes to the development of skills in:

- Linux system administration
- Network configuration and troubleshooting
- TCP/IP networking fundamentals
- Network reconnaissance
- Nmap scanning and enumeration
- Service identification and validation
- HTTP/HTTPS security analysis
- Vulnerability research
- Cybersecurity assessment methodology
- Technical documentation
- Evidence collection and reporting

## 🎯 Career Interests

Interested in applying and developing practical technical skills in:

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

I am continuously developing practical skills in IT support, Linux administration, networking, and cybersecurity through hands-on technical projects and structured learning.

<p align="center">
  <a href="https://github.com/samuelmuchirasec">
    <img src="https://img.shields.io/badge/GitHub-Connect-181717?style=for-the-badge&logo=github" alt="GitHub"/>
  </a>
  <a href="https://www.linkedin.com/in/samuel-murimi-39a3b53a4/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn"/>
  </a>
</p>

<p align="center">
  <i>Discovering. Investigating. Analyzing. Securing.</i>
</p>

<p align="center">
  <sub>© 2026 Samuel Murimi Muchira | Linux Internal Network Security Assessment</sub>
</p>

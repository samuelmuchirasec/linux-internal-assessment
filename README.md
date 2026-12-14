 <div align="center">

# 🛡️ LINUX INTERNAL NETWORK SECURITY ASSESSMENT

### `RECONNAISSANCE` • `ENUMERATION` • `ANALYSIS` • `RISK ASSESSMENT`

**Practical Network Security | Kali Linux | Nmap | Linux Administration**

[![Kali Linux](https://img.shields.io/badge/Kali_Linux-Security-blue?logo=kalilinux&logoColor=white)](https://www.kali.org/)
![Network Security](https://img.shields.io/badge/Network-Security-00bcd4)
![Nmap](https://img.shields.io/badge/Tool-Nmap-1679A7)
![Linux](https://img.shields.io/badge/Platform-Linux-black?logo=linux)
![Status](https://img.shields.io/badge/Assessment-Completed-success)

---

`01` NETWORK DISCOVERY　 →　 `02` PORT SCANNING　 →　 `03` SERVICE ENUMERATION

`04` SECURITY ANALYSIS　 →　 `05` RISK ASSESSMENT

---

**Documenting practical skills. Building technical experience. Strengthening security.**

</div>

---

## 1. Project Overview

This project documents a structured Linux network security assessment conducted in a controlled lab environment.

The assessment focused on network discovery, port scanning, service enumeration, service validation, evidence collection, and security risk assessment.

It demonstrates practical cybersecurity skills using Kali Linux and commonly used network security tools.

## 2. Assessment Objectives

- Document the assessment environment and scope.
- Examine network configuration and connectivity.
- Identify reachable network hosts.
- Discover open, closed, and filtered ports.
- Enumerate running services.
- Perform basic operating system identification.
- Validate discovered services.
- Research potential security weaknesses.
- Document findings and recommendations.

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Security assessment environment |
| Nmap | Host discovery and port scanning |
| Curl | HTTP service validation |
| OpenSSL | SSL/TLS inspection |
| Linux CLI | Network configuration and troubleshooting |
| Git | Version control |
| GitHub | Project hosting and documentation |
| Markdown | Technical reporting |

## 4. Assessment Methodology

1. **Planning:** Defined assessment objectives and scope.
2. **Discovery:** Examined network configuration and host connectivity.
3. **Scanning:** Identified accessible network ports.
4. **Enumeration:** Investigated discovered services.
5. **Validation:** Verified service responses.
6. **Risk Assessment:** Reviewed observations and potential security implications.
7. **Reporting:** Documented findings and supporting evidence.

## 5. Key Observations

A web service associated with NessusWWW was identified on TCP port `8834`.

| Assessment Area | Observation |
|---|---|
| Identified service | NessusWWW-associated HTTPS service |
| Port | TCP 8834 |
| HTTP response | HTTP 200 OK |
| Exact software version | Not established |
| Confirmed exploitable vulnerability | None identified |
| Testing approach | Non-destructive |

### Security Header Observations

- HTTP Strict Transport Security (HSTS)
- Content Security Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options
- Legacy security headers

These observations require interpretation in the context of the service configuration and do not independently establish an exploitable vulnerability.

## 6. Repository Structure

```text
linux-internal-assessment/
│
├── discovery/
├── enumeration/
├── evidence/
├── planning/
├── reports/
├── scans/
├── vulnerability-research/
│
└── README.md
```

## 7. Evidence Collection

The `evidence/` directory contains screenshots and supporting records documenting:

- Assessment scope and planning
- Kali Linux network configuration
- Target connectivity checks
- Host discovery
- Common and full port scans
- Service version detection
- Service validation
- Operating system identification
- Service enumeration

## 8. Reports

- [Final Assessment Report](reports/04-final-report.md)
- [Risk Assessment and Supporting Reports](reports/)

## 9. Skills Demonstrated

- Linux administration
- Network reconnaissance
- TCP port scanning
- Service enumeration
- Network troubleshooting
- HTTP/HTTPS validation
- SSL/TLS inspection
- Security-header analysis
- Vulnerability research
- Evidence collection
- Technical documentation
- Security risk assessment
- Git and GitHub

## 10. Scope & Limitations

- Exploitation testing was not performed.
- No confirmed exploitable vulnerability was established.
- The exact Nessus software version was not verified.
- Some operating system identification observations require further validation.
- Remediation was not independently tested.

The findings should be interpreted as assessment observations, not proof of a successful compromise or a complete security audit.

## 11. Future Improvements

- Verify the target host's identity and network configuration.
- Reconcile any overlapping Kali and target IP addresses.
- Validate operating system identification results.
- Expand service and TLS configuration analysis.
- Conduct further authorized vulnerability validation.
- Perform remediation verification.

## 12. Professional Focus

I am developing practical skills in **IT support, Linux administration, networking, and cybersecurity**.

My interests include entry-level IT support, junior network support, security operations, and cybersecurity opportunities where I can apply hands-on technical knowledge and continue developing professionally.

---

<div align="center">

### BUILDING • LEARNING • SECURING

**Practical skills. Technical growth. Stronger security.**

[GitHub Profile](https://github.com/samuelmuchirasec)

</div>



\<p align="center">   \<img src="banner.png" width="100%" alt="Linux Internal Network Security Assessment Banner"> \</p>

\<h1 align="center">Linux Internal Network Security Assessment\</h1>

\<p align="center">
&#x20; \<strong>Practical Network Reconnaissance, Service Enumeration & Security Risk Assessment\</strong>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Platform-Kali%20Linux-blue?logo=kalilinux&logoColor=white](https://img.shields.io/badge/Platform-Kali%20Linux-blue?logo=kalilinux\&logoColor=white)" alt="Kali Linux">
&#x20; \<img src="[https://img.shields.io/badge/Focus-Network%20Security-00bcd4](https://img.shields.io/badge/Focus-Network%20Security-00bcd4)" alt="Network Security">
&#x20; \<img src="[https://img.shields.io/badge/Tools-Nmap%20%7C%20Curl%20%7C%20OpenSSL-orange](https://img.shields.io/badge/Tools-Nmap%20%7C%20Curl%20%7C%20OpenSSL-orange)" alt="Tools">
&#x20; \<img src="[https://img.shields.io/badge/Status-Completed-success](https://img.shields.io/badge/Status-Completed-success)" alt="Completed">
\</p>

---

## Project Overview

This project documents a structured Linux network security assessment conducted in a controlled lab environment.

The assessment focused on identifying network hosts, discovering exposed ports, enumerating running services, collecting supporting evidence, and evaluating potential security risks.

The exercise demonstrates practical cybersecurity skills in reconnaissance, network scanning, service validation, vulnerability research, technical documentation, and security reporting.

## Assessment Objectives

- Identify and document the assessment environment.
- Establish the assessment scope and network configuration.
- Perform host discovery and connectivity testing.
- Identify open, closed, and filtered network ports.
- Conduct service and version enumeration.
- Perform basic operating system identification.
- Validate discovered services using appropriate tools.
- Document observations and assess potential security risks.
- Produce a structured technical assessment report.

## Tools & Technologies

| Tool         | Purpose                                               |
| ------------ | ----------------------------------------------------- |
| Kali Linux   | Security assessment environment                       |
| Nmap         | Host discovery, port scanning and service enumeration |
| Curl         | HTTP service validation                               |
| OpenSSL      | SSL/TLS inspection                                    |
| Linux CLI    | Network configuration and system commands             |
| Git & GitHub | Version control and project documentation             |
| Markdown     | Technical reporting                                   |

## Assessment Methodology

The assessment followed a structured, non-destructive workflow:

1. **Planning:** Defined the assessment scope and objectives.
2. **Discovery:** Examined network configuration and identified reachable hosts.
3. **Scanning:** Conducted port and service discovery.
4. **Enumeration:** Investigated identified services and gathered additional information.
5. **Validation:** Used supporting commands to verify service responses.
6. **Risk Assessment:** Reviewed observations and documented potential security implications.
7. **Reporting:** Prepared technical findings, supporting evidence, and recommendations.

## Key Observations

The assessment identified a web service associated with NessusWWW on TCP port `8834`.

| Area                                | Observation                            |
| ----------------------------------- | -------------------------------------- |
| Service                             | NessusWWW-associated HTTPS service     |
| Port                                | TCP 8834                               |
| HTTP response                       | HTTP 200 OK                            |
| Software version                    | Exact version not established          |
| Confirmed exploitable vulnerability | None identified during this assessment |
| Testing approach                    | Non-destructive                        |

### Security Considerations

The assessment documented HTTP security-header observations, including:

- HTTP Strict Transport Security (HSTS)
- Content Security Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options
- Legacy security-header observations

These observations should be interpreted in the context of the actual service configuration. The presence or absence of individual headers does not, by itself, establish that a vulnerability is exploitable.

## Repository Structure

```text
linux-internal-assessment/
│
├── discovery/
│
├── enumeration/
│
├── evidence/
│
├── planning/
│
├── reports/
│
├── scans/
│
├── vulnerability-research/
│
└── README.md
```

## Evidence & Documentation

The `evidence/` directory contains screenshots and supporting assessment records documenting the practical workflow, including:

- Assessment scope and planning
- Kali Linux network configuration
- Target connectivity checks
- Host discovery
- Common and full port scans
- Service version detection
- Service validation
- Operating system identification
- Service enumeration

The `reports/` directory contains the written assessment documentation.

### Main Reports

- [Final Assessment Report](reports/04-final-report.md)
- [Risk Assessment](reports/)

*Open the reports directory to review the available supporting reports.*

## Skills Demonstrated

- Network reconnaissance
- TCP port scanning
- Service enumeration
- Basic Linux administration
- Network troubleshooting
- HTTP/HTTPS service validation
- Security-header inspection
- Vulnerability research
- Technical documentation
- Evidence collection
- Risk identification and reporting
- Git and GitHub project management

## Scope & Limitations

This was a controlled, non-destructive assessment.

- Exploitation testing was not performed.
- No confirmed exploitable vulnerability was established.
- The exact Nessus software version was not verified.
- Some operating system identification observations require further validation.
- Remediation was not independently tested.

The findings should therefore be treated as assessment observations rather than proof of a successful compromise or a complete security audit.

## Future Improvements

- Reconcile network configuration and target-host identity.
- Verify operating system identification results.
- Investigate service exposure and configuration.
- Perform additional authorized vulnerability validation.
- Expand security-header and TLS configuration analysis.
- Add a clearly documented remediation verification stage.

## Professional Focus

I am developing practical skills in **IT support, Linux administration, networking, and cybersecurity**, with an interest in entry-level opportunities where I can apply hands-on technical knowledge, troubleshoot systems, and continue growing in security operations.

---

\<p align="center">
&#x20; \<strong>Documenting practical skills. Building technical experience. Strengthening security.\</strong>
\</p>

\<p align="center">
&#x20; \<a href="[https://github.com/samuelmuchirasec](https://github.com/samuelmuchirasec)">GitHub Profile\</a>
\</p>

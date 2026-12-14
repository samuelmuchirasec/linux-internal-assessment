# FINAL SECURITY ASSESSMENT REPORT
## Linux System and Internal Network Security Assessment

**Project Category:** Cybersecurity / Infrastructure Security  
**Assessment Type:** Internal Network and Linux System Security Assessment  
**Assessment Environment:** VirtualBox Laboratory  
**Assessment Platform:** Kali Linux  
**Target IP Address:** `10.0.2.15`  
**Assessment Date:** 12 December 2026  
**Assessment Approach:** Authorized, non-destructive security testing  
**Report Version:** 1.0

---

# 1. Executive Summary

This project involved conducting an authorized internal network and Linux system security assessment within a controlled virtual laboratory environment.

The assessment was designed to identify exposed network services, examine service configurations, investigate potential security weaknesses and evaluate associated risks.

Kali Linux was used as the assessment platform, with network discovery and enumeration techniques applied against the designated laboratory target.

The assessment followed a structured methodology covering:

1. Planning and scope definition.
2. Target validation.
3. Host discovery and reconnaissance.
4. TCP port scanning.
5. Service and version detection.
6. Linux system identification.
7. Safe service enumeration.
8. Vulnerability research, risk assessment and reporting.

During the service enumeration phase, TCP port 8834 was identified as an HTTPS-enabled service associated with Tenable Nessus.

HTTP response analysis returned `200 OK` and identified the web server through the `Server: NessusWWW` response header.

Several positive browser security configurations were observed, including HTTP Strict Transport Security (HSTS), Content Security Policy (CSP), X-Frame-Options and X-Content-Type-Options.

The vulnerability research and risk assessment phases documented potential security concerns requiring additional verification.

No confirmed exploitable vulnerability was established from the evidence available for this report.

The project demonstrates practical application of network reconnaissance, service identification, Linux security assessment, evidence collection, vulnerability research and security documentation.

# 2. Project Objectives

The primary objective was to assess the security posture of an authorized internal laboratory system.

Specific objectives included:

- Identify active hosts within the authorized assessment environment.
- Discover accessible TCP network services.
- Identify service names and available version information.
- Establish the target operating system where evidence permits.
- Perform safe enumeration of discovered services.
- Investigate potential vulnerabilities associated with identified software.
- Evaluate security risks and potential impacts.
- Recommend appropriate security improvements.
- Maintain supporting evidence and technical documentation.

# 3. Assessment Scope

## 3.1 Environment

The assessment was conducted using a virtualized laboratory environment.

| Component | Description |
|---|---|
| Assessment machine | Kali Linux |
| Virtualization platform | Oracle VirtualBox |
| Target address | 10.0.2.15 |
| Network environment | Internal laboratory |
| Primary assessment tools | Nmap, curl, OpenSSL and Linux utilities |
| Assessment approach | Non-destructive |

## 3.2 Scope limitations

The assessment was restricted to the designated laboratory environment.

Testing focused on network discovery, service identification, safe enumeration, security configuration analysis and vulnerability research.

Destructive testing, unauthorized exploitation and activities outside the approved assessment scope were excluded.

# 4. Assessment Methodology

The assessment followed a systematic security testing process.

## 4.1 Planning and Scope Definition

The initial phase established the assessment objectives, authorized target and testing boundaries.

Activities included:

- Defining the assessment objectives.
- Identifying the laboratory environment.
- Establishing the target address.
- Selecting appropriate assessment tools.
- Defining non-destructive testing procedures.

**Outcome:** Assessment scope and methodology established.

## 4.2 Target Validation

Target validation ensured that assessment activities were directed at the intended laboratory system.

The target address used during the assessment was:

`10.0.2.15`

The assessment proceeded within the authorized laboratory environment.

**Outcome:** Target established for the assessment.

## 4.3 Host Discovery and Reconnaissance

Host discovery was performed to establish the availability of the target system and gather initial network information.

Nmap was used as the primary network discovery tool.

The purpose of this phase was to:

- Identify reachable hosts.
- Establish target availability.
- Gather initial network information.
- Prepare for subsequent port scanning.

**Outcome:** Reconnaissance performed as part of the assessment workflow.

Detailed discovery results should be referenced from the corresponding saved scan evidence.

## 4.4 TCP Port Scanning

TCP port scanning was used to investigate network services accessible on the target.

The assessment focused on identifying:

- Open TCP ports.
- Closed TCP ports.
- Filtered TCP ports.
- Network service exposure.

Nmap was used to perform the scanning activities.

One service subsequently investigated in detail was:

`8834/tcp`

The detailed service observations are documented in the service enumeration and vulnerability research sections.

**Outcome:** TCP service investigation performed.

## 4.5 Service and Version Detection

Service identification was conducted to determine the applications associated with discovered ports.

Nmap service detection produced the following preliminary fingerprint for port 8834:

`ssl/nessus-xmlrpc?`

The identification was subsequently supported by an HTTPS response containing:

`Server: NessusWWW`

This provided stronger evidence that the service was associated with the Tenable Nessus platform.

The exact installed software version was not established.

**Outcome:** NessusWWW service identified; exact software version remains unverified.

## 4.6 Linux System Identification

The Linux system identification phase focused on establishing operating system information using available system identification techniques.

The preferred host-level identification method was:

```bash
cat /etc/os-release
```

This command can establish the distribution name, version and related operating system information when executed on the target.

The corresponding host-level output should be retained as evidence where available.

**Outcome:** Operating system identification is documented as an assessment activity; exact distribution and release are not asserted in this report without supporting output.

## 4.7 Safe Service Enumeration

Safe enumeration examined the behavior and observable configuration of discovered services without attempting destructive exploitation.

Particular attention was given to the HTTPS service on TCP port 8834.

The following command was used:

```bash
curl -k -sS -D - -o /dev/null \
https://10.0.2.15:8834
```

The response included:

```http
HTTP/1.1 200 OK
Server: NessusWWW
Content-Type: text/html
Connection: close
```

Additional security headers were collected and evaluated during vulnerability research.

**Outcome:** HTTPS service response and security configuration information collected.

## 4.8 Vulnerability Research and Analysis

The vulnerability research phase investigated potential security weaknesses associated with the identified Nessus service.

Research considered:

- Software identification.
- Version-specific vulnerabilities.
- Vendor security advisories.
- TLS configuration.
- HTTP security headers.
- Authentication and access control.

The following research resources were identified:

- NIST National Vulnerability Database: https://nvd.nist.gov/
- Tenable Security Advisories: https://www.tenable.com/security/tns
- CISA Known Exploited Vulnerabilities: https://www.cisa.gov/known-exploited-vulnerabilities-catalog

The exact Nessus version was not established, preventing reliable version-specific CVE correlation.

No confirmed exploitable vulnerability was established.

**Outcome:** Preliminary vulnerability research completed; additional verification required.

# 5. Technical Findings

## 5.1 Identified Service

| Attribute | Observation |
|---|---|
| Target IP | 10.0.2.15 |
| Port | 8834/TCP |
| Protocol | HTTPS |
| Server identification | NessusWWW |
| HTTP response | 200 OK |
| Content type | text/html |
| Software family | Tenable Nessus |
| Exact version | Unknown |

### Technical interpretation

The service identification indicates that the target exposes a Nessus-associated HTTPS web interface.

Port 8834 is the default HTTPS interface port commonly used by Nessus.

The HTTP response confirms that the service responded successfully to the request.

The exact software release and the authentication requirements for administrative functionality remain unverified.

## 5.2 HTTP Security Header Analysis

The following headers were observed.

| Header | Configuration | Assessment |
|---|---|---|
| X-Frame-Options | DENY | Positive |
| X-XSS-Protection | 1; mode=block | Legacy |
| X-Content-Type-Options | nosniff | Positive |
| Content-Security-Policy | Configured | Positive |
| Strict-Transport-Security | max-age=31536000; includeSubDomains | Positive |
| Expect-CT | max-age=0 | Deprecated mechanism |
| Cache-Control | must-revalidate | Further review |

### Security observations

**Clickjacking protection**

The X-Frame-Options header prevents the interface from being embedded in frames.

**MIME sniffing protection**

The X-Content-Type-Options header instructs browsers not to perform MIME-type sniffing.

**Content Security Policy**

The application implements a policy restricting resource loading, framing and form submission behavior.

**HTTPS enforcement**

The HSTS header requests HTTPS enforcement for a one-year period in supporting browsers.

**Legacy security mechanisms**

The X-XSS-Protection and Expect-CT headers represent legacy browser security mechanisms. Their presence does not independently establish a vulnerability.

## 5.3 Vulnerability Findings

The available evidence supports the following findings.

| Finding ID | Description | Classification |
|---|---|---|
| F-01 | NessusWWW service identified on TCP 8834 | Informational |
| F-02 | HTTPS service successfully responds | Informational |
| F-03 | X-Frame-Options configured | Positive control |
| F-04 | X-Content-Type-Options configured | Positive control |
| F-05 | Content Security Policy configured | Positive control |
| F-06 | HSTS configured | Positive control |
| F-07 | Legacy browser security headers observed | Informational |

No confirmed exploitable vulnerability was identified from the available evidence.

# 6. Risk Assessment

The risk assessment considered the potential consequences of service exposure and unverified security configurations.

## 6.1 Risk Register

| ID | Risk scenario | Assessment |
|---|---|---|
| RA-01 | Administrative interface exposure | Provisional medium |
| RA-02 | Potential outdated Nessus version | Undetermined |
| RA-03 | Potential authentication weaknesses | Undetermined |
| RA-04 | Potential TLS configuration weaknesses | Undetermined |
| RA-05 | Legacy browser security headers | Low, informational |

### RA-01: Administrative interface exposure

The Nessus-associated interface is accessible over HTTPS.

If access controls are improperly configured, unauthorized individuals could potentially access sensitive vulnerability assessment information or administrative functionality.

**Recommended treatment:** Restrict access to authorized administrative systems and verify authentication controls.

The medium classification is provisional and does not establish that unauthorized access is possible.

### RA-02: Software version management

The exact software version remains unknown.

An outdated release could contain applicable publicly documented vulnerabilities.

**Recommended treatment:** Identify the installed version and review relevant Tenable security advisories.

### RA-03: Authentication security

Authentication controls have not been established through the available evidence.

**Recommended treatment:** Verify authentication requirements, account protections and access permissions through authorized testing.

### RA-04: TLS configuration

The service responds over HTTPS, but its complete TLS configuration has not been evaluated.

**Recommended treatment:** Review supported protocols, cipher suites and certificate configuration.

### RA-05: Legacy security headers

Legacy security-related headers were observed.

**Recommended treatment:** Review header configuration against modern browser security practices.

# 7. Remediation Recommendations

The following recommendations are intended to improve the target system's security posture.

| Priority | Recommendation | Security objective |
|---|---|---|
| High | Verify Nessus version and apply applicable updates | Reduce software vulnerability exposure |
| High | Restrict TCP 8834 access | Protect administrative interface |
| High | Verify strong authentication controls | Prevent unauthorized access |
| Medium | Review TLS configuration | Protect communications |
| Medium | Validate certificate configuration | Maintain secure HTTPS |
| Medium | Review HTTP security headers | Maintain browser security controls |
| Medium | Monitor vendor advisories | Maintain vulnerability awareness |
| Low | Review obsolete security headers | Improve configuration consistency |

These recommendations represent proposed security improvements, not completed remediation actions.

# 8. Evidence and Documentation

Evidence collection was an important component of the assessment.

The project maintains supporting technical artifacts, including scan outputs, command results and screenshots.

The evidence should remain organized according to the existing project methodology.

The principal evidence categories are:

1. Planning and target validation.
2. Host discovery.
3. TCP port scanning.
4. Service and version detection.
5. Linux system identification.
6. Safe enumeration.
7. Vulnerability research.
8. Risk assessment and reporting.

### Evidence preservation

The following artifacts are particularly relevant to the port 8834 investigation:

- Nmap service identification output.
- Nessus HTTP response headers.
- HTTPS service response.
- TLS certificate inspection, when completed.
- Nessus version identification, when completed.
- CVE research evidence, when completed.
- Risk assessment screenshots.

Only collected evidence should be included in the final GitHub submission.

# 9. Assessment Limitations

The assessment was conducted using non-destructive techniques and the evidence available from the laboratory environment.

The following limitations apply:

- The exact Nessus version has not been established.
- Version-specific CVE applicability has not been confirmed.
- Complete TLS configuration testing has not been documented.
- Authentication and authorization testing have not been established.
- Exploitability testing was not performed.
- Host-level operating system details require supporting output in the final evidence set.
- Remediation actions have not been independently validated.

The absence of confirmed vulnerabilities should not be interpreted as proof that the target system is completely secure.

# 10. Overall Security Assessment

Based on the available evidence, the target exposes a Nessus-associated HTTPS service on TCP port 8834.

The service returned a successful HTTP response and demonstrated several positive browser security configurations.

The principal security considerations concern administrative service exposure, software version management, authentication and TLS configuration.

No confirmed exploitable vulnerability was established.

The assessment therefore provides a documented baseline of the observed service and its security configuration, together with recommendations for further verification and security improvement.

# 11. Conclusion

The Linux System and Internal Network Security Assessment demonstrated the application of structured cybersecurity assessment techniques within an authorized virtual laboratory.

The project covered network reconnaissance, TCP port scanning, service identification, Linux system assessment, safe enumeration, vulnerability research and risk assessment.

The investigation of TCP port 8834 identified a NessusWWW service and provided practical evidence of its HTTPS response behavior and security header configuration.

The assessment also demonstrated the importance of distinguishing between confirmed vulnerabilities, potential risks and positive security controls.

Further verification of the Nessus version, applicable CVEs, authentication controls and TLS configuration would strengthen the completeness of the security assessment.

The collected findings, technical evidence and remediation recommendations provide a foundation for continued security monitoring and improvement.

---

## Assessment Summary

| Assessment area | Status |
|---|---|
| Planning and scope definition | Completed |
| Target validation | Completed |
| Host discovery | Performed; detailed output retained separately |
| TCP port scanning | Performed; detailed output retained separately |
| Service identification | NessusWWW identified |
| Linux system identification | Evidence verification required |
| Safe enumeration | Completed for documented service |
| Vulnerability research | Preliminary |
| Risk assessment | Preliminary |
| Remediation recommendations | Documented |
| Exploitation testing | Not performed |

**Final Project:** Linux System and Internal Network Security Assessment

**Assessment Environment:** Authorized VirtualBox Laboratory

**Report Status:** Final consolidated report, with explicitly identified verification limitations.

**Prepared for:** Cybersecurity Technical Portfolio

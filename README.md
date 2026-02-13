# Cyber Security Internship
## Task 15: Vulnerability Assessment & Risk Prioritization

### Objective
Perform vulnerability assessment using Nessus Essentials and prioritize risks based on CVE and CVSS scores.

---

## Tool Used
- Nessus Essentials

---

##  Scope
Target System: Kali Linux (Local Lab Environment)

---

## Identified Vulnerabilities

1. Ruby REXML DoS (CVE-2025-58767)
2. Apache Log4j Security Bypass

---

## Risk Classification

| Vulnerability | Severity | Risk Level |
|--------------|----------|------------|
| Apache Log4j | High | High |
| REXML DoS | Medium | Medium |

---

## Remediation Actions

### Ruby REXML
- Upgraded to version 3.4.2
- Removed older versions
- Verified installed version

### Apache Log4j
- Upgraded to 2.25.3
- Replaced bundled JAR in OWASP ZAP
- Verified manifest version

---

## Outcome
- Vulnerabilities identified
- Risk prioritized
- Remediation applied
- Verification completed

---

## Skills Demonstrated
- Vulnerability Assessment
- CVE Mapping
- CVSS Analysis
- Risk Prioritization
- Patch Management


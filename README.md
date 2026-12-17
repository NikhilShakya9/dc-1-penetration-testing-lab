# DC-1 Penetration Testing Lab

**Vulnerability Assessment | Linux Security | Privilege Escalation**

A controlled penetration testing assessment of the intentionally vulnerable VulnHub DC-1 virtual machine, demonstrating network reconnaissance, web application vulnerability assessment, Linux privilege escalation, and defensive remediation recommendations.

## Project Overview

| Attribute | Details |
|---|---|
| Target | VulnHub DC-1 |
| Environment | Local virtual laboratory |
| Network | NAT |
| Assessment type | Vulnerability assessment and penetration testing |
| Target operating system | Linux |
| Tools | Nmap, Metasploit, Python, Linux utilities |
| Vulnerability | CVE-2014-3704 (Drupalgeddon) |
| Outcome | Root-level access verified |

## Scope and Authorization

This assessment was conducted against an intentionally vulnerable virtual machine in a controlled local laboratory environment for educational purposes.

The assessment focused on identifying exposed services, validating a known web application vulnerability, evaluating local privilege boundaries, and documenting appropriate defensive controls.

No external production systems were included in the assessment scope.

## Assessment Methodology

The assessment followed three primary stages:

1. Network reconnaissance and service enumeration.
2. Web application vulnerability validation and initial access.
3. Linux privilege escalation assessment and verification.

## Phase 1: Reconnaissance and Enumeration

Nmap was used to identify exposed network services, service versions, and application information on the target virtual machine.

### Service Enumeration Results

| Port | Service | Observed version | Assessment priority |
|---|---|---|---|
| 22/TCP | SSH | OpenSSH 6.0p1 | Identified |
| 80/TCP | HTTP | Apache 2.2.22 | Primary assessment target |
| 111/TCP | rpcbind | Not recorded | Identified |

Service enumeration identified Drupal 7 as the content management system running on the web server.

The HTTP service was selected for further vulnerability assessment.

### Evidence

<img width="1083" height="783" alt="Nmap service enumeration results for the DC-1 laboratory target" src="https://github.com/user-attachments/assets/243df9df-f20b-4a3c-9bf0-c044357d0faf" />

## Phase 2: Vulnerability Validation and Initial Access

The assessment identified a vulnerable Drupal installation affected by CVE-2014-3704, commonly known as Drupalgeddon.

This vulnerability involves unauthenticated SQL injection in affected Drupal 7 versions and can enable unauthorized administrative access or remote code execution.

| Attribute | Finding |
|---|---|
| Vulnerability identifier | CVE-2014-3704 |
| Vulnerability category | SQL injection |
| Affected application | Drupal 7 |
| Validation tool | Metasploit Framework |
| Observed impact | Remote shell access |
| Initial user context | www-data |

Controlled vulnerability validation resulted in shell access under the low-privileged web service account.

The user identity was verified using the Linux whoami utility.

### Evidence

<img width="498" height="149" alt="Initial shell access and web service account identity verification" src="https://github.com/user-attachments/assets/0b194656-d5ad-4679-888e-ec3eee3f0a12" />

## Phase 3: Linux Privilege Escalation Assessment

Following initial access, the target file system was examined for insecure permissions and potential privilege escalation conditions.

The assessment identified an inappropriate SUID permission on the /usr/bin/find executable.

### Security Finding

| Attribute | Finding |
|---|---|
| Affected component | /usr/bin/find |
| Misconfiguration | SUID root permission |
| Initial privilege | Low-privileged web service account |
| Security impact | Local privilege escalation |
| Verified outcome | Root-level access |

The SUID permission allowed the executable to operate with elevated privileges, creating an unintended privilege escalation path.

A Python-based terminal upgrade was also used to improve shell interaction during the assessment.

Subsequent identity verification confirmed successful escalation to the root user on the target virtual machine.

### Evidence

<img width="827" height="240" alt="Verification of successful root-level privilege escalation on DC-1" src="https://github.com/user-attachments/assets/60566d55-88d7-4c9c-80d2-0a25d7129d6f" />

## Findings Summary

| ID | Security finding | Potential impact | Priority |
|---|---|---|---|
| DC1-01 | Drupal installation affected by CVE-2014-3704 | Unauthorized access and remote code execution | Critical |
| DC1-02 | Insecure SUID permission on find | Local privilege escalation | High |

The priorities represent qualitative laboratory assessments rather than independently calculated CVSS scores.

The assessment demonstrates how an application vulnerability and an operating system permission misconfiguration can combine to compromise a Linux system.

## Remediation Recommendations

### 1. Application Patch Management

- Upgrade Drupal to a currently supported and security-maintained release.
- Maintain an inventory of application versions and dependencies.
- Monitor vendor security advisories.
- Validate remediation through follow-up vulnerability assessment.

### 2. Linux Permission Hardening

- Remove unnecessary SUID permissions from affected executables.
- Review privileged binaries against a trusted operating system baseline.
- Apply least-privilege principles to service accounts.
- Periodically audit file ownership and permission changes.

### 3. Network and Service Hardening

- Restrict network access to required services.
- Disable unnecessary services after assessing operational requirements.
- Apply appropriate firewall rules and network segmentation.
- Maintain supported versions of exposed network services.

### 4. Security Monitoring

- Monitor web application and authentication logs.
- Investigate unexpected processes initiated by web service accounts.
- Monitor changes to privileged executable permissions.
- Establish alerts for suspicious privilege escalation activity.

## Assessment Limitations

- Testing was limited to a single intentionally vulnerable virtual machine.
- The assessment does not represent a comprehensive production penetration test.
- Not every exposed service was investigated.
- Remediation measures are recommendations; their implementation and effectiveness were not independently validated.
- Findings reflect the target configuration observed during the original laboratory assessment.

## Learning Outcomes

- Network reconnaissance and service enumeration.
- Web application vulnerability identification.
- Understanding the impact of unauthenticated application vulnerabilities.
- Linux file permissions and SUID security risks.
- Privilege escalation assessment and identity verification.
- Vulnerability remediation and defensive security reasoning.
- Evidence-based technical documentation.

## References

- [VulnHub](https://www.vulnhub.com/)
- [CVE-2014-3704 — NVD](https://nvd.nist.gov/vuln/detail/CVE-2014-3704)
- [Drupal Security Advisory — SA-CORE-2014-005](https://www.drupal.org/SA-CORE-2014-005)
- [Nmap Documentation](https://nmap.org/docs.html)

---

**Author:** Nikhil Shakya

**Project category:** Foundational cybersecurity laboratory

[GitHub Profile](https://github.com/NikhilShakya9) | [Hybrid Cloud Security Operations Lab](https://github.com/NikhilShakya9/hybrid-cloud-security-operations-lab)

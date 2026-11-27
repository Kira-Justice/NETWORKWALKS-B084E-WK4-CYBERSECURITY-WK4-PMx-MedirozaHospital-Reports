# Mediroza General Hospital — Penetration Testing Engagement

> **Networkwalks Training Program — Batch B083, Week 4**
> Black-box Penetration Test | Educational Engagement

## ⚠️ Disclaimer

This repository documents a **training penetration testing exercise** conducted under explicit written authorization from Networkwalks as part of a structured cybersecurity training program. All testing was performed strictly within the agreed scope and rules of engagement.

**Specific exploit payloads, working credentials, and step-by-step reproduction details have intentionally been omitted or redacted from this public write-up.** The target application is a live, internet-accessible system; publishing a fully working exploit chain publicly would allow unauthorized third parties to compromise it before remediation occurs. Full technical detail is reserved for the confidential report submitted to my instructor.

These techniques must never be applied to any system without explicit written permission from its owner. Unauthorized access to computer systems is illegal under laws such as the Computer Fraud and Abuse Act (US), the Computer Misuse Act (UK), and equivalent legislation elsewhere.

## 📋 Project Overview

| | |
|---|---|
| **Engagement Type** | Black-box Penetration Test |
| **Duration** | 5 Days |
| **Methodology** | Reconnaissance → Enumeration → Vulnerability Analysis → Exploitation → Reporting |

## 🎯 Objectives

The engagement was structured around four milestones:

1. **Initial Access** — Identify and exploit a vulnerability to gain unauthorized access to a restricted patient-facing area of the application.
2. **Data Extraction** — Analyze and recover the contents of protected files retrieved during initial access.
3. **Further Exposure Analysis** — Investigate metadata and file properties to identify additional sensitive data exposure.
4. **Reporting** — Produce a professional penetration testing report documenting findings, risk ratings, and remediation guidance.

## 🛠️ Tools & Techniques Used

- **Nmap** — Port scanning and service/version fingerprinting
- **Gobuster / FFUF** — Directory and content discovery, with response-size filtering to eliminate wildcard/soft-404 false positives
- **Browser DevTools** — Request/response inspection, form behavior analysis
- **Manual authentication testing** — Behavioral analysis of login mechanisms
- **Manual SQL Injection testing** — Identification and controlled demonstration of an injection vulnerability
- File metadata and property analysis for post-access investigation

## 🔎 Summary of Findings

| ID | Finding | Risk Rating | Category |
|---|---|---|---|
| F-01 | SQL Injection leading to Authentication Bypass | **Critical** | CWE-89 / OWASP A03:2021 — Injection |
| F-02 | Directory Listing Enabled | Medium | CWE-548 — Information Exposure |
| F-03 | Verbose Database Error Messages Disclosed | Medium | CWE-209 — Information Exposure Through Error Message |

*(Additional findings from later milestones to be added as the engagement is completed.)*

### Key Lesson

The root-cause vulnerability (F-01) stemmed from unsanitized, directly concatenated user input in a backend SQL query — a textbook case of why **parameterized queries / prepared statements** are non-negotiable in any application handling sensitive data, especially in regulated sectors like healthcare where a breach directly exposes Protected Health Information (PHI).

## 📑 Methodology Summary

1. **Reconnaissance** — Passive and active information gathering to map the target's technology stack and attack surface.
2. **Content Discovery** — Enumerated hidden directories and files, filtering out wildcard-response noise from the application's soft-404 behavior.
3. **Behavioral Analysis** — Tested the authentication mechanism's response to invalid, malformed, and edge-case input to identify weaknesses in input handling.
4. **Controlled Exploitation** — Demonstrated real-world impact of the identified vulnerability within the agreed rules of engagement.
5. **Documentation** — Captured evidence and produced a full report aligned with industry-standard structure (Executive Summary, Methodology, Findings, Risk Ratings, Remediation).

## 🛡️ Remediation Highlights

- Replace dynamic/concatenated SQL queries with parameterized queries or an ORM with built-in query binding.
- Disable directory listing at the web server configuration level.
- Suppress verbose error output in production; log detailed errors server-side only.
- Apply least-privilege database account permissions.
- Introduce a secure SDLC with mandatory security code review prior to deployment.

## 📄 Full Report

The complete, detailed penetration testing report — including full reproduction steps, screenshots, and CVSS scoring — was submitted privately to my instructor as the final deliverable for this training engagement and is not included in this repository.

---

*This project was completed as part of a structured, authorized cybersecurity training program. It is shared here to document skills developed in reconnaissance, web application testing, vulnerability analysis, and professional security reporting.*

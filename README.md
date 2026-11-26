# Mediroza Hospital Penetration Testing

![Cybersecurity](https://img.shields.io/badge/Project-Cybersecurity-blue)
![Networkwalks Academy](https://img.shields.io/badge/Training-Networkwalks%20Academy-green)
![Assessment](https://img.shields.io/badge/Duration-5_Days-orange)
![Status](https://img.shields.io/badge/Report-Complete-success)

## About

Week 4 black-box penetration-testing assessment completed for **Networkwalks Cybersecurity Internship**.

| Project detail | Value |
|---|---|
| **Student** | Hardik Tiwari |
| **Target** | Mediroza Hospital |
| **Domain** | `medirozahospital.com` |
| **Assessment** | 5-day black-box web application test |
| **Submitted** | 26 November 2026 |

## Download the report

[![Download PDF](https://img.shields.io/badge/Download_Final_Report-PDF-red?style=for-the-badge&logo=adobeacrobatreader)](Final_Report/Final_Penetration_Testing_Report.pdf)
[![View Markdown](https://img.shields.io/badge/View_Report-Markdown-blue?style=for-the-badge&logo=markdown)](Final_Report/Final_Penetration_Testing_Report.md)

## Executive findings

| Milestone | Verified result | Severity |
|---|---|---|
| **M1 – Proof of Access** | SQL authentication bypass using `admin' --` with an arbitrary password, resulting in authenticated portal access. | **High** |
| **M2 – PDF Recovery** | Three password-protected PDFs were recovered and readable document access was demonstrated. | **Informational** |
| **M3 – Confidential Discovery** | An SQL database backup was directly accessible through a public web resource. | **High** |

## Evidence

### M1 – Proof of Access

| EV-001: WHOIS | EV-002: Ping | EV-003: Nmap |
|---|---|---|
| ![WHOIS evidence](Final_Report/evidence-redacted/01-whois.png) | ![Ping evidence](Final_Report/evidence-redacted/02-ping.png) | ![Nmap evidence](Final_Report/evidence-redacted/03-nmap.png) |

| EV-004: SQL bypass | EV-005: Authenticated portal |
|---|---|
| ![SQL testing evidence](Final_Report/evidence-redacted/04-sql-test.png) | ![Portal access evidence](Final_Report/evidence-redacted/05-portal-loggedin.png) |

### M2 – PDF Recovery

| EV-006 | EV-007 | EV-008 |
|---|---|---|
| ![PDF recovery 1](Final_Report/evidence-redacted/06-pdf1cracked.png) | ![PDF recovery 2](Final_Report/evidence-redacted/07-pdf2cracked.png) | ![PDF recovery 3](Final_Report/evidence-redacted/08-pdf3cracked.png) |

| EV-009 | EV-010 | EV-011 |
|---|---|---|
| ![Recovered PDF 1](Final_Report/evidence-redacted/09-patient-01.png) | ![Recovered PDF 2](Final_Report/evidence-redacted/10-patient-02.png) | ![Recovered PDF 3](Final_Report/evidence-redacted/11-patient-03.png) |

### M3 – Confidential Discovery

| EV-012: Directory discovery | EV-013: Resource location | EV-014: Database backup |
|---|---|---|
| ![Gobuster evidence](Final_Report/evidence-redacted/12-gobuster-results.png) | ![Database location evidence](Final_Report/evidence-redacted/13-shareholder-employees-database.png) | ![Database exposure evidence](Final_Report/evidence-redacted/14-data-exposure.png) |

## Tools used

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration-testing environment |
| WHOIS | Domain registration information |
| nslookup | DNS information gathering |
| Ping | Reachability verification |
| Nmap | TCP and service discovery |
| Gobuster | Web resource discovery |
| Networkwalks Hash Calculator | PDF hash-related analysis |
| Networkwalks Password Cracker | PDF password recovery |

## Security and privacy

Sensitive report copies are redacted. Patient information, employee details, shareholder records, and recovered passwords are not reproduced publicly.

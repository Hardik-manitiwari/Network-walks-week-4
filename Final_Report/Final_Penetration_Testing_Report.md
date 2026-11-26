# Mediroza Hospital — Final Penetration Testing Report

**Networkwalks Cybersecurity Internship – Week 4**  
**Target:** Mediroza Hospital — medirozahospital.com  
**Student:** Hardik Tiwari  
**Submission date:** 26 November 2026

## Executive Summary

This assessment found:

- M1 reconnaissance evidence, successful portal presentation, and SQL authentication bypass using the username payload `admin' --` with an arbitrary password.
- M2 password recovery and readable access for three supplied PDF reports.
- M3 an unlinked web resource and direct browser access to an SQL database backup.

The public backup is the highest-confidence exposure. SQL authentication bypass is confirmed by the supplied payload and resulting authenticated portal access.

## Scope

5-day, black-box web application assessment. Social engineering and denial-of-service testing were excluded.

## Methodology

Passive recon, network discovery, web testing, PDF recovery, resource enumeration and evidence review.

## Tools

WHOIS, nslookup, Ping, Nmap, Gobuster, Networkwalks Hash Calculator and Networkwalks Password Cracker.

## Detailed findings

See `Vulnerability_Findings.md`.

## Milestone Results

- **M1:** EV-001 through EV-005.
- **M2:** EV-006 through EV-011.
- **M3:** EV-012 through EV-014.

## Risk Assessment

| Finding | Rating |
|---|---|
| M1-01 SQL authentication bypass / SQL injection | High, confirmed |
| M2-01 PDF password recovery | Informational |
| M3-01 Public database backup | High |

## Recommendations

See `Remediation_Recommendations.md`.

## Conclusion

The public SQL backup should be removed immediately and reviewed for sensitive disclosure. Portal database errors require validation and remediation. The supplied PDFs demonstrate weak or recoverable password protection and should be stored and shared with stronger controls.

## Appendix

See `Evidence_Index.md` and the evidence thumbnails in `evidence-redacted/`.

## Confirmation required

- Exact start and end dates were not provided.
- Database record authenticity was not independently verified.
- PDF algorithms and key strength were not independently verified.

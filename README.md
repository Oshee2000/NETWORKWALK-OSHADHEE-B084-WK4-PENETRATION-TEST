# NETWORKWALKSEMMANUEL-B084-WK4-PENETRATION-TEST
Penetration Test
# Mediroza General Hospital – Web Application Penetration Testing

## Project Overview

This project documents an authorised black-box web application penetration testing exercise conducted as part of the **Networkwalks Week 4 Cybersecurity Program (Batch B083)**.

The assessment focused on identifying security weaknesses in a simulated hospital web application, analysing potential information disclosure risks, documenting evidence, and recommending appropriate security improvements.

## Objectives

- Perform reconnaissance and information gathering.
- Identify authentication and input-validation weaknesses.
- Investigate potential SQL injection vulnerabilities.
- Assess the security of password-protected PDF documents.
- Inspect document metadata for information disclosure.
- Identify exposed backup files and sensitive database information.
- Prepare a professional penetration testing report with remediation recommendations.

## Scope

**Target:** Mediroza General Hospital training environment  
**Assessment Type:** Black-Box Web Application Penetration Testing  
**Program:** Networkwalks – Week 4

All activities were limited to the authorised training environment and the assignment scope.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Kali Linux | Penetration testing environment |
| cURL | HTTP requests and reconnaissance |
| Wget | File retrieval within the authorised scope |
| qpdf | PDF password and document handling |
| ExifTool | Document metadata analysis |
| SQL text editor | Database backup inspection |
| Microsoft Word | Penetration testing report preparation |

## Assessment Methodology

The assessment followed these stages:

1. **Reconnaissance:** Gathered publicly available information about the target application.
2. **Authentication Testing:** Investigated login behaviour and authentication weaknesses.
3. **Vulnerability Analysis:** Evaluated input-handling and SQL injection risks.
4. **Document Security Assessment:** Examined PDF access controls and password protection.
5. **Metadata Analysis:** Inspected document metadata for unintended information disclosure.
6. **Backup Analysis:** Investigated exposed backup resources and relevant database records.
7. **Reporting:** Documented findings, assessed risks, and proposed remediation measures.

## Key Findings

The exercise covered the following security issues:

| ID | Finding | Severity |
|---|---|---|
| F-01 | Username Enumeration | Medium |
| F-02 | SQL Injection | Critical |
| F-03 | Unauthorised Patient Report Access | High |
| F-04 | Weak PDF Passwords | High |
| F-05 | Sensitive PDF Metadata | Medium |
| F-06 | Exposed Legacy Backup Directory | Critical |
| F-07 | Sensitive Information in Database Backup | Critical |

*Severity ratings follow the assignment solution guide and should be interpreted in the context of this training exercise.*

## Recommendations

- Implement generic authentication error messages.
- Use parameterised queries and prepared statements.
- Enforce server-side authorisation for sensitive documents.
- Use strong document encryption where appropriate.
- Remove unnecessary metadata from published documents.
- Disable public directory listing.
- Store database backups outside publicly accessible directories.
- Apply appropriate access controls and encryption to backup files.

## Repository Structure

```text
mediroza-web-penetration-testing/
│
├── README.md
├── report/
├── evidence/
└── documentation/
```

## Learning Outcomes

Through this exercise, I gained practical experience in:

- Web application reconnaissance.
- Identifying common web application vulnerabilities.
- Understanding authentication and access-control weaknesses.
- Analysing PDF document security and metadata.
- Reviewing database backup exposure.
- Evidence collection and risk assessment.
- Writing professional penetration testing reports.

## Disclaimer

This repository documents an authorised cybersecurity training exercise.

All testing activities were conducted within the permitted assignment scope. This project is intended for educational and portfolio purposes only.

Sensitive information, credentials, private records, and exploit details are intentionally excluded from this public repository.

## Author

**[Your Name]**  
Cybersecurity Learner | IT Undergraduate


# Networkwalks-B084D-week4

# Mediroza General Hospital – Penetration Testing Assessment 🔐

## Project Overview

This repository documents my **NetworkWalks Week 4 Cybersecurity Training Assessment**, based on the Mediroza General Hospital lab environment.

The project focused on identifying information-disclosure vulnerabilities, reviewing exposed web resources, analysing PDF security, and investigating database backup exposure.

- **Target:** https://medirozahospital.com
- **Assessment Date:** November 26, 2026
- **Engagement Type:** Authorized, instructor-provided training exercise
- **Training Program:** NetworkWalks Cybersecurity Internship

📄 **Final Report:** [Mediroza General Hospital Penetration Test Report](Mediroza_General_Hospital_Penetration_Test_Report.pdf)

## 🎯 Objectives

- Perform reconnaissance of the target web application.
- Identify publicly exposed directories and resources.
- Assess PDF documents and their metadata.
- Investigate exposed database backup information.
- Document security findings and recommend remediation measures.

## 🔍 Assessment Milestones

### M1 – Reconnaissance and Web Exposure
- Conducted DNS and HTTP reconnaissance.
- Reviewed `robots.txt` and publicly accessible paths.
- Analysed HTTP response headers.
- Identified directory listing and an exposed database backup.

### M2 – PDF Security Review
- Assessed three supplied PDF reports.
- Performed password-protection testing and metadata inspection.
- Used PDF analysis tools to investigate document security.
- Identified metadata containing clues about the database backup location.

### M3 – Database Backup Exposure
- Reviewed the exposed SQL backup locally.
- Examined database structure and information categories.
- Identified staff-related fields and shareholder table structures.
- Evaluated the potential impact of database exposure.

*Sensitive record values are intentionally excluded from this repository.*

### M4 – Reporting and Remediation
- Consolidated technical findings and supporting evidence.
- Evaluated security risks and potential impact.
- Prepared remediation recommendations.
- Completed the final penetration testing report.

## 🛠️ Tools & Technologies

- Kali Linux
- cURL
- dig
- WhatWeb
- ExifTool
- John the Ripper
- PDF2John
- QPDF
- Linux Command-Line Utilities

## ⚠️ Key Findings

The assessment documented the following security issues:

1. Public exposure of a database backup.
2. Potential exposure of sensitive staff information.
3. Exposure of shareholder-related information.
4. Disclosure of internal information through PDF metadata.
5. Directory listing enabled on exposed web paths.

Detailed evidence, risk assessments, and remediation recommendations are available in the final report.

## 📁 Repository Structure

```text
NetworkWalks_Week4/
│
├── README.md
├── Mediroza_General_Hospital_Penetration_Test_Report.pdf
│
├── M1/
│   ├── screenshots/
│   ├── headers/
│   ├── recon/
│   └── findings/
│
├── M2/
│   ├── pdfs/
│   ├── hashes/
│   ├── recovered/
│   └── reports/
│
└── M3/
    ├── evidence/
    └── reports/
```

Some working files are intentionally excluded to protect sensitive exercise data.

## 🔒 Evidence Handling & Responsible Disclosure

- No raw SQL backups or confidential PDF reports are published.
- Recovered passwords, hashes, and wordlists are excluded.
- Personal identifiers and confidential records are not disclosed.
- Screenshots and logs are reviewed and redacted before sharing.
- All testing activities were restricted to the authorized training environment.

## 📌 Conclusion

This assessment provided hands-on experience in reconnaissance, web information-disclosure analysis, PDF security testing, metadata investigation, database backup analysis, and penetration testing documentation.

It highlighted the importance of securing database backups, disabling unnecessary directory listings, protecting sensitive documents, removing unnecessary metadata, and implementing proper access controls.

**Week 04 – Completed Successfully! ✅**

---

*Cybersecurity Internship – NetworkWalks | Batch B084*  
*Project: Mediroza General Hospital Penetration Testing Assessment*

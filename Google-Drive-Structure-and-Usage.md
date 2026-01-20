# Google Drive Structure and Usage

This page defines how the WRDLNKDN Google Drive is organized and where files belong while they are actively being worked on.

If you are unsure where a file goes, start here.

This page defines **operational organization only**.  
It does not define governance, authority, approval, or publishing rules.

For file lifecycle rules and GitHub publishing guidance, see:  
https://github.com/WRDLNKDN/WebDev/wiki/File-Management-and-Asset-Lifecycle

For a complete index of project tools and authoritative links, see:  
https://github.com/WRDLNKDN/WebDev/wiki/Resources

---

## TL;DR

- Google Drive is organized by **function**, not by file type or workflow stage  
- Files remain in Google Drive during Draft, Review, and Final  
- Only explicitly approved files placed in **GitHub-Ready** are copied to GitHub  
- When in doubt, choose the folder based on **how the file is used**, not what it is  

---

## Google Drive Root

Shared Google Drive (access granted by link):  
https://drive.google.com/drive/folders/1G8CrDH7P7VY7goEZviS-QqWgrvQRH_ir

Top-level structure:

WRDLNKDN/  
├── Marketing/  
├── Engineering/  
├── Operations/  
└── Finance/  

The root contains **functional domains only**.  
Active files, drafts, and intake mechanisms do not live at the root.

---

## Marketing

Used for outward-facing materials, brand assets, and campaigns.

Structure:

Marketing/  
├── Social/  
│   ├── Canva/  
│   └── Exports/  
├── Campaigns/  
│   ├── Launches/  
│   └── Events/  
├── Branding/  
│   ├── <project>/ <Draft, Review, Final>  
│   ├── Colors-and-Typography/  
│   ├── Brand-Guidelines/  
│   └── WRDLNKDN Slogans (file)  
├── GitHub-Ready/  

Notes:

- Social/Canva/ contains editable working files only  
- Social/Exports/ contains rendered assets for review or use  
- Branding assets move through Draft, Review, and Final within their project folder  
- WRDLNKDN Slogans is a **single canonical brand reference file**  
- GitHub-Ready/ is an explicit intent gate for GitHub publication  
- Files outside GitHub-Ready/ do **not** belong in GitHub  

---

## Engineering

Used for technical working artifacts.

Structure:

Engineering/  
└── Architecture-Diagrams/  

Notes:

- Working diagrams and drafts only  
- Authoritative architecture decisions live in the wiki  
- Google Drive is not the system of record for architecture  

---

## Operations

Used for governance execution, participation intake, and operational records.

Structure:

Operations/  
├── Committees/  
├── Stakeholder Signup (Form)  
└── Stakeholders and Contributors (Sheet)  

Notes:

- Intake, participation, and governance records live here  
- Policies, authority, and decisions are defined in the wiki  
- Drive holds drafts, working notes, and executed records only  

---

## Finance

Used for financial records and fundraising materials.

Structure:

Finance/  
├── <year>/ <type>  
└── Fundraising/ <campaign>  

Notes:

- Financial records are organized by year and category  
- Fundraising materials are grouped by campaign  
- Receipts and reimbursement handling follow:  
  https://github.com/WRDLNKDN/WebDev/wiki/Reimbursement-Request  

---

## Source of Truth Summary

- Wiki: rules, governance, onboarding, decisions  
- Google Drive: working files and executed records  
- GitHub: code and explicitly approved assets  
- Discord: discussion and coordination  

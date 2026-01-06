# Google Drive Structure and Usage

This page defines how the WeirdLinkedIn Google Drive is organized and how files should be placed and managed within it.

It answers two questions:
1. Where does this file live in Google Drive?
2. What state should it be in while it lives there?

For a complete list of project links and tools, see:  
https://github.com/WRDLNKDN/WebDev/wiki/Resources

For full lifecycle and GitHub publishing rules, see:  
https://github.com/WRDLNKDN/WebDev/wiki/File-Management-and-Asset-Lifecycle

---

## TL;DR

Google Drive is organized by **function**, not file type.  
Files stay in Google Drive through all states: Draft, Review, and Final.  
Only approved files that are required by the repository are copied to GitHub.

If you are unsure where something belongs, place it by **what it is used for**, not by who created it.

---

## Google Drive Root

Shared Google Drive (anyone with the link can access):  
https://drive.google.com/drive/folders/1G8CrDH7P7VY7goEZviS-QqWgrvQRH_ir

The Drive root is organized by **functional ownership**, not lifecycle stage.

---

## How Organization Works (One Mental Model)

Every file in Google Drive has **two independent attributes**:

### 1. Functional Folder (where it lives)
This never changes unless the purpose of the file changes.

Marketing  
Engineering  
Operations  
Finance  
Community  

### 2. Status (what stage it is in)
This changes over time while the file stays in the same functional folder.

Draft / Working  
For Review  
Final / Approved  

**Status does not determine folder placement.**

---

## File Status Rules (Applies Everywhere)

### Draft / Working
- Default state for new files
- Iteration expected
- Informal naming allowed

### For Review
- Ready for feedback but not approved
- Use either:
  - `REVIEW` subfolder, or
  - `_REVIEW` filename suffix

### Final / Approved
- Approved and ready for use
- Use either:
  - `FINAL` subfolder, or
  - Clear naming indicating approval
- Final does **not** automatically mean GitHub

---

## Functional Folder Definitions and Examples

### Marketing
Outward-facing promotion, branding, and public communications.

Examples:
- Brand logos and color palettes
- LinkedIn and website banners
- Social media post exports
- Copy, messaging, boilerplate
- Campaign materials (fundraisers, launches)

Typical paths:
- Marketing/Branding/Logos/
- Marketing/Banners/LinkedIn/
- Marketing/Social/Exports/
- Marketing/Copy/

Not here:
- Architecture diagrams
- Governance documents
- Budgets

---

### Engineering
Platform design, build, and technical documentation.

Examples:
- Architecture diagrams
- Technical design docs
- API specifications
- Environment diagrams
- Developer references

Typical paths:
- Engineering/Architecture/
- Engineering/Docs/
- Engineering/Diagrams/

Not here:
- Marketing graphics
- Community communications

---

### Operations
How the project is run and governed.

Examples:
- Governance documentation
- Contributor policies
- Processes and workflows
- Steering Committee notes
- Decision records

Typical paths:
- Operations/Governance/
- Operations/Processes/
- Operations/Policies/

Not here:
- Creative assets
- Code or build artifacts

---

### Finance
Money, funding, and reimbursement tracking.

Examples:
- Fundraising plans
- Expense reimbursement spreadsheets
- Budget forecasts
- Financial tracking documents

Typical paths:
- Finance/Fundraising/
- Finance/Expenses/
- Finance/Budgets/

Not here:
- Marketing creative
- Engineering documentation

---

### Community
People-focused collaboration and engagement.

Examples:
- Event planning notes
- Community announcements
- Partnership discussions
- Working group outlines
- Contributor engagement initiatives

Typical paths:
- Community/Events/
- Community/Partnerships/
- Community/Communications/
- Community/Initiatives/

Not here:
- Governance decisions
- Technical documentation

---

## GitHub Boundary (Important)

GitHub is **not** a working location.

Only files that are:
- Final and approved
- Required by the site, documentation, or repository

are copied to GitHub under the `/assets` directory:  
https://github.com/WRDLNKDN/WebDev/tree/main/assets

Everything else remains in Google Drive.

---

## When in Doubt

If you are unsure:
- Choose the folder based on **use**, not creator
- Default to Draft
- Ask in Discord before creating a new pattern  
  https://discord.gg/RkenxynH
- Update this page if a new rule is established

Consistency beats cleverness.

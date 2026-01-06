This page defines how the WRDLNKDN Google Drive is organized and how files should be placed while they are being worked on.

Its purpose is to make file placement predictable and consistent during collaboration.

For a complete list of project links and tools, see:  
https://github.com/WRDLNKDN/WebDev/wiki/Resources

For rules on how files move from Drive to GitHub, see:  
https://github.com/WRDLNKDN/WebDev/wiki/File-Management-and-Asset-Lifecycle

---

## TL;DR

Google Drive is organized by **function**, not file type or lifecycle stage.  
Files remain in Google Drive while they are Draft, For Review, and Final.  
Only approved files required by the repository are copied to GitHub `/assets`.

If you are unsure where something belongs, choose the folder based on **how it is used**.

---

## Google Drive Root

Shared Google Drive (anyone with the link can access):  
https://drive.google.com/drive/folders/1G8CrDH7P7VY7goEZviS-QqWgrvQRH_ir

The Drive root is organized by functional ownership, not lifecycle state.

---

## How Google Drive Organization Works

Every file in Google Drive has **two independent attributes**:

### 1. Functional Folder
This determines *where* the file lives and should not change unless the file’s purpose changes.

Marketing  
Engineering  
Operations  
Finance  
Community  

### 2. Lifecycle Status
This determines *what stage* the file is in and may change over time.

Draft / Working  
For Review  
Final / Approved  

Lifecycle status does **not** determine folder placement.

Lifecycle rules are defined here:  
https://github.com/WRDLNKDN/WebDev/wiki/File-Management-and-Asset-Lifecycle

---

## Lifecycle Status Conventions (Drive Only)

These conventions apply **within all functional folders**.

### Draft / Working
- Default state for new files
- Iteration expected
- Informal naming acceptable

### For Review
- Ready for feedback, not yet approved
- Use either:
  - `REVIEW` subfolder, or
  - `_REVIEW` filename suffix

### Final / Approved
- Approved and ready for use
- Use either:
  - `FINAL` subfolder, or
  - Clear naming indicating approval

Final status does **not** automatically mean GitHub.

---

## Functional Folder Definitions and Examples

### Marketing
Outward-facing promotion, branding, and public communications.

Examples:
- Logos and brand elements
- Website and LinkedIn banners
- Social media exports
- Copy and messaging
- Campaign materials

Not here:
- Architecture diagrams
- Governance documents
- Budgets

---

### Engineering
Platform design, build, and technical documentation.

Examples:
- Architecture diagrams
- Technical design documents
- API specifications
- Developer references

Not here:
- Marketing graphics
- Community announcements

---

### Operations
How the WRDLNKDN project is run and governed.

Examples:
- Governance documentation
- Contributor policies
- Processes and workflows
- Steering Committee notes

Not here:
- Creative assets
- Code or build artifacts

---

### Finance
Money, funding, and reimbursement tracking.

Examples:
- Fundraising documentation
- Expense tracking
- Budget forecasts

Not here:
- Marketing creative
- Engineering documentation

---

### Community
People-focused collaboration and engagement.

Examples:
- Event planning
- Community announcements
- Partnerships
- Working group materials

Not here:
- Governance decisions
- Technical documentation

---

## Relationship to GitHub

GitHub is **not** a working location.

Only files that are:
- Final and approved in Google Drive
- Required by the site, documentation, or repository

are copied to GitHub under `/assets`:  
https://github.com/WRDLNKDN/WebDev/tree/main/assets

All other files remain in Google Drive.

---

## When in Doubt

If you are unsure where a file belongs or how it should be marked:
- Choose the folder based on use, not creator
- Default to Draft
- Ask in Discord before creating new patterns  
  https://discord.gg/RkenxynH
- Update this page if a new rule is established

Consistency beats cleverness.

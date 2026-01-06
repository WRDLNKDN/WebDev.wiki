# File Management and Asset Lifecycle

This page defines how files move from creation to publication across Google Drive and GitHub.

Its purpose is to keep collaboration simple, repositories clean, and the source of truth unambiguous.

For a complete list of project links and tools, see:  
https://github.com/WRDLNKDN/WebDev/wiki/Resources

For exact Google Drive folder placement and organization, see:  
https://github.com/WRDLNKDN/WebDev/wiki/Google-Drive-Structure-and-Usage

---

## TL;DR

Google Drive is the source of truth for all working files:  
https://drive.google.com/drive/folders/1G8CrDH7P7VY7goEZviS-QqWgrvQRH_ir

Files stay in Drive until they are reviewed and approved.  
Only approved, final files that are required by the repository are copied into GitHub.

GitHub `/assets` is a downstream snapshot, not a working folder:  
https://github.com/WRDLNKDN/WebDev/tree/main/assets

If it is not final in Drive, it does not belong in GitHub.

---

## Source of Truth

### Google Drive  
https://drive.google.com/drive/folders/1G8CrDH7P7VY7goEZviS-QqWgrvQRH_ir

- Where work happens  
- Where drafts, reviews, and final approvals live  

Drive structure details:  
https://github.com/WRDLNKDN/WebDev/wiki/Google-Drive-Structure-and-Usage

---

### GitHub  
https://github.com/WRDLNKDN/WebDev

- Where approved outputs are published  
- Contains only files required by the site, documentation, or repository  

Approved asset snapshots live here:  
https://github.com/WRDLNKDN/WebDev/tree/main/assets

Planning and tracking:  
https://github.com/orgs/WRDLNKDN/projects/1

Drive first. GitHub last.

---

## Asset Lifecycle Stages

### 1. Draft and Working Files

Location:  
Google Drive only  
https://drive.google.com/drive/folders/1G8CrDH7P7VY7goEZviS-QqWgrvQRH_ir

Examples:
- Canva working files
- Early design exports
- In progress copy
- Iterative versions

Rules:
- Multiple versions are allowed  
- Informal naming is acceptable  
- These files must not be added to GitHub  

---

### 2. Review Files

Location:  
Google Drive only  
https://drive.google.com/drive/folders/1G8CrDH7P7VY7goEZviS-QqWgrvQRH_ir

Files that are ready for feedback but not yet approved.

Acceptable patterns:
- Subfolder named `REVIEW`
- Filename suffix such as `_REVIEW`

Rules:
- Still not eligible for GitHub  
- Subject to feedback and revision  

---

### 3. Final and Approved Files

Location:  
Google Drive only  
https://drive.google.com/drive/folders/1G8CrDH7P7VY7goEZviS-QqWgrvQRH_ir

Files that are approved and ready for use.

Recommended patterns:
- `FINAL` subfolder  
- Clear naming that indicates approval  

Rules:
- These are the default files people should use  
- Changes require intentional rework  
- Final does not automatically mean published to GitHub  

---

### 4. GitHub Distribution Snapshot

Location:  
GitHub repository `/assets` directory  
https://github.com/WRDLNKDN/WebDev/tree/main/assets

Only files that meet all criteria below may be copied to GitHub:
- Approved and final in Google Drive  
- Required by the site, documentation, or repository  
- Not actively edited by non developers  

Examples:
- Logos used by the website  
- Default banners referenced by the frontend  
- Images required for README or documentation  

Non examples:
- Drafts  
- Canva files  
- Campaign one offs  
- Experimental designs  

---

## Maintaining Parity Between Drive and GitHub

GitHub assets must always map back to an approved file in Google Drive:  
https://drive.google.com/drive/folders/1G8CrDH7P7VY7goEZviS-QqWgrvQRH_ir

Recommended approaches:
- Maintain a `GITHUB` subfolder inside `FINAL`  
- Or document clearly which Drive file corresponds to the GitHub copy  

If a file cannot be traced back to Drive, it does not belong in GitHub.

---

## Guiding Rule

Google Drive is where work happens.  
GitHub is where approved outputs are published.

This rule overrides all edge cases.

Related guidance:
- Resources  
  https://github.com/WRDLNKDN/WebDev/wiki/Resources
- Google Drive Structure and Usage  
  https://github.com/WRDLNKDN/WebDev/wiki/Google-Drive-Structure-and-Usage

---

## Questions and Exceptions

If a file does not clearly fit this lifecycle:
- Ask in Discord  
  https://discord.gg/RkenxynH
- Or open a GitHub issue  
  https://github.com/WRDLNKDN/WebDev/issues

If a new rule is established, update this page.

Consistency beats cleverness.

This page defines how files move from creation to publication across Google Drive and GitHub.

Its purpose is to keep collaboration simple, repositories clean, and the source of truth unambiguous.

For a complete list of project links and tools, see:
https://github.com/WRDLNKDN/WebDev/wiki/Resources

For exact Google Drive folder placement and organization, see:
https://github.com/WRDLNKDN/WebDev/wiki/Google-Drive-Structure-and-Usage

---

## TL;DR

Google Drive is the source of truth for all working files.  
Files stay in Drive until they are reviewed and approved.  
Only approved, final files that are required by the repository are copied into GitHub.

GitHub Assets is a downstream snapshot, not a working folder.

If it is not final in Drive, it does not belong in GitHub.

---

## Source of Truth

Google Drive  
- Where work happens  
- Where drafts, reviews, and final approvals live  

GitHub  
- Where approved outputs are published  
- Contains only files required by the site, documentation, or repository  

Drive first. GitHub last.

---

## Asset Lifecycle Stages

### 1. Draft and Working Files

Location:  
Google Drive only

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
GitHub repository `/Assets` folder

Only files that meet all criteria below may be copied to GitHub:
- Approved and final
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

GitHub Assets must always map back to an approved file in Drive.

Recommended approaches:
- Maintain a `GITHUB` subfolder inside `FINAL`
- Or document clearly which Drive file corresponds to the GitHub copy

If a file cannot be traced back to Drive, it does not belong in GitHub.

---

## Guiding Rule

Google Drive is where work happens.  
GitHub is where approved outputs are published.

This rule overrides all edge cases.

---

## Questions and Exceptions

If a file does not clearly fit this lifecycle:
- Ask in Discord before introducing a new pattern
- Update this page if a new rule is established

Consistency beats cleverness.

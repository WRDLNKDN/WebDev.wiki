This page defines how files move from creation to publication across Google Drive and GitHub for the WRDLNKDN project.

Its purpose is to keep collaboration simple, repositories clean, and the source of truth unambiguous.

For a complete list of project links and tools, see:  
https://github.com/WRDLNKDN/WebDev/wiki/Resources

For where files physically live in Google Drive, see:  
https://github.com/WRDLNKDN/WebDev/wiki/Google-Drive-Structure-and-Usage

---

## TL;DR

Google Drive is the source of truth for all working files.  
Files stay in Drive through Draft, Review, and Final states.  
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

Drive organization rules live here:  
https://github.com/WRDLNKDN/WebDev/wiki/Google-Drive-Structure-and-Usage

---

### GitHub
https://github.com/WRDLNKDN/WebDev

- Where approved outputs are published
- Contains only files required by the site, documentation, or repository

Approved asset snapshots live in the `/assets` directory:  
https://github.com/WRDLNKDN/WebDev/tree/main/assets

Planning and tracking:  
https://github.com/orgs/WRDLNKDN/projects/1

Drive first. GitHub last.

---

## Asset Lifecycle Stages

### 1. Draft and Working

Location: Google Drive only

- Default state
- Iteration expected
- Informal naming acceptable
- Never added to GitHub

---

### 2. For Review

Location: Google Drive only

- Ready for feedback
- Not yet approved

Conventions:
- `REVIEW` subfolder, or
- `_REVIEW` filename suffix

Still not eligible for GitHub.

---

### 3. Final and Approved

Location: Google Drive only

- Approved and ready for use
- Default reference version

Conventions:
- `FINAL` subfolder, or
- Clear naming indicating approval

Final does not automatically mean published to GitHub.

---

### 4. GitHub Distribution Snapshot

Location:  
GitHub `/assets` directory  
https://github.com/WRDLNKDN/WebDev/tree/main/assets

Files copied to GitHub must be:
- Final and approved in Drive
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

## Guiding Rule

Google Drive is where work happens.  
GitHub is where approved outputs are published.

This rule overrides all edge cases.

---

## Questions and Exceptions

If a file does not clearly fit this lifecycle:
- Ask in Discord  
  https://discord.gg/RkenxynH
- Or open a GitHub issue  
  https://github.com/WRDLNKDN/WebDev/issues

Consistency beats cleverness.

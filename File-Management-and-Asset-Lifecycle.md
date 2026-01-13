# File Management and Asset Lifecycle

This page defines how files move from creation to publication across
**Google Drive** and **GitHub** within WRDLNKDN.

Its purpose is to keep collaboration simple, repositories clean, and the
**source of truth clear**.

This page defines an **operational model**, not legal requirements or governance
authority.

For Drive organization rules, see:  
https://github.com/WRDLNKDN/WebDev/wiki/Google-Drive-Structure-and-Usage

For all official project links and systems of record, see:  
https://github.com/WRDLNKDN/WebDev/wiki/Resources

---

## TL;DR

- Google Drive is the source of truth for all working files  
- Files remain in Drive until they are reviewed and approved  
- “Final” does **not** mean GitHub  
- Only files explicitly placed in `Marketing/GitHub-Ready/` are copied to GitHub  
- GitHub is a downstream snapshot, not a working directory  

---

## Lifecycle Stages (Google Drive Only)

### Draft

- Work in progress  
- Iteration expected  
- Informal naming allowed  

### Review

- Ready for feedback  
- May return to Draft  

### Final

- Approved and stable  
- Remains in Google Drive  
- Does not imply publication to GitHub  

---

## GitHub Intent Gate

GitHub is a **publication surface**, not a working environment.

Only files that meet **all** of the following criteria may be copied to GitHub:

- Marked Final and approved in Google Drive  
- Required by a GitHub repository  
- Explicitly placed in the following Drive directory:

Marketing/  
└── GitHub-Ready/

Primary repository:  
https://github.com/WRDLNKDN/WebDev

Files copied to GitHub must be traceable back to an approved Drive source.

---

## What Never Goes to GitHub

- Canva source files  
- Draft or Review assets  
- Campaign-specific one-offs  
- Experimental designs  
- Working diagrams  

GitHub should never be used as a substitute for Drive.

---

## Communication and Access Notes

Some collaboration links, including **Discord invite links**, are time-limited
and may expire.

If you need access to the WRDLNKDN Discord and an invite link is unavailable or
no longer valid, request an invite by emailing:

**wrdlnkdn@gmail.com**

Access is granted manually to ensure continuity and prevent broken links.

---

## Guiding Rule

Google Drive is where work happens.

GitHub is where approved outputs are published.

If a file cannot be traced back to an approved source in Drive, it does not
belong in GitHub.

---

## Questions and Exceptions

If a file does not clearly fit this lifecycle:

- Ask in Discord (if you already have access)  
- Or open a GitHub issue  

Consistency beats cleverness.

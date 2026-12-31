---
title: "Check file properties Windows"
---

# Check file properties Windows

*Disclosure: written by the Health World Web editorial team, who publish [healthworldweb.com](https://www.healthworldweb.com/) and the sister site healthysupplements.us. This page has no affiliate links. General information, not legal or financial advice.*

Windows hides a lot of useful information behind one right-click. Knowing where to look tells you the size, the type, who made the file, and when it was really last changed.

**The quick look:** right-click the file, Properties. The General tab gives you the file type, its size, and three dates - created, modified, accessed. The size here is the size on disk; the two differ for many small files.

**The interesting tab is Details.** Depending on the file type it carries: dimensions for an image, duration and bitrate for a video, page count for a PDF, the author and company for an Office document, and the camera and sometimes GPS for a photo. If a field is blank, the file simply does not carry it.

**Read the three dates properly:**

- Created - when the file appeared on this disk. Copying a file gives it a new created date.
- Modified - when its contents last changed. This is the one that tells you which version is newest.
- Accessed - unreliable. Windows often does not update it, so do not trust it.

**For a folder**, Properties shows the size and file count of everything inside, which is slower but useful. The Details tab can be customised to show the folder's own picture and description.

**In PowerShell, for a list rather than one file:**

- Get-ChildItem with Select-Object Name, Length, LastWriteTime gives a sortable table.
- Get-ItemProperty on one file prints every property, including the ones the dialog hides.

**Two things worth checking before you send a file:** whether the author field names someone it should not, and whether a photo carries location data. Both are in Details, and both are removable by exporting a fresh copy.

Related: [start here](https://healthworldweb-editorial.github.io/start-here.html) for how these guides are written.

---
title: "How to check file permissions on a folder"
---

# How to check file permissions on a folder

*Disclosure: written by the Health World Web editorial team, who publish [healthworldweb.com](https://www.healthworldweb.com/) and the sister site healthysupplements.us. This page has no affiliate links. General information, not legal or financial advice.*

Permissions answer one question: who is allowed to read, change, or run this. Getting them wrong is how a private folder ends up readable by everyone on the machine, or how a script fails because its own file is not executable.

**On a Mac or Linux**, open Terminal in the folder's parent and run:

- `ls -l` - the ten-character column on the left is the permission string.
- `ls -ld foldername` - the permissions on the folder itself, not its contents.

Read the string in four parts: the first character is `d` for a folder or `-` for a file. Then three groups of three: the owner, the group, everyone else. In each group `r` is read, `w` is write, `x` is execute (for a folder, execute means "can enter it"). `rwxr-x---` means the owner can do everything, the group can read and enter, everyone else gets nothing.

`stat -c "%A %U %G %n" foldername` prints the same thing in words on Linux. On a Mac use `stat -f "%Sp %Su %Sg %N" foldername`.

**On Windows**, right-click the folder, Properties, Security tab. The list shows each user or group and the boxes that are ticked. "Advanced" shows whether permissions are inherited from the parent folder, which is usually why a folder you secured still lets someone in. In PowerShell, `Get-Acl .\foldername | Format-List` prints the same rules as text.

**The two checks worth doing before you share anything:**

1. Is the folder readable by "everyone" or "Users"? If yes and it holds private files, remove that entry.
2. Do the files inside inherit the folder's rules? A folder can be locked while a file inside stays open. Check one file with `ls -l filename`.

Changing permissions is reversible and takes seconds; assume a wrong permission has already been used. If a private folder was world-readable for a while, treat the contents as seen and change what is inside, not only the permission.

Related: [start here](https://healthworldweb-editorial.github.io/start-here.html) for how these guides are written.

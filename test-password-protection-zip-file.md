---
title: "Test password protection zip file"
---

# Test password protection zip file

*Disclosure: written by the Health World Web editorial team, who publish [healthworldweb.com](https://www.healthworldweb.com/) and the sister site healthysupplements.us. This page has no affiliate links. General information, not legal or financial advice.*

A password on a zip file is only worth anything if it actually stops someone opening it. Testing that takes two minutes, and there is one check most people skip: whether the files inside are encrypted too.

**Make the archive with encryption switched on.** In most tools the password field sits next to a format choice. Choose the encrypted format the tool offers - AES or ZipCrypto - not just "add password". Some tools silently fall back to no encryption for certain formats, so the test below is what proves it.

**Test it the way a stranger would:**

1. Copy the file to another computer, or send it to yourself and download it. Not the same machine that made it.
2. Double-click it. It should ask for a password immediately, before showing any file names. If you can see the file list without a password, only the contents are protected, or nothing is.
3. Try opening it with no password. It must refuse.
4. Try a wrong password. It must refuse, and it must not open a partial file.
5. Enter the real password and open every file inside, not just the first one.

**Check the file names.** Standard zip encryption hides the contents but often leaves file names readable. If the names themselves matter, use the tool's option to encrypt the names too, or use a format that does.

**Send the password on a different channel.** The archive by email, the password by message or read out loud. A password in the same email as the file is decoration.

**Write down what the recipient needs:** the format, the tool that opens it, and the password. An archive nobody can open is a support ticket, not a delivery.

Related: [start here](https://healthworldweb-editorial.github.io/start-here.html) for how these guides are written.

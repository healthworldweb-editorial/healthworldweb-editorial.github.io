---
title: "Test form submission landing page"
---

# Test form submission landing page

*Disclosure: written by the Health World Web editorial team, who publish [healthworldweb.com](https://www.healthworldweb.com/) and the sister site healthysupplements.us. This page has no affiliate links. General information, not legal or financial advice.*

A form that looks fine and silently drops submissions is the most expensive bug a landing page can have. Nobody complains, because nobody knows they were lost. Test the whole path, not just the button.

**Test with an address you actually own.** Send a real submission to a real inbox and wait for it. "It showed a thank-you message" proves the button works, not that the data arrived.

**Check the four places a submission can die:**

1. **The form itself** - required fields that are not required, a field with the wrong type (a phone field that rejects spaces), or a dropdown with no default.
2. **The network call** - open the browser's developer tools, Network tab, submit, and look at the request. A 200 with an error message inside the response is a failure wearing a success code.
3. **The destination** - the email inbox, the spreadsheet, or the CRM. Check the row exists and the columns line up.
4. **The reply** - the confirmation the person sees, and whether it says what happens next.

**Test the ugly cases:** an empty submit, a very long name, an email with a plus sign, a phone number with a country code, double-clicking submit, and submitting with JavaScript blocked. Each of those is a real visitor.

**Watch for the silent killers:** a spam filter eating submissions, a form that only works when logged in, and a thank-you page that loads but sends nothing.

**Repeat the test after every change** to the page, the form provider, or the email setup. Most breakage happens after a change that "should not affect it".

Related: [start here](https://healthworldweb-editorial.github.io/start-here.html) for how these guides are written.

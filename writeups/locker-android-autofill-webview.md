<!-- DRAFT FOR VENDOR REVIEW — Locker approved publishing on 22 Dec 2026, provided detail stays at report level and this draft is shared in WhiteHub report #5180 before publishing. Do not publish until shared. -->

# How a WebView domain could trick Locker's Android autofill into filling vault credentials into a hostile app

## Summary
Locker for Android's autofill trusted a web domain supplied through an embedded WebView. A hostile host app could present a trusted domain inside its WebView while its own native fields received the fill, so vault credentials matched for that website could land in fields controlled by the host app instead of a real browser.

## Impact
A user who installed a malicious app and accepted an autofill prompt could disclose credentials for a legitimate website to that app, without the website itself being involved.

## Fix (Locker for Android v2.26, per vendor)
Autofill now identifies the requesting app from system-provided data and trusts a web domain only when the request comes from a known browser. Other apps are matched by package name only, and web fields and native fields are no longer filled together.

## Verification
I reviewed the v2.26 source and could not reproduce the original scenario: the web domain is only trusted for allowlisted browser packages, non-browser apps are matched by androidapp://package, and web/native fields are partitioned so a web-matched credential no longer fills native fields. I confirmed the fix to the vendor through WhiteHub on 18 December 2026.

## Hardening note shared with the vendor
PINNED_CERT_SHA256 is currently empty, so browsers are trusted by package name only. Pinning signing certificates would close the remaining package-impersonation gap for allowlisted browsers that are not installed. The vendor agreed on 21 Dec 2026, treating it as a hardening item, and plans to pin browser signing certificates in a later release.

## Timeline
- Report submitted via WhiteHub: 14 December 2026
- Vendor fix released in v2.26, retest requested: 18 Dec 2026
- Fix confirmed by reporter: 18 Dec 2026
- Severity: Medium; report closed as Resolved: 21 Dec 2026
- Reward: 2 points (program terms: Medium is points-only)
- Disclosure approved by vendor, draft to be shared before publishing: 22 Dec 2026

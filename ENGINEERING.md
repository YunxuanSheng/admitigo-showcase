# Design note: keep applicants in control

## The problem

An application assistant can match a saved profile value to the wrong field, or propose a value that needs checking. A mistaken name, date, or essay entry can matter even when the interface looks convenient.

## The product decision

Admitigo presents a scan → review → selected fill workflow. Matching is a suggestion; the applicant decides which values to place on the page. Final submission stays with the applicant.

This creates an extra review step, but makes uncertainty visible before information reaches the application form. The extension and reusable-profile workspace serve different stages: immediate assistance on the current page, and longer-term organization of application details.

## My contribution

As the product's founder and full-stack developer, I work across the browser extension, connected application workflows, and interface design. This note explains the design rationale; it does not claim that every form or website behaves identically.

## Evidence and verification scope

The [published extension](https://chromewebstore.google.com/detail/admitigo-application-assi/dpbgghbehofagmncaclgaboebdcogioj) and [public-page walkthrough](DEMO.md) document the scan/review/fill interaction. The walkthrough uses the website's illustrative preview; it is not an end-to-end compatibility test.

The next useful verification is a reproducible demonstration on a fictional application form: inspect suggested values, reject an incorrect match, fill selected fields, and confirm that submission remains manual. No new automated extension testing was performed for this documentation update.

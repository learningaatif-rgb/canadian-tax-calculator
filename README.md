# Canadian Tax Calculator 🇨🇦

**Live at [refundready.ca](https://refundready.ca/)**

A privacy-first Canadian income tax calculator. **All calculations run in your browser — the numbers you type are never sent anywhere or stored by the page.** No sign-up, no tracking, nothing saved. It even works offline / in airplane mode once loaded.

**Open source: verify the privacy claim yourself.** No trackers, no analytics, calculations run in your browser. Read the code.

## Features
- All 13 provinces & territories, 2026 tax brackets (Quebec QPP/QPIP included)
- Take-home pay: annual / monthly / biweekly / weekly
- Federal + provincial tax, CPP/QPP, EI/QPIP, average & marginal rates
- **Smart recommendations with exact dollar amounts:**
  - FHSA top-up to the $8,000 max → tax saved
  - RRSP amount to drop into a lower bracket
  - Contribution to unlock/max the Canada Groceries and Essentials Benefit
  - Canada Child Benefit boost for parents
  - TFSA vs RRSP guidance at low marginal rates
- **Expected total refund / money back** summary with breakdown (estimate — actual refund depends on tax withheld)
- **Credits & benefits ledger:** 24 federal programs (Groceries & Essentials Benefit, CCB, Workers Benefit, Disability Tax Credit + Canada Disability Benefit, spouse/dependant/caregiver amounts, and more) plus a per-province/territory list for all 13 — eligible/maybe shown first, not-eligible/ended tucked into a collapsed banner; ended programs (e.g. the federal carbon rebate, ended April 2025) are labelled as ended, never counted
- Numbers validated against published 2026 methodology (36+ scenarios); methodology section separates verified amounts from labelled estimates
- English / Français toggle
- Content-Security-Policy blocks all network connections from the page

## Privacy
Open your browser's Network tab while using it: after the page itself loads, it makes no requests. The numbers you type never touch a server. Like any website, the host sees your normal visit (IP address, page requested), your browser may keep history or restore form values, and outbound links (for example Buy Me a Coffee) see a normal visit if you tap them.

## Support
Free, with no ads. An optional Buy Me a Coffee link (top and bottom of the
page) is a plain outbound link only — no widget, script or iframe — so the
privacy guarantee above still holds.

## Disclaimer
Estimates only, not tax advice. Verify with CRA / Revenu Québec or a tax professional.

## SEO / discovery files
`robots.txt`, `sitemap.xml`, `llms.txt` and `og-image.jpg` sit beside
`index.html`; canonical URL is https://refundready.ca/. No analytics or
trackers are used for SEO — see `seo-report.md`.

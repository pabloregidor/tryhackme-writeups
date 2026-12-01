# Room: Phishing Emails in Action (2026-12-01)

## Objective

- Identify sophisticated credential harvesting attempts, analyzing the red flags of phishing emails, link manipulation and tracking.

## Key concepts

- Seven real samples: order cancellation (PayPal), package tracking, shared document, billing hold (Netflix), purchase receipt and DHL shipment. All of them create a sense of urgency to move the victim before they think.
- Header analysis: the From shows a trusted brand but the real sending domain is another one (spoofing); Reply-To, Return-Path and the Received chain say who actually sent it. The display name proves nothing.
- Link manipulation: shortened URLs hide the destination. The button in the HTML goes through a redirect chain that ends in a credential harvesting page — it looks like a login, but it doesn't authenticate anything, it only collects what you type.
- Tracking pixels: a 1x1 invisible image in the body that fires a request to the attacker's server when the email is opened, confirming the account is alive.
- Attachments are the other way in: a PDF with an embedded link, a `.dot` Word template in a "receipt" and an `.xlsx` that downloads an `.exe`. Being BCCed points to a mass campaign, and poor grammar, atypical phone numbers and conflicting geographical markers are the rest of the red flags.

## Tools / commands used

- Raw message source (view source / Thunderbird) to read the headers and the HTML of the body.
- WhereGoes to expand a shortened URL and see the whole redirect chain without visiting it.
- Defang every IoC before writing it down: `hxxp[://]domain[.]tld`.

## What was hard

- There wasn't much to get stuck on: the samples are guided, the real work is reading the header line by line.

## MITRE ATT&CK mapping (if any)

- T1566.001 / T1566.002 (phishing by attachment and by link), T1204.002 (user opens the attachment).

## What I concluded / Assumption I got wrong / What I still don't understand
- There are a lot of techniques within phishing that make it a real danger to non-technical users.
- I thought that tracking pixels were only a marketing thing without much importance.
- What an attacker does with the harvested information: I get the theft, not yet how that data is reused or sold.

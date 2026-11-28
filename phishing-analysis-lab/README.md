# Phishing Email Analysis Lab

## Goal

Investigate real phishing and spam emails from my own inbox the way a SOC (Security Operations Center) analyst would: read the raw headers, safely trace where the links lead, pull out IOCs (indicators of compromise), and decide whether each email is malicious.

## Emails Analyzed

| Email | Lure | Pretends to Be | Verdict |
|---|---|---|---|
| Email 1 | "You have won a Walmart E-Bike" | Walmart | Malicious (phishing / fake prize) |
| Email 2 | "100 Free Spins, Instant Access" | Online casino | Malicious (spam / gambling lure) |

- **Source:** my own Gmail spam folder
- **Safety:** no links clicked, no attachments opened, all link scans set to **Private**
- **Defanged:** all links, domains and IPs (Internet Protocol addresses) are written as `hxxp` and `[.]` so they can't be clicked by accident
- **Screenshots:** `email1-body.png` and `email2-body.png` in this folder

## Tools Used

Gmail "Show original", urlscan.io, CyberChef, Notepad

## Steps Taken

### 1. Picked emails from the spam folder

Chose two emails with different lures (a fake brand prize and a casino offer) and screenshotted each one with my email address blacked out.

### 2. Recorded what the email looked like

Wrote down the subject, the display name, the real sender address and visible red flags like urgency, misspellings and too-good-to-be-true offers.

### 3. Read the raw headers

Opened **⋮ → Show original** in Gmail to check:

- **SPF (Sender Policy Framework):** is the sending server allowed to send for that domain?
- **DKIM (DomainKeys Identified Mail):** was the email digitally signed, and by which domain?
- **DMARC (Domain-based Message Authentication, Reporting and Conformance):** does the From address line up with what SPF and DKIM approved?
- **Return-Path, Received lines and Message-ID:** where the email really came from

### 4. Copied the links safely

Used **right-click → Copy link address** instead of clicking. For Email 2, the body was **Base64-encoded** to hide the links, which can be decoded with CyberChef's **From Base64** recipe.

### 5. Traced the redirect chain

Scanned each link privately on **urlscan.io** and used the **Redirects** tab to follow every hop to the final landing page.

### 6. Compared the two emails

Looked for shared details in the headers and links to see if both emails came from the same source.

## Findings

### Email 1 – Fake Walmart E-Bike Prize

| Field | Finding |
|---|---|
| Display name | `-W-almart-` (misspelled on purpose) |
| Real sender | `dekfahl@3535258.google.zenvirothrive[.]biz` |
| Return-Path | `o8vznbf6krzn1c@google.zenvirothrive[.]biz` |
| SPF | PASS (for the scammer's own domain) |
| DKIM | PASS (signed by `zenvirothrive[.]biz`, **not** walmart.com) |
| DMARC | FAIL |
| Sending IPs | `72.18.82[.]103`, `216.244.76[.]116` |

**Redirect chain:**

1. `hxxps://storage.googleapis[.]com/bobalomaniaz/bazonamolapa[.]html` (redirector hosted on Google Cloud Storage)
2. `karlona[.]com/rd/...` (HTTP 307 → 307 → 301)
3. `goohoa[.]com/...?sub1=8&sub2=234-22715&sub3=4-3535258-105578` (final landing page)

**Takeaway:** SPF and DKIM passing does **not** make an email safe. The scammer owns `zenvirothrive.biz`, so the checks pass for their own domain. The word "google" in front of it is a trick; reading the domain right to left shows the real domain.

### Email 2 – "100 Free Spins" Gambling Lure

| Field | Finding |
|---|---|
| Display name | `100_Free_Spins` |
| Real sender | `fhbxnfw@urdkutlw.pnvgmxgsb[.]us` |
| Sent via | `barrdimo5.rapidcom.zunexspark.my[.]id` |
| SPF | PASS (for the "via" domain, not the From domain) |
| DKIM | FAIL (no public key published) |
| DMARC | FAIL |
| Sending IPs | `173.242.48[.]17`, `216.244.76[.]116` |

**Redirect chain:**

1. `hxxps://storage.googleapis[.]com/bobalomaniaz/bazonamolapa[.]html` (**same** redirector as Email 1)
2. `karlona[.]com/rd/...` (**same** as Email 1)
3. `fordanisegravity[.]com/?...&s3=4-3535258-103064` (affiliate tracking)
4. `rbeb.ytrack11[.]com` (click tracker)
5. `google[.]com` (harmless page)

**Takeaway:** The same link led somewhere different than in Email 1. This is a TDS (Traffic Distribution System), which picks where to send each visitor. Ending on Google is called **cloaking**: hiding the real scam page from scanners and researchers.

## Campaign Correlation

Two different lures, but **the same operation is behind both emails**:

| Clue | Email 1 | Email 2 |
|---|---|---|
| ID `3535258` | ✅ | ✅ |
| Relay IP `216.244.76[.]116` | ✅ | ✅ |
| Reverse DNS (Domain Name System) `bottlegame.uol.com[.]br` | ✅ | ✅ |
| Fake To address `me@aol[.]com` | ✅ | ✅ |
| "Trusted Sender" header | ✅ | ✅ |
| Google Cloud Storage redirector | ✅ | ✅ |
| `karlona[.]com` redirect | ✅ | ✅ |

The ID `3535258` shows up in the sender address, Message-ID and links of both emails, so it's most likely my ID on the scammer's mailing list.

## IOCs (Indicators of Compromise)

| Type | Indicator |
|---|---|
| Domain | `zenvirothrive[.]biz` |
| Domain | `urdkutlw.pnvgmxgsb[.]us` |
| Domain | `zunexspark.my[.]id` |
| Domain | `ooalma0160[.]site` |
| Domain | `karlona[.]com` |
| Domain | `goohoa[.]com` |
| Domain | `fordanisegravity[.]com` |
| Domain | `ytrack11[.]com` |
| URL | `hxxps://storage.googleapis[.]com/bobalomaniaz/bazonamolapa[.]html` |
| IP | `72.18.82[.]103` |
| IP | `173.242.48[.]17` |
| IP | `216.244.76[.]116` |

## MITRE ATT&CK Mapping

MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge) is a public list of attacker techniques.

| Technique | ID | Where It Showed Up |
|---|---|---|
| Phishing: Spearphishing Link | T1566.002 | Both emails used links to lure the reader |
| Obfuscated Files or Information | T1027 | Email 2's body was Base64-encoded |

## Recommended Actions

- Block every domain, URL and IP in the IOC table
- Report the Google Cloud Storage link to Google for takedown
- Report both emails as phishing in Gmail
- Warn users about fake prize and "free spins" emails

## What I Learned

- SPF and DKIM only prove an email came from the domain it claims. What matters is **which** domain passed.
- Scammers hide behind trusted services like Google Cloud Storage so their links get past filters.
- Redirect chains let scammers swap out blocked domains and show scanners a harmless page.
- Comparing headers across emails can link different-looking scams to one operation, so the whole campaign can be blocked at once.

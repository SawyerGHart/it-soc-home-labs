Phishing Email Analysis Lab
Objective

Analyze real phishing and spam emails from my own inbox to identify indicators of compromise (IOCs), trace where the links really lead, and decide whether each email is malicious. This is the same triage process a Security Operations Center (SOC) analyst follows when a user reports a suspicious email.

Tools Used
Tool	Purpose
Gmail "Show original"	View raw email headers and authentication results
urlscan.io	Safely visit links in a sandbox and record the redirect chain
CyberChef	Decode Base64-encoded email bodies
Notepad	Record findings during the investigation
Safety Precautions
No links were clicked and no attachments were opened. Links were copied with right-click → Copy link address or taken from the raw source.
Tracking codes after the # in each link were removed before sharing, because they identify the recipient.
All scans were set to Private so the results are not public.
All links, domains and IP addresses below are defanged (http → hxxp, . → [.]) so they can't be clicked by accident.
My personal email address is blacked out in every screenshot.
Methodology
Picked phishing/spam emails from the Gmail spam folder.
Recorded the display name, real sender address, subject and visible red flags.
Opened the raw headers to review SPF (Sender Policy Framework), DKIM (DomainKeys Identified Mail), DMARC (Domain-based Message Authentication, Reporting and Conformance), the Return-Path and the Received lines.
Copied each link without clicking it and scanned it privately on urlscan.io.
Followed the full redirect chain to the final landing page.
Compared the two emails to see if they came from the same source (campaign correlation).
Gave a verdict and recommended actions for each email.
Email 1 – Fake Walmart E-Bike Prize

Email 1 body

Header Analysis
Field	Finding
Subject	🎉Big Congratulations! You have won a Walmart E-Bike 🎁✔ ___05052
Display name	-W-almart- (misspelled on purpose to get past filters)
Actual sender	dekfahl@3535258.google.zenvirothrive[.]biz
Return-Path	o8vznbf6krzn1c@google.zenvirothrive[.]biz
To	me@aol[.]com (fake – real recipients hidden, bulk mail)
SPF	PASS – but only for the attacker's own domain
DKIM	PASS – signed by azoajqsq.google.zenvirothrive[.]biz, not walmart.com
DMARC	FAIL
Sending IPs	72.18.82[.]103 (reverse DNS: bottlegame.uol.com[.]br), 216.244.76[.]116 (efianalytics[.]com)

Email 1 headers

Key point: SPF and DKIM passing does not make an email safe. The scammer owns zenvirothrive.biz, so the checks pass for their own domain. Nothing was signed by Walmart. The word "google" at the front of the domain is a trick; reading the domain right to left shows the real domain is zenvirothrive.biz.

Link and Redirect Analysis

The "Claim Reward Now" button pointed to a page hosted on Google Cloud Storage, a legitimate service that scammers abuse because filters trust Google links.

Redirect chain:

hxxps://storage.googleapis[.]com/bobalomaniaz/bazonamolapa[.]html – tiny redirector page (1 kB) that reads the tracking code after the #
karlona[.]com/rd/... – bounced 3 times (HTTP 307 → 307 → 301) to shake off scanners
goohoa[.]com/...?sub1=8&sub2=234-22715&sub3=4-3535258-105578 – final landing page

The sub1, sub2 and sub3 values are affiliate tracking parameters. The ID 3535258 appears in the sender address, the link and the final URL, so the scammer would know exactly which email address clicked.

Email 1 redirects

Red Flags
Misspelled brand name in the display name
Sender domain has nothing to do with Walmart
Fake "To" address and bulk mail header
Prize lure with urgency ("Hurry up! Your Reward is Ready")
Random gibberish sender addresses and Message-ID
Server hostname doesn't match the sending domain
Abuse of Google Cloud Storage to hide the real destination
Verdict: Malicious (phishing / fake prize scam)
Email 2 – Gambling "100 Free Spins" Lure

Email 2 body

Header Analysis
Field	Finding
Subject	100 Free Spins, Instant Access #8247
Display name	100_Free_Spins
Actual sender	fhbxnfw@urdkutlw.pnvgmxgsb[.]us
Sent via / Return-Path	8fkev6yynt4t8z@barrdimo5.rapidcom.zunexspark.my[.]id
To	me@aol[.]com (same fake address as Email 1)
SPF	PASS – but for zunexspark.my.id, not the From domain
DKIM	FAIL – permerror, no public key published for urdkutlw.pnvgmxgsb[.]us
DMARC	FAIL
Sending IPs	173.242.48[.]17 (reverse DNS: bottlegame.uol.com[.]br), 216.244.76[.]116 (efianalytics[.]com)
Delivery delay	About 26 hours

Email 2 headers

Key point: The email body was Base64-encoded, so the links couldn't be read in the raw source. Scammers do this so simple filters can't scan the content. The encoded body can be decoded with CyberChef's From Base64 recipe.

Link and Redirect Analysis

The "Claim 100 Free Spins" button used the exact same Google Cloud Storage link as Email 1. Only the tracking code was different, and it contained 3535258 again.

Redirect chain:

hxxps://storage.googleapis[.]com/bobalomaniaz/bazonamolapa[.]html – same redirector as Email 1
karlona[.]com/rd/... – same middle domain as Email 1 (HTTP 307 → 307 → 301)
fordanisegravity[.]com/?...&s3=4-3535258-103064 – affiliate tracking, ID 3535258 again (HTTP 302)
rbeb.ytrack11[.]com/?s1=... – click-tracking server (HTTP 301)
google[.]com – harmless final page

The chain ended at Google this time, while Email 1's chain ended at goohoa.com. This shows the operation uses a Traffic Distribution System (TDS): one starting link sends visitors to different places. Sending a scanner to a harmless page is called cloaking; the scan ran from Poland, so the system likely decided the visitor was a bot or in the wrong country.

Email 2 redirects

Red Flags
Random gibberish sender address
Sent "via" a different domain than the From address
DKIM and DMARC both failed
Same fake "To" address and "Trusted Sender" header as Email 1
Random number in the subject to dodge spam filters
Too-good-to-be-true offer ("No Deposit Required")
Asks the user to enter their email address
Body Base64-encoded to hide links
Verdict: Malicious (spam / gambling lure from the same operation as Email 1)
Campaign Correlation

The two emails use different lures (a Walmart prize and an online casino), but the evidence shows the same spam operation is behind both.

Clue	Email 1	Email 2
ID 3535258	In sender address and link	In Message-ID, unsubscribe link and link
Relay server	efianalytics[.]com, 216.244.76[.]116	Same
Reverse DNS hostname	bottlegame.uol.com[.]br	Same (different IP)
Fake "To" address	me@aol[.]com	Same
"Trusted Sender" header	Yes	Same
Original Message-ID	<-@evida[.]net>	Same
Unsubscribe pattern	/LEAVE=To3535258-4	Same
Google Cloud Storage link	bobalomaniaz/bazonamolapa[.]html	Same
Redirect domain	karlona[.]com	Same

3535258 is most likely my ID on the scammer's mailing list, since it shows up in both emails.

Indicators of Compromise (IOCs)
Type	Indicator	Seen In
Domain	zenvirothrive[.]biz	Email 1
Domain	urdkutlw.pnvgmxgsb[.]us	Email 2
Domain	zunexspark.my[.]id	Email 2
Domain	ooalma0160[.]site	Email 2
Domain	karlona[.]com	Both
Domain	goohoa[.]com	Email 1
Domain	fordanisegravity[.]com	Email 2
Domain	ytrack11[.]com	Email 2
URL	hxxps://storage.googleapis[.]com/bobalomaniaz/bazonamolapa[.]html	Both
IP	72.18.82[.]103	Email 1
IP	173.242.48[.]17	Email 2
IP	216.244.76[.]116	Both
MITRE ATT&CK Mapping

MITRE ATT&CK (Adversarial Tactics, Techniques, and Common Knowledge) is a public list of attacker techniques that analysts use to label what they find.

Technique	ID	How it applies
Phishing: Spearphishing Link	T1566.002	Emails used links to lure the recipient
Obfuscated Files or Information	T1027	Email 2's body was Base64-encoded to hide links
Recommended Actions
Block all domains and IPs in the IOC table at the email gateway and web proxy
Report the Google Cloud Storage link to Google for takedown
Report both emails as phishing/spam in Gmail
Warn users about fake prize and "free spins" emails, especially ones that look like they come from well-known brands
Teach users that a "PASS" on SPF or DKIM doesn't mean an email is safe
What I Learned
SPF and DKIM only prove an email came from the domain it says it did. They don't prove that domain is trustworthy. What matters is which domain passed.
Scammers hide behind trusted services like Google Cloud Storage and Cloudflare so their links get past filters.
Links pass through several redirect domains so the scammer can swap out any blocked domain, and they can show scanners a harmless page (cloaking).
Comparing headers across emails can link different-looking scams to the same operation, which helps block the whole campaign instead of just one email.

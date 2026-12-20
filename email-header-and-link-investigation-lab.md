# Email Header and Link Investigation Lab

## Goal
Investigate a suspicious email by reading its header, then check a link safely in a sandbox, and write a verdict with the reasons.

## Tools
- A made-up email header, read by hand
- URLScan (online sandbox for scanning links)

## Safety
- The email header is made up. The domains end in `.example`, which is reserved for examples, and the IP is from a reserved documentation range (203.0.113.0/24). None of it belongs to a real person or company.
- I never clicked or opened any link from the email. Links are checked in a sandbox, so the sandbox opens the page and not my computer.
- For the link check I scanned only a harmless public example site. Public scans on that tool are visible to everyone, so private links should never be scanned there.

## Key terms
- **SPF:** checks whether the sending server is allowed to send for the domain.
- **DKIM:** checks that the message's digital signature is intact.
- **DMARC:** the domain owner's rule for what to do when SPF or DKIM fails.
- **From vs Return-Path:** From is the name shown to the reader. Return-Path is where the message really came from.

## The made-up header
```
Received: from mail.secure-alerts.example (203.0.113.88) by mx.example.net; Thu, 17 Dec 2026 03:12:44 +0000
Authentication-Results: mx.example.net; spf=fail smtp.mailfrom=secure-alerts.example; dkim=fail header.d=examplebank.example; dmarc=fail header.from=examplebank.example
From: "Example Bank Security" <alerts@examplebank.example>
Return-Path: <bounce@secure-alerts.example>
Subject: Urgent: Verify your account within 24 hours
```

## Steps

### 1. Read the authentication results
- **Did:** Read the `Authentication-Results` line.
- **Saw:** SPF, DKIM, and DMARC all failed.
- **Meaning:** The sending server was not allowed to send for the bank's domain, the signature check failed, and the domain owner's checks failed too. One failure is a clue. Three failures together is a loud warning.

### 2. Compare From and Return-Path
- **Did:** Compared the domain in the From line with the domain in the Return-Path line.
- **Saw:** From uses `examplebank.example`, but Return-Path uses `secure-alerts.example`.
- **Meaning:** The name shown to the reader does not match the real sender. This suggests a fake sender.

### 3. Check the message for pressure
- **Did:** Read the subject line.
- **Saw:** "Urgent: Verify your account within 24 hours."
- **Meaning:** Urgency is a common phishing trick to make people act before thinking. It is a clue, not proof by itself.

### 4. Write the verdict
- **Verdict:** Phishing.
- **Reasons:** All three authentication checks failed, the From and Return-Path domains do not match, and the subject pushes urgency.
- **Action:** Do not click any link, delete the email, report it, and block the sender domain.

### 5. Scan a link in a sandbox
- **Did:** Submitted a harmless example site to a link-scanning sandbox as a practice scan.
- **Saw:** The tool's verdict and the Google Safe Browsing result were both "No classification." The page contacted only 1 IP and 1 domain, made 2 requests, and redirected from http to https. The domain is 12 years old, ranks high in popularity, and the page is a plain page with no login form.
- **Meaning:** "No classification" means nobody has flagged the page. It is not a safety guarantee, so I read the other clues too. A safe page usually has few connections, an old domain, and a plain page. A phishing page is often the opposite: many connections, a brand-new domain, and a fake login box. The redirect from http to https was normal.
- **Verdict:** Clean.

## MITRE ATT&CK mapping
| Technique | ID | Where I saw it |
|---|---|---|
| Phishing | T1566 | Fake bank email with urgent subject |
| Spoofing the sender (From does not match Return-Path) | T1566 | From uses the bank domain, Return-Path uses another domain |

## False positive notes
An email can fail SPF, DKIM or DMARC and still be harmless. Examples are a newsletter sent through a marketing service, or a company that forgot to set up its email records. What made this one phishing was the combination: three failures, mismatched sender domains, and an urgent request to verify an account. One clue alone is not enough for a verdict.

## What I learned
- Read the authentication results first, then compare From and Return-Path.
- Never click a suspicious link. Scan it in a sandbox instead.
- A verdict needs a reason, and the reason needs evidence.
- "No classification" is not the same as "safe."

## What confused me
- At first I thought "no classification" meant a link was proven safe. It only means nobody has flagged it.

## Next
Investigate a suspicious program on a computer: its processes, its network connections, and how it tries to stay on the system.

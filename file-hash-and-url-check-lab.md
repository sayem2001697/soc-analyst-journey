# File Hash and URL Reputation Check Lab

## Goal
Learn how to check whether a file or a link is suspicious **without opening it**, using file hashes and a reputation service.

## Tools
- Terminal (`shasum`)
- VirusTotal (hash search and URL search)

## Safety
- I only hashed small text files I created myself.
- I searched only the **hash** (a fingerprint), never uploaded a file.
- I used the harmless EICAR test file hash and the safe example site `example.com`.
- No private data is shown here.

## Steps

### 1. Create two files that differ by one letter
- **Did:** Made `test.txt` containing `hello` and `test2.txt` containing `Hello`.
- **Saw:** Two files that look almost the same.
- **Meaning:** I need a way to prove whether two files are identical.

### 2. Make a SHA-256 hash of each file
```bash
shasum -a 256 test.txt
shasum -a 256 test2.txt
```
- **Saw:** Two completely different hashes (`5891b5b5...` and `66a045b4...`).
- **Meaning:** A hash is a file's fingerprint. Changing **one letter** changes the whole hash, so analysts can identify an exact file.

### 3. Search a known hash on VirusTotal
- **Did:** Searched the hash of the EICAR test file on VirusTotal.
- **Saw:** 65 of 67 security engines flagged it, with names like "EICAR Test-NOT Virus".
- **Meaning:** EICAR is a harmless file made so antivirus tools can be tested. A high score is a **clue, not a verdict**. I still check the file name and context.

### 4. Check a URL without visiting it
- **Did:** Searched `example.com` in the URL tab.
- **Saw:** 0 of 93 vendors flagged it, and it was described as a legitimate site.
- **Meaning:** A clean score is not always safe. A new domain or a lookalike name (such as `paypa1.com`) is still suspicious, so I also check domain age and context.

## What I learned
- A hash is a file's fingerprint, and searching it keeps the file private.
- A VirusTotal score is a clue. Score, domain age and context decide the verdict.
- An Indicator of Compromise (IOC) can be a file hash, an IP or a domain.
- Phishing links can use lookalike domains (typosquatting).

## What confused me
- I mistyped the VirusTotal address once and got a "site can't be reached" error. That showed how easy it is to land on a wrong or fake lookalike domain, so I now read addresses letter by letter.

## Next
- Look up more file hashes and compare results from different engines.
- Practice reading email headers (From, Return-Path, SPF, DKIM, DMARC).

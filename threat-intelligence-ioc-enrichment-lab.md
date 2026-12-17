# Threat Intelligence and IOC Enrichment Lab

## Goal
Look up an IP address, a domain, and a file hash with free threat intelligence tools, then record the results in an IOC table with a verdict and a reason for each.

## Tools
- AbuseIPDB (IP reputation)
- VirusTotal (domain and file hash lookup)
- A simple table for recording results

## Safety
- I only looked up public, well-known indicators: a Google public DNS address, a Google domain, and the hash of the EICAR test file.
- The EICAR file is a harmless test string made to trigger antivirus software. I searched its hash only and never downloaded or opened the file.
- No private data, personal data, or real incident data was used.

## Key terms
- **IOC (Indicator of Compromise):** a clue left behind, such as an IP, a domain, or a file hash.
- **TTP (Tactics, Techniques, Procedures):** the attacker's habits and way of working.
- **Pyramid of Pain:** from bottom to top: hash values, IP addresses, domain names, network and host artifacts, tools, TTPs. The higher the clue, the more it hurts the attacker when defenders catch it.

## Steps

### 1. Look up an IP address
- **Did:** Searched 8.8.8.8 in AbuseIPDB.
- **Saw:** A "whitelisted IP" banner naming it as Google Public DNS, an abuse score of 0%, and 599 reports from 183 reporters.
- **Meaning:** The number of reports alone does not mean an IP is bad. I read the banner first and the numbers second. This IP is a trusted service, so it should not be blocked.

### 2. Look up a domain
- **Did:** Searched google.com in VirusTotal.
- **Saw:** A score of 0/92, a domain age of 29 years, and a "top-1K" tag. The banner noted that 8 files communicate with the domain.
- **Meaning:** Malware often contacts large, popular sites just to check for an internet connection, so files talking to a domain is a clue, not a verdict. The clean score, the age, and the popularity matter more.

### 3. Look up a file hash
- **Did:** Searched the SHA-256 hash of the EICAR test file in VirusTotal.
- **Saw:** A score of 65/67, a threat label of `virus.eicar/test`, and a note that the file is a harmless test.
- **Meaning:** A high score does not automatically mean dangerous malware. Antivirus tools are meant to flag this file. I read the labels and context before deciding. Searching the hash means I never have to open a suspicious file.

### 4. Record the results
| Type | Value | Source | Verdict | Why |
|---|---|---|---|---|
| IP | 8.8.8.8 | AbuseIPDB | Clean | Whitelisted public DNS service, 0% score. Reports are noise |
| Domain | google.com | VirusTotal | Clean | 0/92, 29 years old, top-1K. The 8 related files are a clue, not a verdict |
| File hash | 275a021b...fd0f | VirusTotal | Test file (harmless) | 65/67 detections, but labeled as the EICAR test file |

## What I learned
- IOCs are clues such as IPs, domains, and hashes. TTPs are the attacker's habits.
- Blocking an IP or a hash is easy for an attacker to get around. Catching TTPs is much harder for them.
- Read the banner and context before the number.
- A verdict without a reason is not a finding, so every row of the table has a "why".

## What confused me
- Seeing 599 reports for a trusted IP, and 65/67 for a harmless file. Both showed me that scores and report counts are clues and need context.

## Next
Practice reading email headers and checking SPF, DKIM, and DMARC results.

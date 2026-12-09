# Week 1, Day 3: HTTP Hands-On Lab

**Goal:** See how web traffic really looks using browser DevTools and curl.

**Tools:** Chrome DevTools, Terminal (curl) on macOS

---

## Step 1: Inspect a request in the Network tab

**Did:** Opened a website, pressed Cmd+Option+I, opened the Network tab, reloaded the page, and clicked the first request.

**Saw:**
- Method: GET
- Status: 304 Not Modified
- Host: www.foxnews.com
- User-Agent: Mozilla/5.0 (Macintosh) ... Chrome
- Request headers If-Modified-Since and If-None-Match
- Response headers such as Cache-Control, Etag and Set-Cookie
- Remote address ending in :443 (the HTTPS port)

**Meaning:** A 304 means the server told my browser "your saved copy is still good," so the page wasn't sent again. The If-Modified-Since and If-None-Match headers are how my browser asked that question.

![Step 1: Network tab headers](images/step1-network.png)


---

## Step 2: Check cookies

**Did:** Opened the Network tab, clicked the first request, and opened its Cookies view to check the Secure and HttpOnly columns.

**Saw:**
- About 20 cookies on the site
- Only 1 cookie had both HttpOnly and Secure ticked
- Several had Secure only, including the session cookie (fx_session_id), which also had SameSite=Lax
- Most of the rest had neither flag (mostly tracking and analytics cookies)

**Meaning:** Secure means a cookie is only sent over HTTPS. HttpOnly means JavaScript can't read it, which protects against theft by malicious scripts. Session cookies matter most, because stealing one can let an attacker act as the user.

*Screenshot not included because cookie values are private session data.*

---

## Step 3: Use curl to read headers

**Did:** Ran `curl -I https://example.com`, then `curl -I http://google.com` in Terminal. The `-I` flag asks for headers only, not the page.

**Saw:**
- example.com: HTTP/2 200, plus headers like content-type and server (cloudflare)
- google.com over plain HTTP: HTTP/1.1 301 Moved Permanently, with a Location header pointing to http://www.google.com/

**Meaning:** 200 means OK, here is the page. 301 means the page moved permanently, and the Location header is the new address. The HTTP/2 vs HTTP/1.1 part is the protocol version. The number after it is the status code, which is what answers my request.

![Step 3: curl headers](images/step3-curl.png)


---

## Step 4: View a website's certificate

**Did:** Clicked the icon at the left of the address bar, then Connection is secure, then Certificate is valid.

**Saw:**
- Issued to: *.foxnews.com (a wildcard, so it covers subdomains)
- Issued by: Let's Encrypt
- Valid from Nov 7, 2026 to Feb 5, 2027 (about 90 days)

**Meaning:** The certificate proves the site's identity, signed by a trusted certificate authority (CA). An expired certificate, or one issued to the wrong domain, can signal a misconfigured or fake site.

![Step 4: TLS certificate](images/step4-certificate.png)


---

## Step 5: Trigger a 404

**Did:** Opened the Network tab, then visited example.com/nothing-here.

**Saw:** Status 404 for the nothing-here request. The page looked normal in the browser, but the status code showed the error.

**Meaning:** 404 means Not Found. A 4xx code means the request was the problem. Analysts read status codes, not just what the page looks like.

![Step 5: 404 in Network tab](images/step5-404.png)


---

## Step 6: TryHackMe Pre Security

**Did:** Worked through the Pre Security rooms, including Offensive Security Intro (used dirb to find a hidden page, then read a defender's dashboard alert) and Careers in Cyber.

**Saw:** Dirb found two pages on a practice site, one returning 200 and one returning 301. On the defender side, an alert showed the attacker's IP address.

**Meaning:** The same activity looks different from each side. An attacker scans for hidden pages, and a defender sees it as an alert in a log.

---

## What I learned
- How to read a real HTTP request and response, not just a web page
- What the common status codes mean: 200, 301, 304, 404
- What the Secure and HttpOnly cookie flags protect against
- How a certificate shows who vouches for a website

## What confused me
- HTTP/2 vs HTTP/1.1 next to the status code. I worked out that the first part is the protocol version and the number is the real answer.
- Why a page can look normal but still return an error code
- Where to find the padlock. In new Chrome it is a sliders icon.

## Next
- Finish the remaining Pre Security networking rooms
- Add screenshots to each step

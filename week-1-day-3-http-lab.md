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

**Screenshot:** (we'll add this later)

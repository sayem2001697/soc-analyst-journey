# Wireshark Packet Capture Lab

**Goal:** Capture my own network traffic and learn to read it: handshakes, plain-text web requests, pings, and which protocols and addresses dominate.

**Tools:** Wireshark on macOS, Terminal (`ping`, `nslookup`, `whois`).

**Safety:** I captured only my own traffic on my own network. The capture file stays private and is not published here, and this write-up uses generic names instead of my private addresses.

---

## Step 1: Capture traffic

**Did:** Started a capture on my Wi-Fi interface, browsed a few sites, ran a ping, and opened a plain `http://` test site. Then I stopped the capture and saved it.

**Saw:** About 10,500 packets in a few minutes, in many colors.

**Meaning:** A computer is constantly talking, even when I am not doing anything. Wireshark shows each of those messages as a packet.

---

## Step 2: The TCP handshake

**Did:** Filtered one conversation by its port (`tcp.port == N`, where N is the port number) and read the first packets.

**Saw:**
- My computer sent a `SYN` seven times over about 7 seconds. The packets after the first were marked `TCP Retransmission`.
- Then the server answered with `SYN, ACK`, and my computer replied `ACK`. That was the full handshake.

**Meaning:** `SYN` is "hello?", `SYN-ACK` is "I hear you", and `ACK` is "let's talk". Many repeated `SYN` packets with no answer can mean a slow connection, or in a log, a scanner knocking on a door.

---

## Step 3: Follow a TCP stream (plain HTTP)

**Did:** Selected the `GET` request, then **Analyze > Follow > TCP Stream**.

**Saw:**
- My request in plain text: `GET /`, the `Host`, and my browser's `User-Agent`.
- The reply started with `HTTP/1.1 200 OK` and included a `Server:` line naming the web server software and its version.
- The page body looked like random symbols. The header `Content-Encoding: gzip` showed that it was compressed, not encrypted.

**Meaning:** Anyone on the network can read plain HTTP, like a postcard. The `Server:` line can reveal software and version, which an analyst can check against known weaknesses.

---

## Step 4: Ping (ICMP)

**Did:** Started a new capture, ran `ping -c 4 8.8.8.8` in Terminal, stopped the capture, and filtered with `icmp`.

**Saw:**
- 8 packets: 4 `Echo (ping) request` and 4 `Echo (ping) reply`.
- Request is ICMP **type 8** and reply is **type 0**.
- Each reply took about 15 to 18 ms. Wireshark and Terminal showed the same timing.

**Meaning:** Ping is like sonar. A request goes out and a reply bounces back, and the response time shows how healthy the path is. My first capture had no pings in it, because I had not run the ping while it was recording.

---

## Step 5: Which protocols are most common

**Did:** **Statistics > Protocol Hierarchy**.

**Saw:**
- UDP was the biggest branch.
- QUIC was about 34% of packets and about 52% of all bytes.
- Plain HTTP was roughly 0.1% of packets.

**Meaning:** Most modern web traffic is encrypted. An analyst often cannot read the contents, so the useful clues are the pattern: who talked, how much, and when.

---

## Step 6: Who I talked to most

**Did:** **Statistics > Conversations > IPv4**, then looked for the largest byte count. For the top public address, I ran `nslookup` and `whois`.

**Saw:**
- One public address carried by far the most traffic: about 879 packets and 371 kB.
- `nslookup` returned `NXDOMAIN` (no name on the door).
- `whois` showed that the address belongs to a web hosting company.

**Meaning:** A busy address is normal until proven otherwise, but a good habit is to ask "who owns it?" A missing name is a reason to look harder, not proof of anything. Addresses starting with `192.168` are private (inside my network). The rest are public.

---

## What I learned

- Packets are the small messages computers send, and Wireshark lets me read them.
- A handshake has three steps: SYN, SYN-ACK, ACK.
- HTTP is a postcard, while HTTPS and QUIC are sealed envelopes.
- Filters like `icmp`, `http` and `tcp.port == N` cut thousands of packets down to the few I need.
- `whois` and `nslookup` help me find out who an address belongs to.

## What confused me

- I opened a single packet in its own window instead of using **Follow TCP Stream**, so I did not see the whole conversation at first.
- My first capture had no pings, because the ping had not run while capturing. I started a new short capture.
- The `icmp` type numbers are hidden one level down, inside the ICMP section of the packet details.

## Next

- Capture a DNS lookup and compare it with a web request.
- Look at a TLS handshake on an HTTPS site.

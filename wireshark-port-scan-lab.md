# Wireshark Port Scan Lab

## Goal
Learn what a port scan looks like in a packet capture, and how to tell it apart from a normal connection retry.

## Tools
- Wireshark
- Terminal (`nc`) on a Mac

## Safety
- I scanned only my own computer, using the loopback address `127.0.0.1`. No other system was touched.
- I did not save the new capture. I never upload capture files, because they can contain private data.

## Steps

### 1. Start a capture on the loopback interface
**Did:** Opened Wireshark and started a capture on the loopback interface.
**Saw:** Almost nothing, only a few background packets.
**Meaning:** Loopback carries traffic from my computer to itself, so it is a safe place to practice.

### 2. Scan my own computer
**Did:**
```
nc -zv 127.0.0.1 20-30
```
**Saw:** `Connection refused` for each of the 11 ports.
**Meaning:** `-z` only knocks without sending data, and `-v` prints the result. A refusal means the port is closed.

### 3. Show only the new connection attempts
**Did:** Applied this display filter:
```
tcp.flags.syn == 1 && tcp.flags.ack == 0
```
**Saw:** 11 SYN packets, one for each port from 20 to 30, all from the same source, only a fraction of a millisecond apart.
**Meaning:** SYN on and ACK off means a new connection attempt (a knock). A reply would have both flags on.

### 4. Read the pattern
**Meaning:** A port scan has three signs: one source, many different ports, and very fast. A normal visitor knocks on one port.

### 5. Look at the replies
**Did:** Applied this filter:
```
tcp.flags.reset == 1
```
**Saw:** 11 RST packets, one for each closed port.
**Meaning:** A closed port answers with RST (reset). An open port answers with SYN-ACK. The scanner uses these answers to find open ports, which are the next targets.

### 6. Practice more filters on an older capture of my own browsing
**Did:** Opened an older capture and applied `http`, then `ip.addr` with one address.
**Saw:** The `http` filter showed only a tiny part of the packets, because most web traffic is encrypted (HTTPS). The `ip.addr` filter showed the whole conversation with that address: handshake, `GET`, and `200 OK`.
**Meaning:** `http` shows plain web traffic only. `ip.addr` matches an address on either end of a packet.

### 7. Tell a scan from a retry
**Saw:** Wireshark marked repeated SYNs as `[TCP Retransmission]`, all to the same port, before the server answered.
**Meaning:** The same port again and again is a retry. Many different ports is a scan. Many SYNs alone do not prove an attack, so I check the destination ports first.

## What I learned
- A port scan is one source, many ports, very fast.
- Closed ports answer RST, and open ports answer SYN-ACK.
- Repeated SYNs to one port are a retry, not a scan.
- Capture files can contain private data, so I keep them off GitHub.

## What confused me
- Wireshark greys out "Open" while a capture is still running, so I had to stop the capture first.
- The `http` filter showed nothing on a new loopback capture, because it had no web traffic.

## Next
Scan a practice virtual machine that I set up myself, and look for the open ports in the capture.

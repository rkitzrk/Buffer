# 🌐 Computer Networks: SDE Interview Prep (100 Questions)

**Ordered by interview importance.** Each question appears only once, and related questions are merged.

| Section | Questions | Priority | When to revise |
|---|---|---|---|
| 🔥 Top 10 | Q1 to Q10 | Must know | Even with 1 hour left |
| ⭐ Top 25 | Q11 to Q25 | Very high | 1 day before |
| 📘 Top 50 | Q26 to Q50 | High / medium | 1 week before |
| 🧩 Top 100 | Q51 to Q100 | Depth and follow-ups | Full preparation |

> **Tip:** Say the **TL;DR** first in an interview, then expand with the polished answer if the interviewer wants depth.

---

# 🔥 TOP 10: Must Know (Q1 to Q10)

---

### 🔵 Q1: What happens when you type a URL into a browser and press Enter?

**🟢 Polished answer:**

Take `https://www.example.com/products` as the example.

**1. URL parsing**

The browser splits the URL into scheme (`https`), host (`www.example.com`), port (443 by default) and path (`/products`). If HSTS applies, `http` is upgraded to `https` before anything is sent.

**2. Cache check**

If a fresh copy of the response is in the HTTP cache (or a service worker answers), no network request may be needed.

**3. DNS resolution (name → IP)**

Lookup order: browser cache → OS cache / hosts file → recursive resolver → root server → TLD server (`.com`) → authoritative server.

**4. Reaching the network**

The OS checks its routing table. For a remote IP, the packet goes to the default gateway. **ARP** finds the gateway's MAC address, and the router applies **NAT** to the private source IP.

**5. Connection setup**

- HTTP/1.1 or HTTP/2: TCP three-way handshake, then the TLS handshake.
- HTTP/3: QUIC over UDP, which combines transport and TLS setup.

**6. TLS handshake**

The server presents its certificate. The browser validates it, and both sides derive shared session keys.

**7. HTTP request**

The browser sends `GET /products` with headers such as `Host`, `User-Agent`, `Accept` and `Cookie`.

**8. Server side**

The request typically travels: CDN → load balancer → reverse proxy → application server → cache / database.

**9. Response**

The server returns a status code, headers and body (often compressed with gzip or Brotli).

**10. Rendering**

HTML → DOM, CSS → CSSOM, both → render tree → layout → paint → composite. Extra CSS, JS and images trigger more requests, usually over the same connection.

**🔴 Interview tip:** Ask which part to go deep on. Backend interviewers care about DNS, TCP, TLS and load balancing. Frontend interviewers care about rendering.

**🟠 TL;DR:** Parse URL → DNS → TCP/QUIC → TLS → HTTP request → server processing → response → render.

**🟣 Key mappings:**

- `DNS` → domain name to IP
- `ARP` → next-hop IP to MAC
- `TCP / QUIC` → reliable connection
- `TLS` → encryption and server identity
- `HTTP` → request and response
- `DOM + CSSOM` → render tree

---

### 🔵 Q2: What is the difference between TCP and UDP, and when would you use each?

**🟢 Polished answer:**

Both are **transport layer** protocols that use port numbers to deliver data to the right application.

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (handshake) | Connectionless |
| Reliability | ACKs and retransmission | None built in |
| Ordering | Guaranteed | Not guaranteed |
| Data model | Byte stream (no message boundaries) | Datagrams (boundaries preserved) |
| Flow and congestion control | Yes | No |
| Header size | 20 to 60 bytes | 8 bytes |
| Delivery modes | Unicast only | Unicast, broadcast, multicast |

**Use TCP** when every byte must arrive correctly: web pages, APIs, databases, email, file transfer, SSH.

**Use UDP** when timeliness matters more than completeness, or the application handles reliability itself: live voice and video, online games, DNS queries, DHCP, and QUIC (HTTP/3).

**🔴 Common follow-ups:**

- **Is UDP always faster?** No. It has lower setup cost and overhead, but raw speed depends on the network and the application.
- **Can UDP be made reliable?** Yes. Add sequence numbers, ACKs, retransmission and congestion control in the application, as QUIC does.
- **Why does TCP need message framing?** It is a byte stream, so two `send()` calls may arrive in one `recv()`. Use a length prefix or delimiter.

**🟠 TL;DR:** TCP is reliable, ordered and heavier. UDP is lightweight with no guarantees.

**🟣 Key mappings:**

- `TCP` → reliability → HTTP/1.1, HTTP/2, SMTP, SSH
- `UDP` → low latency → DNS, VoIP, gaming, HTTP/3
- `Stream` → TCP
- `Datagram` → UDP

---

### 🔵 Q3: Explain the TCP three-way handshake and four-way termination. Why three steps, and what is TIME_WAIT?

**🟢 Polished answer:**

**Connection setup**

```text
Client                              Server (LISTEN)
  | ---- SYN, seq = x ----------------> |
  | <--- SYN-ACK, seq = y, ack = x+1 -- |
  | ---- ACK, ack = y+1 --------------> |
          both sides ESTABLISHED
```

**Why three and not two?**

1. Both sides must send an initial sequence number (ISN) **and** have it acknowledged.
2. It prevents an old, delayed SYN from creating a connection the client no longer wants.

ISNs are unpredictable to make spoofing and injection harder.

**Connection termination**

```text
Client                              Server
  | ---- FIN -------------------------> |
  | <--- ACK -------------------------- |   server may still send data
  | <--- FIN -------------------------- |
  | ---- ACK -------------------------> |
  |      TIME_WAIT (2 x MSL)            |   CLOSED
```

It takes four steps because TCP is **full duplex**: each direction closes independently. The ACK and FIN can be combined if the server has nothing left to send.

**TIME_WAIT** is held by the side that closes first:

- It can resend the final ACK if that ACK was lost.
- It lets old duplicate segments die before the same 4-tuple is reused.

**🔴 Trap:** A **RST** closes a connection abruptly, with no four-way exchange.

**🟠 TL;DR:** Open with SYN, SYN-ACK, ACK. Close with FIN, ACK, FIN, ACK. TIME_WAIT protects against lost ACKs and stale segments.

**🟣 Key mappings:**

- `SYN` → synchronize sequence numbers
- `ACK` → acknowledgment
- `FIN` → graceful close of one direction
- `RST` → abort
- `TIME_WAIT` → active closer
- `CLOSE_WAIT` → passive closer waiting for its app to call close

---

### 🔵 Q4: Explain the OSI and TCP/IP models. What happens at each layer, and what is encapsulation?

**🟢 Polished answer:**

A layered model splits networking into independent responsibilities, so one layer can change without rewriting the others.

| OSI layer | Job | Data unit | Examples | TCP/IP layer |
|---|---|---|---|---|
| 7 Application | Network services to apps | Data | HTTP, DNS, SMTP | Application |
| 6 Presentation | Format, encryption, compression | Data | Encoding, serialization | Application |
| 5 Session | Manage dialogs | Data | RPC sessions | Application |
| 4 Transport | Process-to-process delivery | Segment / datagram | TCP, UDP | Transport |
| 3 Network | Host-to-host routing | Packet | IP, ICMP | Internet |
| 2 Data Link | Delivery on one link | Frame | Ethernet, Wi-Fi | Network access |
| 1 Physical | Bits on the medium | Bits | Cables, radio, fiber | Network access |

**Mnemonic (layer 7 → 1):** **A**ll **P**eople **S**eem **T**o **N**eed **D**ata **P**rocessing.

**Encapsulation**

```text
Data
[TCP header | Data]                          segment
[IP header | TCP header | Data]              packet
[Eth header | IP | TCP | Data | Eth trailer] frame
```

The receiver removes headers in reverse order (**decapsulation**).

**🔴 Trap:**

- Routers rewrite the **MAC header at every hop**. Source and destination **IP stay the same** end to end, unless NAT changes them.
- OSI is a reference model. The internet actually runs on TCP/IP. TLS does not map cleanly to one OSI layer.

**🟠 TL;DR:** OSI has 7 layers, TCP/IP commonly 4. Each layer adds its own header on the way down and removes it on the way up.

**🟣 Key mappings:**

- `L4` → ports → TCP/UDP
- `L3` → IP address → router
- `L2` → MAC address → switch
- `L1` → signals → hub, repeater
- `Segment → Packet → Frame → Bits`

---

### 🔵 Q5: What is the difference between HTTP and HTTPS? How does the TLS handshake work?

**🟢 Polished answer:**

**HTTP** sends data in plaintext (port 80). **HTTPS** is HTTP over **TLS** (port 443). TLS provides:

1. **Confidentiality:** eavesdroppers cannot read the data.
2. **Integrity:** tampering is detected.
3. **Authentication:** the client verifies the server's identity.

**TLS 1.3 handshake (1 round trip)**

1. **ClientHello:** supported versions, cipher suites, random value, key share, and SNI (the target hostname).
2. **ServerHello:** chosen cipher suite and the server's key share. Both sides can now derive keys.
3. **Server sends** (encrypted): certificate, CertificateVerify (a signature proving it holds the private key) and Finished.
4. **Client verifies** the chain, hostname, validity and signature, then sends Finished.
5. **Application data** flows using symmetric encryption such as AES-GCM or ChaCha20-Poly1305.

**Why two kinds of cryptography?**

- **Asymmetric** cryptography is used to authenticate and agree on a secret, but it is slow.
- **Symmetric** cryptography encrypts the bulk data because it is fast.

**Forward secrecy:** full TLS 1.3 handshakes use ephemeral Diffie-Hellman key exchange (many browsers now use a post-quantum hybrid). Stealing the server's private key later does not decrypt recorded traffic.

**🔴 Trap:** In TLS 1.3 the client does **not** encrypt a session key with the server's public key. That RSA key exchange belonged to TLS 1.2 and earlier and was removed. Also, HTTPS does not hide the server's IP, and SNI is normally visible.

**🟠 TL;DR:** HTTPS is HTTP inside TLS. Certificates prove identity, Diffie-Hellman creates keys, symmetric ciphers protect data.

**🟣 Key mappings:**

- `Certificate` → server identity
- `Diffie-Hellman` → key agreement
- `Signature` → proof of private key
- `AES / ChaCha20` → data encryption
- `TLS 1.2` → 2 RTT, `TLS 1.3` → 1 RTT (0-RTT on resumption)

---

### 🔵 Q6: How does DNS work? Explain recursive vs iterative queries, record types and caching.

**🟢 Polished answer:**

DNS is a **distributed, hierarchical database** that maps names to data, mainly IP addresses.

**Resolution of `www.example.com`**

1. The client checks browser and OS caches.
2. It asks a **recursive resolver** (ISP, 8.8.8.8, 1.1.1.1).
3. The resolver asks a **root server**, which refers it to the `.com` TLD servers.
4. The **TLD server** refers it to the authoritative servers for `example.com`.
5. The **authoritative server** returns the record.
6. The resolver caches it for its **TTL** and replies to the client.

**Recursive vs iterative**

- **Recursive:** "Give me the final answer." (client → resolver)
- **Iterative:** "Give me the answer or tell me whom to ask next." (resolver → root, TLD, authoritative)

**Record types**

| Record | Maps to |
|---|---|
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Alias to another name |
| MX | Mail server |
| NS | Authoritative name server |
| TXT | Text (SPF, domain verification) |
| PTR | IP to name (reverse lookup) |
| SOA | Zone metadata |
| SRV | Service host and port |

**Transport:** port 53, usually **UDP**. **TCP** is used for truncated (large) responses and zone transfers.

**DNS in system design:** round-robin and geo-based answers distribute traffic. A low TTL gives faster failover but more queries.

**🔴 Trap:** A CNAME cannot coexist with other records at the same name, so it is not allowed at the zone apex (`example.com`). Providers offer ALIAS or flattening as a workaround.

**🟠 TL;DR:** Resolver walks root → TLD → authoritative, then caches the answer for the TTL.

**🟣 Key mappings:**

- `Client → Resolver` → recursive
- `Resolver → Hierarchy` → iterative
- `A / AAAA` → IPv4 / IPv6
- `CNAME` → alias
- `TTL` → cache lifetime

---

### 🔵 Q7: Explain HTTP methods, safe and idempotent operations, and important status codes.

**🟢 Polished answer:**

| Method | Purpose | Safe | Idempotent |
|---|---|---|---|
| GET | Read | Yes | Yes |
| HEAD | Headers only | Yes | Yes |
| OPTIONS | Supported options, CORS preflight | Yes | Yes |
| POST | Create or process | No | No |
| PUT | Create or replace at a known URI | No | Yes |
| PATCH | Partial update | No | Not guaranteed |
| DELETE | Remove | No | Yes |
| QUERY | Read with a request body (RFC 10008, 2026) | Yes | Yes |

- **Safe:** does not ask the server to change state.
- **Idempotent:** repeating it has the same intended effect as doing it once. A second DELETE may return 404, yet the state is unchanged.

**Status codes**

| Code | Meaning |
|---|---|
| 200 / 201 / 204 | OK / Created / No content |
| 301 / 308 | Permanent redirect (308 keeps the method) |
| 302 / 307 | Temporary redirect (307 keeps the method) |
| 304 | Not modified, use cache |
| 400 | Bad request |
| 401 | Not authenticated |
| 403 | Authenticated or known, but not allowed |
| 404 / 405 | Not found / Method not allowed |
| 409 | Conflict |
| 429 | Too many requests |
| 500 | Server error |
| 502 | Gateway got an invalid upstream response |
| 503 | Service unavailable |
| 504 | Gateway timed out waiting for upstream |

**🔴 Follow-up:** **How do you make POST safe to retry?** Send an **idempotency key**. The server stores it with the result and returns that result for duplicates. This is essential for payments.

**🟠 TL;DR:** GET, PUT and DELETE are idempotent; POST is not. 2xx success, 3xx redirect, 4xx client error, 5xx server error.

**🟣 Key mappings:**

- `401` → who are you?
- `403` → you cannot do this
- `502` → bad upstream reply
- `504` → upstream too slow
- `PUT` → replace, `PATCH` → modify

---

### 🔵 Q8: How does TCP guarantee reliability? Explain sequence numbers, ACKs, flow control and sliding window.

**🟢 Polished answer:**

IP is best effort: packets can be lost, duplicated, corrupted or reordered. TCP builds a reliable byte stream on top of it.

| Problem | TCP mechanism |
|---|---|
| Corruption | Checksum |
| Loss | ACKs and retransmission |
| Reordering | Sequence numbers |
| Duplication | Sequence numbers |
| Receiver overload | Flow control |
| Network overload | Congestion control |

**Sequence and ACK numbers**

Sequence numbers count **bytes**. An ACK is **cumulative** and states the next byte expected. `ACK 1001` means all bytes up to 1000 arrived.

**Retransmission triggers**

1. **Timeout (RTO):** computed from measured round-trip time and its variation, with exponential backoff.
2. **Fast retransmit:** three duplicate ACKs indicate a likely loss, so TCP resends without waiting.

**SACK** lets the receiver report which later blocks arrived, so only the gaps are resent.

**Sliding window**

The sender may have several unacknowledged bytes in flight. As ACKs arrive, the window slides forward.

```text
[sent + ACKed] [sent, not ACKed] [can send] [cannot send yet]
               |<------------ window ------------>|
```

**Flow control**

The receiver advertises its free buffer as the **receive window (rwnd)**. If it is zero, the sender pauses and sends small **window probes**.

```text
Usable window = min(rwnd, cwnd) - bytes in flight
Max throughput ≈ window size / RTT
```

**🔴 Trap:** A TCP ACK means the peer's TCP stack received the bytes, **not** that the application processed them.

**🟠 TL;DR:** Sequence numbers, ACKs, retransmission and checksums give reliability. The sliding window gives efficiency and flow control.

**🟣 Key mappings:**

- `rwnd` → protects receiver
- `cwnd` → protects network
- `3 duplicate ACKs` → fast retransmit
- `SACK` → resend only gaps
- `RTO` → retransmission timeout

---

### 🔵 Q9: Explain TCP congestion control. How is it different from flow control?

**🟢 Polished answer:**

**Flow control** stops the sender from overwhelming the **receiver**. **Congestion control** stops senders from overwhelming the **network**. The sender keeps a **congestion window (cwnd)**.

**Phases (classic Reno model)**

1. **Slow start:** cwnd starts small (commonly 10 segments today) and roughly **doubles every RTT**.
2. **Congestion avoidance:** after reaching `ssthresh`, cwnd grows by about **1 MSS per RTT**.
3. **Loss by 3 duplicate ACKs:** set `ssthresh = cwnd / 2`, reduce cwnd to about that value, and continue linearly (**fast retransmit + fast recovery**).
4. **Loss by timeout:** set `ssthresh = cwnd / 2`, reset cwnd to 1 MSS and slow start again.

```text
RTT    cwnd (MSS)    Phase
 1          1        slow start
 2          2        slow start
 3          4        slow start
 4          8        slow start
 5         16        reaches ssthresh = 16
 6         17        congestion avoidance
 7         18        congestion avoidance, then 3 duplicate ACKs
 8          9        cwnd halved
 9         10        congestion avoidance
```

This pattern is **AIMD** (additive increase, multiplicative decrease), which helps competing flows converge towards fairness.

**Modern algorithms**

- **CUBIC:** default on Linux; grows cwnd as a cubic function, good for high-bandwidth long-distance links.
- **BBR:** models bottleneck bandwidth and round-trip time instead of relying mainly on loss.

**🔴 Trap:** "Slow start" is exponential. It is only slow because it begins with a small window.

**🟠 TL;DR:** Probe quickly, then carefully; back off on loss. Flow control guards the receiver, congestion control guards the network.

**🟣 Key mappings:**

- `Slow start` → exponential
- `Congestion avoidance` → linear
- `3 dup ACKs` → mild reaction
- `Timeout` → severe reaction
- `AIMD` → fairness

---

### 🔵 Q10: Compare HTTP/1.0, HTTP/1.1, HTTP/2 and HTTP/3.

**🟢 Polished answer:**

| Feature | 1.0 | 1.1 | 2 | 3 |
|---|---|---|---|---|
| Transport | TCP | TCP | TCP | QUIC over UDP |
| Format | Text | Text | Binary frames | Binary frames |
| Connection | New per request | Persistent | One, multiplexed | One, multiplexed |
| Header compression | No | No | HPACK | QPACK |
| Encryption | Optional | Optional | TLS in browsers | Always (TLS 1.3) |

**HTTP/1.1** added keep-alive by default, the mandatory `Host` header, chunked transfer and better caching. Requests on one connection are answered in order, so browsers open about six connections per origin.

**HTTP/2** multiplexes many streams over one connection and compresses headers. It removes HTTP-level head-of-line blocking, but **TCP-level** blocking remains: one lost segment stalls all streams. Server push exists in the spec but is largely abandoned by browsers.

**HTTP/3** uses QUIC:

- Streams are delivered independently, so loss in one does not stall others.
- Combined transport and TLS handshake (1-RTT, or 0-RTT on resumption).
- **Connection migration:** a connection survives a switch from Wi-Fi to mobile data.

**🔴 Trap:** HTTP/3 uses UDP but is still reliable, because QUIC implements reliability itself.

**🟠 TL;DR:** 1.1 reuses connections, 2 multiplexes over TCP, 3 multiplexes over QUIC and avoids TCP head-of-line blocking.

**🟣 Key mappings:**

- `1.1` → keep-alive
- `2` → multiplexing + HPACK
- `3` → QUIC + QPACK
- `HOL blocking` → solved at transport level only in HTTP/3

---

# ⭐ TOP 25: Very High Priority (Q11 to Q25)

---

### 🔵 Q11: Explain IPv4 addressing, CIDR and subnetting with an example.

**🟢 Polished answer:**

An IPv4 address is **32 bits**, written as four octets. It has a **network part** and a **host part**. The **subnet mask** or CIDR prefix says where the split is.

**Old classful ranges**

| Class | First octet | Default prefix |
|---|---|---|
| A | 1 to 126 | /8 |
| B | 128 to 191 | /16 |
| C | 192 to 223 | /24 |
| D | 224 to 239 | Multicast |
| E | 240 to 255 | Reserved |

Classes wasted addresses, so **CIDR** allows any prefix length.

**Worked example: 192.168.10.77/26**

- Mask = `255.255.255.192`
- Host bits = 32 − 26 = 6, so block size = 64
- Blocks start at 0, 64, 128, 192. The value 77 falls in the block starting at 64.
- **Network:** 192.168.10.64
- **Broadcast:** 192.168.10.127
- **Usable hosts:** 192.168.10.65 to 192.168.10.126
- **Count:** 64 − 2 = 62

**Why subnet?** Smaller broadcast domains, better security boundaries and efficient address use.

**🔴 Trap:** Subtract 2 for network and broadcast addresses. A /31 point-to-point link is an exception, and cloud providers often reserve extra addresses per subnet.

**🟠 TL;DR:** `Usable hosts = 2^(32 − prefix) − 2`

**🟣 Key mappings:**

- `/24` → 254 hosts
- `/26` → 62 hosts
- `/30` → 2 hosts
- `IP AND mask` → network address

---

### 🔵 Q12: What are private and public IP addresses? How does NAT work?

**🟢 Polished answer:**

**Private ranges** (RFC 1918) are not routed on the public internet:

- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`

**NAT** rewrites addresses at a network boundary. The common home form is **PAT** (NAT overload), which also rewrites ports so many devices share one public IP.

```text
Inside                  Router NAT table              Outside
192.168.1.10:51000  →   203.0.113.5:40001   →   server:443
192.168.1.11:51000  →   203.0.113.5:40002   →   server:443
```

Replies to port 40001 are translated back to the first device.

**Types**

- **Static NAT:** one private to one public.
- **Dynamic NAT:** a pool of public addresses.
- **PAT:** many to one, using ports.

**Drawbacks:** breaks pure end-to-end connectivity, makes inbound and peer-to-peer connections harder, and keeps state in the router.

**🔴 Trap:** NAT hides internal addresses but is **not** a replacement for a firewall.

**🟠 TL;DR:** NAT lets many private hosts share public addresses by tracking IP and port mappings.

**🟣 Key mappings:**

- `Private IP` → inside LAN
- `Public IP` → internet
- `PAT` → ports distinguish devices
- `NAT` → conserves IPv4

---

### 🔵 Q13: What is the difference between a MAC address and an IP address? How does ARP work?

**🟢 Polished answer:**

| | MAC | IP |
|---|---|---|
| Layer | 2 | 3 |
| Size | 48 bits | 32 (IPv4) or 128 (IPv6) bits |
| Assigned by | NIC vendor (can be spoofed or randomized) | DHCP or configuration |
| Scope | Local link | Across networks |
| Structure | Flat | Hierarchical, routable |

**Why both?** IP gets a packet to the right network and host. MAC moves the frame across each individual link.

**ARP (IPv4)**

1. Host checks its ARP cache.
2. It **broadcasts**: "Who has 192.168.1.1?"
3. The owner **unicasts** back its MAC.
4. The result is cached for a while.

For a destination **outside** the subnet, the host ARPs for the **default gateway**, not the remote server.

**Gratuitous ARP:** a host announces its own mapping, used for failover and duplicate-address detection. IPv6 uses **Neighbor Discovery** (ICMPv6) instead of ARP.

**🟠 TL;DR:** IP identifies where to go; MAC identifies the next hop on the link; ARP connects the two.

**🟣 Key mappings:**

- `ARP request` → broadcast
- `ARP reply` → unicast
- `Remote destination` → gateway MAC
- `IPv6` → NDP

---

### 🔵 Q14: Compare hub, switch, router, bridge, repeater and gateway.

**🟢 Polished answer:**

| Device | Layer | Forwards using | Behaviour |
|---|---|---|---|
| Repeater | 1 | Nothing | Regenerates signal |
| Hub | 1 | Nothing | Sends to all ports |
| Bridge | 2 | MAC | Connects LAN segments |
| Switch | 2 | MAC | Multi-port bridge |
| Router | 3 | IP | Connects different networks |
| Gateway | Up to 7 | Protocol-specific | Entry/exit point or protocol translator |

**How a switch learns**

1. Reads the **source MAC** and records it against the incoming port.
2. Looks up the **destination MAC**.
3. If known, forwards to that port; if unknown or broadcast, **floods**.

A **Layer 3 switch** can also route between VLANs in hardware.

**🟠 TL;DR:** Hub repeats, switch forwards by MAC, router forwards by IP.

**🟣 Key mappings:**

- `Hub` → one collision domain
- `Switch` → one collision domain per port
- `Router` → separates broadcast domains
- `Default gateway` → route out of the subnet

---

### 🔵 Q15: What is DHCP and how does a device get an IP address?

**🟢 Polished answer:**

**DHCP** automatically assigns IP address, subnet mask, default gateway, DNS servers and lease time.

**DORA**

1. **Discover:** client broadcasts to find a server.
2. **Offer:** server proposes an address.
3. **Request:** client broadcasts which offer it accepts.
4. **Acknowledge:** server confirms the lease.

It uses **UDP**, server port **67** and client port **68**, because the client has no IP yet.

**Lease renewal:** the client tries to renew at about 50% of the lease with the same server, and at about 87.5% with any server.

**DHCP relay** forwards requests to a server in another subnet, since routers do not forward broadcasts.

**🔴 Trap:** An address of `169.254.x.x` usually means DHCP failed and the device used link-local addressing.

**🟠 TL;DR:** DHCP hands out network configuration through Discover, Offer, Request, Acknowledge.

**🟣 Key mappings:**

- `DORA` → 4 messages
- `UDP 67/68` → server/client
- `Lease` → temporary ownership
- `169.254.x.x` → no DHCP

---

### 🔵 Q16: HTTP is stateless. How do cookies, sessions and tokens (JWT) maintain state?

**🟢 Polished answer:**

Each HTTP request is independent, so the client must send something that identifies the user.

**Cookie:** small data set by the server with `Set-Cookie` and returned by the browser automatically.

**Server-side session:** the cookie holds only a random session ID; data lives in a store such as Redis.

**JWT:** a signed token `header.payload.signature` that carries claims. The server verifies the signature without a lookup.

| | Session | JWT |
|---|---|---|
| State | Server | Client |
| Revocation | Easy (delete it) | Hard until expiry |
| Scaling | Needs a shared store | Easy to verify anywhere |
| Size | Small | Larger |

**Important cookie flags**

- `HttpOnly`: JavaScript cannot read it (limits XSS theft).
- `Secure`: sent only over HTTPS.
- `SameSite`: limits cross-site sending (reduces CSRF).

**Practical pattern:** short-lived access token plus a revocable refresh token.

**🔴 Trap:** A normal signed JWT is **encoded, not encrypted**. Never put secrets in it.

**🟠 TL;DR:** Sessions keep state on the server; JWTs keep signed claims on the client.

**🟣 Key mappings:**

- `Cookie` → transport and storage
- `Session ID` → server lookup
- `JWT` → self-contained, signed
- `HttpOnly` → XSS, `SameSite` → CSRF

---

### 🔵 Q17: How does HTTP caching work?

**🟢 Polished answer:**

Caching reduces latency, bandwidth and server load. Caches exist in the browser, proxies, CDNs and reverse proxies.

**Freshness (no request needed)**

- `Cache-Control: max-age=3600`
- `s-maxage` applies to shared caches.
- `Expires` is the older header.

**Validation (cheap request)**

1. Server sends `ETag` or `Last-Modified`.
2. Client later sends `If-None-Match` or `If-Modified-Since`.
3. If unchanged, server replies **304 Not Modified** with no body.

| Directive | Meaning |
|---|---|
| `no-cache` | May store, but must revalidate before use |
| `no-store` | Do not store at all |
| `private` | Only the browser may cache |
| `public` | Shared caches may cache |
| `immutable` | Will not change while fresh |

**Best practice:** hashed filenames (`app.9f3a.js`) with a long `max-age`, and HTML that is revalidated.

**🔴 Trap:** `no-cache` does **not** mean "do not cache".

**🟠 TL;DR:** Fresh responses are reused directly; stale ones are revalidated with ETag or date.

**🟣 Key mappings:**

- `max-age` → freshness
- `ETag ↔ If-None-Match`
- `Last-Modified ↔ If-Modified-Since`
- `304` → reuse copy

---

### 🔵 Q18: What is a load balancer? Compare L4 and L7 and the common algorithms.

**🟢 Polished answer:**

A load balancer distributes traffic across servers for **scalability** and **availability**.

| | L4 | L7 |
|---|---|---|
| Works on | IP and port | HTTP path, host, headers, cookies |
| Speed | Very fast | More processing |
| Features | Connection forwarding | Content routing, TLS termination, retries |
| Examples | AWS NLB, LVS | Nginx, Envoy, AWS ALB |

(HAProxy can work at both layers.)

**Algorithms**

- **Round robin / weighted round robin**
- **Least connections:** good for long-lived requests.
- **Least response time**
- **IP hash:** simple client affinity.
- **Consistent hashing:** adding or removing a server remaps only a small share of keys.
- **Power of two choices:** pick two at random, use the less loaded one.

**Health checks** remove unhealthy servers. **Sticky sessions** pin a user to a server, but a shared session store is usually better.

**🔴 Follow-up:** **Is the load balancer a single point of failure?** Run redundant instances (active-active or active-passive) with a virtual IP, DNS or anycast.

**🟠 TL;DR:** L4 routes connections; L7 understands requests.

**🟣 Key mappings:**

- `L4` → speed
- `L7` → smart routing
- `Consistent hashing` → caches, stateful services
- `Health check` → availability

---

### 🔵 Q19: What is a CDN and how does it work?

**🟢 Polished answer:**

A **Content Delivery Network** is a set of geographically distributed **edge servers** that cache content close to users.

**Flow**

1. User's request is routed to a nearby edge using **DNS geo-routing** or **anycast**.
2. **Cache hit:** the edge responds immediately.
3. **Cache miss:** the edge fetches from the **origin**, caches it and responds.

**Pull vs push**

- **Pull:** edge fetches on first request. Simple and common.
- **Push:** you upload content in advance. Useful for large, predictable files.

**Benefits:** lower latency, less origin load, DDoS absorption, TLS termination at the edge.

**Invalidation:** TTL expiry, purge APIs, or versioned URLs.

**🟠 TL;DR:** A CDN serves content from near the user and protects the origin.

**🟣 Key mappings:**

- `Edge` → near user
- `Origin` → source of truth
- `Anycast` → nearest location by routing
- `Versioned URL` → safe invalidation

---

### 🔵 Q20: What is the difference between a forward proxy and a reverse proxy?

**🟢 Polished answer:**

```text
Forward:  Client → [Proxy] → Internet → Server
Reverse:  Client → Internet → [Proxy] → Servers
```

| | Forward proxy | Reverse proxy |
|---|---|---|
| Acts for | Client | Server |
| Hides | Client from server | Servers from client |
| Uses | Filtering, caching, corporate control | Load balancing, TLS termination, caching, WAF |
| Example | Squid | Nginx, Envoy, HAProxy |

Behind a reverse proxy, the backend sees the proxy's IP. The original client IP is passed in `X-Forwarded-For` or `Forwarded`.

**🔴 Trap:** Clients can fake `X-Forwarded-For`. Trust only values added by your own proxies.

**🟠 TL;DR:** Forward proxy represents clients; reverse proxy represents servers.

**🟣 Key mappings:**

- `Forward` → client side
- `Reverse` → server side
- `CDN` → distributed reverse proxy
- `X-Forwarded-For` → original client

---

### 🔵 Q21: Compare short polling, long polling, Server-Sent Events and WebSockets.

**🟢 Polished answer:**

| Technique | Direction | How it works | Best for |
|---|---|---|---|
| Short polling | Client pulls | Ask every few seconds | Rare updates |
| Long polling | Client pulls | Server holds request until data arrives | Fallback for real time |
| SSE | Server → client | One long HTTP response stream | Notifications, LLM token streaming |
| WebSocket | Both ways | Persistent full-duplex channel | Chat, games, collaboration |

**WebSocket handshake:** starts as HTTP with `Upgrade: websocket`; the server replies `101 Switching Protocols`. Use `wss://` for encryption.

**Scaling WebSockets:** connections are stateful, so you need a connection registry and a pub/sub layer (Redis, Kafka) to route messages between servers, plus heartbeats and reconnect with backoff.

**🟠 TL;DR:** Use SSE for one-way push, WebSocket for two-way real time.

**🟣 Key mappings:**

- `Chat` → WebSocket
- `Live feed` → SSE
- `101` → protocol upgrade
- `Scaling` → pub/sub

---

### 🔵 Q22: Compare REST, gRPC and GraphQL.

**🟢 Polished answer:**

| | REST | gRPC | GraphQL |
|---|---|---|---|
| Style | Resources | Remote procedure calls | Query language |
| Transport | HTTP | HTTP/2 | Usually HTTP |
| Format | Usually JSON | Protocol Buffers (binary) | Usually JSON |
| Streaming | Limited | Client, server, bidirectional | Subscriptions |
| Caching | Easy with HTTP | Harder | Harder |
| Best for | Public APIs | Internal microservices | Flexible client data needs |

**REST principles:** statelessness, uniform interface, resource URLs, cacheability.

**Trade-offs**

- gRPC is compact and strongly typed, but browsers need gRPC-Web.
- GraphQL avoids over-fetching and under-fetching, but needs query cost limits and care with N+1 queries.

**🟠 TL;DR:** REST for simplicity, gRPC for fast internal calls, GraphQL for client-driven queries.

**🟣 Key mappings:**

- `REST` → resources + verbs
- `gRPC` → protobuf + HTTP/2
- `GraphQL` → one endpoint, chosen fields

---

### 🔵 Q23: What are sockets and ports? How can one server port serve thousands of clients?

**🟢 Polished answer:**

A **port** (16 bits) identifies a service on a host. A **socket** is the OS endpoint an application uses for network communication.

**A TCP connection is identified by a 4-tuple** (a 5-tuple if you include the protocol):

```text
(source IP, source port, destination IP, destination port)
```

So thousands of clients can all connect to `server:443`, because each client IP and port pair is different.

**Socket calls**

```text
Server: socket() → bind() → listen() → accept() → recv()/send() → close()
Client: socket() → connect() → send()/recv() → close()
```

`listen()` creates a passive socket. Each `accept()` returns a **new socket** for one client, on the same local port.

**Common ports**

| Port | Service | Port | Service |
|---|---|---|---|
| 20, 21 | FTP | 110 / 995 | POP3 / secure |
| 22 | SSH, SFTP | 143 / 993 | IMAP / secure |
| 23 | Telnet | 443 | HTTPS |
| 25, 587 | SMTP | 3306 | MySQL |
| 53 | DNS | 5432 | PostgreSQL |
| 67, 68 | DHCP | 6379 | Redis |
| 80 | HTTP | 27017 | MongoDB |

Ranges: 0 to 1023 well known, 1024 to 49151 registered, 49152 to 65535 dynamic (IANA; operating systems may differ).

**🔴 Trap:** The limit of about 65,535 applies to source ports **per source IP, destination IP and destination port**, not to total server connections. Memory and file descriptors usually limit the server.

**🟠 TL;DR:** Connections are unique by address and port pairs, not by server port alone.

**🟣 Key mappings:**

- `Port` → service
- `Socket` → endpoint
- `accept()` → new connected socket
- `Ephemeral port` → client side

---

### 🔵 Q24: What is the difference between IPv4 and IPv6?

**🟢 Polished answer:**

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address size | 32 bits | 128 bits |
| Notation | `192.168.1.1` | `2001:db8::1` |
| Header | 20 to 60 bytes | Fixed 40 bytes plus extensions |
| Header checksum | Yes | No |
| Fragmentation | Routers or sender | Sender only |
| Broadcast | Yes | No (multicast, anycast) |
| Configuration | DHCP or manual | SLAAC, DHCPv6 or manual |
| Address resolution | ARP | NDP |
| NAT | Very common | Usually unnecessary |

**Shortening rules:** drop leading zeros in a group, and replace **one** run of zero groups with `::`.

**🔴 Trap:** IPsec support does not mean IPv6 traffic is encrypted automatically.

**🟠 TL;DR:** IPv6 brings a huge address space and a simpler base header.

**🟣 Key mappings:**

- `::1` → loopback
- `fe80::/10` → link-local
- `ARP → NDP`
- `Broadcast → Multicast`

---

### 🔵 Q25: What is the Same-Origin Policy and CORS? What is a preflight request?

**🟢 Polished answer:**

An **origin** is scheme + host + port. The **Same-Origin Policy** stops scripts on one origin from reading responses from another.

**CORS** lets a server opt in to cross-origin access using response headers.

**Preflight:** for non-simple requests (for example `PUT`, `DELETE`, a JSON content type, or an `Authorization` header), the browser first sends `OPTIONS`:

```text
OPTIONS /api/orders
Origin: https://app.example.com
Access-Control-Request-Method: PUT

Response:
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, PUT
Access-Control-Allow-Headers: Content-Type, Authorization
```

If allowed, the real request follows. With cookies, you need `Access-Control-Allow-Credentials: true` and an explicit origin, **not** `*`.

**🔴 Trap:** CORS is enforced by **browsers**. It does not protect your API from curl or other servers, and it is not a CSRF defence on its own.

**🟠 TL;DR:** CORS is a server's permission slip that the browser checks.

**🟣 Key mappings:**

- `Origin` → scheme + host + port
- `OPTIONS` → preflight
- `Allow-Origin` → who may read
- `Credentials` → no wildcard

---

# 📘 TOP 50: High and Medium Priority (Q26 to Q50)

---

### 🔵 Q26: How would you debug a website or service that is slow or unreachable?

**🟢 Polished answer:**

First clarify the scope: one user or all, one endpoint or all, and what changed recently. Then go layer by layer.

| Step | Question | Tool |
|---|---|---|
| DNS | Does the name resolve correctly? | `dig`, `nslookup` |
| Reachability | Is the host reachable? | `ping` |
| Path | Where is delay or loss? | `traceroute`, `mtr` |
| Port | Is the service listening? | `nc -vz host 443`, `ss -ltnp` |
| TLS | Is the certificate valid? | `openssl s_client` |
| HTTP | Status and timing? | `curl -v`, browser DevTools |
| Packets | What is on the wire? | `tcpdump`, Wireshark |
| Server | Is it overloaded? | Metrics, logs, traces |

**Interpreting symptoms**

- **Connection refused:** host reached, nothing listening (or actively rejected).
- **Timeout:** packets dropped, firewall, routing problem or unresponsive host.
- **502 / 504:** problem between the proxy and the upstream.
- **High time to first byte:** slow backend or database.

**🔴 Trap:** A failed `ping` does not prove the server is down, because ICMP is often blocked.

**🟠 TL;DR:** Check DNS → network → port → TLS → HTTP → application.

**🟣 Key mappings:**

- `Refused` → no listener
- `Timeout` → dropped or unreachable
- `dig` → DNS
- `curl` → HTTP

---

### 🔵 Q27: Explain symmetric vs asymmetric encryption, hashing and digital signatures.

**🟢 Polished answer:**

| Tool | Keys | Purpose | Examples |
|---|---|---|---|
| Symmetric | One shared key | Fast confidentiality | AES, ChaCha20 |
| Asymmetric | Public + private | Key exchange, signatures, encryption | RSA, ECC |
| Hash | None | Fingerprint, integrity | SHA-256 |
| HMAC | Shared key | Integrity + authenticity | HMAC-SHA256 |
| Digital signature | Private signs, public verifies | Authenticity, non-repudiation | RSA-PSS, ECDSA, Ed25519 |

**Signature flow:** hash the message → sign with the private key → receiver verifies using the public key.

**Password storage:** use a slow, salted password hash (Argon2, bcrypt, scrypt), never a plain fast hash.

**🔴 Trap:** Encoding (Base64) is not encryption, and hashing is one-way.

**🟠 TL;DR:** Symmetric for speed, asymmetric for trust, hashes for integrity.

**🟣 Key mappings:**

- `Encrypt with public` → only private can decrypt
- `Sign with private` → anyone verifies
- `Hash` → one-way

---

### 🔵 Q28: What is a digital certificate and chain of trust? How is a man-in-the-middle attack prevented?

**🟢 Polished answer:**

A certificate (X.509) binds a **public key** to an **identity** such as a domain name. It is signed by a **Certificate Authority (CA)**.

```text
Root CA (trusted by OS / browser)
  └── Intermediate CA
        └── Server certificate (example.com)
```

**Browser checks**

1. Signatures chain up to a trusted root.
2. Hostname matches.
3. Certificate is within its validity period.
4. Revocation status, where checked.
5. The server proves it holds the private key.

**MITM defence:** an attacker cannot obtain a valid signature for your domain or prove possession of your private key. HSTS also stops downgrade to plain HTTP.

Public certificate lifetimes are shrinking (maximum 200 days since March 2026, heading to 47 days by 2029), so **automated renewal** with ACME matters.

**🔴 Trap:** A certificate proves control of a domain, not that the website is honest.

**🟠 TL;DR:** Trust flows from a root CA down to the server certificate.

**🟣 Key mappings:**

- `CA` → vouches for identity
- `Intermediate` → protects root key
- `HSTS` → no downgrade
- `ACME` → auto renewal

---

### 🔵 Q29: What is a firewall? Compare packet filtering, stateful firewalls and WAF.

**🟢 Polished answer:**

A firewall allows or blocks traffic based on rules.

| Type | Inspects | Note |
|---|---|---|
| Stateless packet filter | IP, port, protocol per packet | Fast; return traffic needs its own rule |
| Stateful | Connection state | Automatically allows replies |
| Proxy / application | Application protocol | Deeper control |
| WAF | HTTP requests | Blocks SQL injection, XSS patterns |
| Next-generation | Apps, users, intrusion signatures | Combines several functions |

**Best practice:** **default deny**, then allow only what is required.

**🟠 TL;DR:** Network firewalls guard connections; a WAF guards web requests.

**🟣 Key mappings:**

- `Stateful` → tracks connections
- `WAF` → Layer 7
- `Default deny` → least privilege

---

### 🔵 Q30: What is a VPN and how does it work?

**🟢 Polished answer:**

A **Virtual Private Network** creates an encrypted **tunnel** over an untrusted network.

```text
[IP outer header | VPN encryption ( original IP packet )]
```

The original packet is encrypted and wrapped inside another packet sent to the VPN server, which unwraps it and forwards it.

**Types**

- **Remote access:** employee to company network.
- **Site to site:** office network to office network.

**Protocols:** WireGuard, IPsec, OpenVPN (TLS-based).

**Full tunnel** sends all traffic through the VPN; **split tunnel** sends only selected traffic.

**🔴 Trap:** A VPN does not make you anonymous. The VPN provider can see where your traffic goes.

**🟠 TL;DR:** A VPN is an encrypted tunnel that extends a private network.

**🟣 Key mappings:**

- `Tunneling` → packet inside packet
- `Site-to-site` → networks
- `Remote access` → users

---

### 🔵 Q31: Explain CSRF and XSS and how to prevent them.

**🟢 Polished answer:**

**XSS (Cross-Site Scripting):** attacker's script runs inside your site.

- Types: stored, reflected, DOM-based.
- Prevention: output encoding, safe framework rendering, sanitizing HTML, Content Security Policy, `HttpOnly` cookies.

**CSRF (Cross-Site Request Forgery):** a malicious site makes the user's browser send an authenticated request to your site.

- Prevention: CSRF tokens, `SameSite` cookies, checking `Origin`, and never changing state with GET.

**🔴 Trap:** If your site has XSS, an attacker can usually bypass CSRF protection.

**🟠 TL;DR:** XSS abuses trust in a site's content; CSRF abuses the browser's automatic credentials.

**🟣 Key mappings:**

- `XSS` → script injection → CSP, encoding
- `CSRF` → forged request → token, SameSite

---

### 🔵 Q32: What is a DDoS attack? Explain SYN flood and its mitigation.

**🟢 Polished answer:**

**DoS** makes a service unavailable; **DDoS** does it from many sources.

| Category | Examples |
|---|---|
| Volumetric | UDP flood, DNS amplification |
| Protocol | SYN flood |
| Application | HTTP request floods, slow requests |

**SYN flood:** the attacker sends many SYNs, often with spoofed addresses, and never completes the handshake. Half-open connections fill the SYN queue.

**SYN cookies:** the server encodes connection information into its initial sequence number and keeps no state until a valid ACK returns.

**Other defences:** CDN or anycast scrubbing, rate limiting, WAF, autoscaling and upstream filtering.

**🟠 TL;DR:** Absorb large attacks at the edge and avoid spending state on unverified clients.

**🟣 Key mappings:**

- `SYN flood` → SYN cookies
- `Amplification` → spoofed source + big replies
- `L7 flood` → WAF, rate limit

---

### 🔵 Q33: What problems do many TIME_WAIT or CLOSE_WAIT connections indicate?

**🟢 Polished answer:**

**Many TIME_WAIT** means this host is actively closing many short-lived connections. It can exhaust **ephemeral ports** to one destination.

- Fix: reuse connections (keep-alive, connection pooling). Kernel tuning comes second.

**Many CLOSE_WAIT** means the peer closed but **your application has not called `close()`**. It is almost always a resource leak.

- Fix: close sockets in all code paths (`finally`, try-with-resources, context managers).

**Inspect with**

```text
ss -tan state time-wait
ss -tanp state close-wait
```

**🟠 TL;DR:** TIME_WAIT is usually normal; growing CLOSE_WAIT is usually your bug.

**🟣 Key mappings:**

- `TIME_WAIT` → connection churn
- `CLOSE_WAIT` → leak
- `Pooling` → fewer handshakes

---

### 🔵 Q34: Explain latency, bandwidth, throughput and bandwidth-delay product.

**🟢 Polished answer:**

- **Latency:** time for data to get from source to destination. **RTT** is there and back.
- **Bandwidth:** maximum data rate of the link.
- **Throughput:** rate actually achieved.
- **Jitter:** variation in latency.

**Bandwidth-delay product** is the data that can be "in flight".

```text
BDP = bandwidth × RTT
100 Mbps × 80 ms = 8,000,000 bits = 1 MB
```

To fill this link, the TCP window must be about 1 MB. With only 65,535 bytes and a 100 ms RTT, throughput is capped near 5.2 Mbps, so **window scaling** is needed.

**Reduce latency** with CDNs, fewer round trips, connection reuse and caching.

**🟠 TL;DR:** Bandwidth is pipe width; latency is pipe length.

**🟣 Key mappings:**

- `Throughput ≤ Bandwidth`
- `BDP` → needed window
- `Jitter` → hurts voice and video

---

### 🔵 Q35: How does routing work? What are routing tables and longest prefix match?

**🟢 Polished answer:**

A router reads the destination IP and chooses the next hop from its **routing table**.

| Destination | Next hop |
|---|---|
| 0.0.0.0/0 | A (default route) |
| 10.0.0.0/8 | B |
| 10.1.0.0/16 | C |
| 10.1.2.0/24 | D |

**Longest prefix match:** `10.1.2.9` matches all four rows, and the most specific (`/24`, next hop D) wins.

**Static routing** is configured by hand: simple and predictable. **Dynamic routing** uses protocols (RIP, OSPF, BGP) that adapt to failures.

At each hop the router decreases **TTL** and builds a new frame.

**🟠 TL;DR:** The most specific matching route wins.

**🟣 Key mappings:**

- `0.0.0.0/0` → default
- `Longest prefix` → most specific
- `Static` → manual, `Dynamic` → adaptive

---

### 🔵 Q36: Compare distance vector and link state routing (RIP vs OSPF).

**🟢 Polished answer:**

| | Distance vector | Link state |
|---|---|---|
| Knowledge | Distances via neighbours | Full topology of the area |
| Shares | Its table with neighbours | Link status, flooded to all |
| Algorithm | Bellman-Ford | Dijkstra |
| Convergence | Slower | Faster |
| Resources | Low | Higher |
| Example | RIP (hop count, max 15) | OSPF, IS-IS (cost) |

**🟠 TL;DR:** Distance vector trusts neighbours' summaries; link state builds a map.

**🟣 Key mappings:**

- `RIP` → Bellman-Ford → 16 = unreachable
- `OSPF` → Dijkstra → areas

---

### 🔵 Q37: What is BGP and why is it important?

**🟢 Polished answer:**

**Border Gateway Protocol** exchanges routes between **Autonomous Systems** (networks under one administration, such as ISPs and cloud providers).

- It is a **path vector** protocol: routes carry the list of ASes traversed, which prevents loops.
- It runs over **TCP port 179**.
- Route choice depends on **policy** (business relationships), not just shortest distance.
- **eBGP** runs between ASes, **iBGP** within one.

**Risks:** misconfiguration can withdraw or hijack prefixes and take large services offline. Facebook's 2021 outage involved BGP withdrawal of its DNS server routes. **RPKI** helps validate who may announce a prefix.

**🟠 TL;DR:** BGP is the routing protocol that connects the internet's networks.

**🟣 Key mappings:**

- `AS` → network identity
- `Path vector` → loop prevention
- `TCP 179`
- `RPKI` → origin validation

---

### 🔵 Q38: What is ICMP? How do ping and traceroute work?

**🟢 Polished answer:**

**ICMP** carries error and diagnostic messages for IP.

**Ping:** sends Echo Request, receives Echo Reply, and reports RTT and loss.

**Traceroute:** exploits TTL.

1. Send a probe with TTL = 1. The first router drops it and returns **Time Exceeded**.
2. Send TTL = 2 to find the second router.
3. Repeat until the destination replies.

Unix traceroute uses UDP probes by default; Windows `tracert` uses ICMP echo.

**🔴 Trap:** A `*` hop often means a router does not reply, not that traffic is being dropped.

**🟠 TL;DR:** Ping tests reachability; traceroute reveals the path using TTL expiry.

**🟣 Key mappings:**

- `Echo` → ping
- `Time Exceeded` → traceroute
- `Destination Unreachable` → delivery error

---

### 🔵 Q39: What are MTU, MSS, fragmentation and Path MTU Discovery?

**🟢 Polished answer:**

- **MTU:** largest IP packet a link can carry (1500 bytes on standard Ethernet).
- **MSS:** largest TCP payload per segment: `1500 − 20 (IP) − 20 (TCP) = 1460` bytes (IPv4, no options).

**Fragmentation:** an oversized IPv4 packet may be split and reassembled at the destination. Losing one fragment loses the whole packet.

**Path MTU Discovery:** send with **Don't Fragment** set; a router that cannot forward replies with ICMP "Fragmentation Needed" (IPv6: "Packet Too Big"), and the sender reduces size.

**🔴 Trap:** Blocking ICMP causes a **PMTUD black hole**: small requests work while large transfers hang. This is common with VPNs.

**🟠 TL;DR:** MTU limits the packet; MSS limits TCP data inside it.

**🟣 Key mappings:**

- `1500` → Ethernet MTU
- `1460` → typical MSS
- `DF bit` → PMTUD

---

### 🔵 Q40: What are Nagle's algorithm and delayed ACK? Why can they cause latency together?

**🟢 Polished answer:**

**Nagle's algorithm** reduces tiny packets: if unacknowledged data exists, buffer small writes until an ACK arrives or a full segment is ready.

**Delayed ACK:** the receiver waits briefly (tens to hundreds of ms) to combine or piggyback ACKs.

**Together:** the sender waits for an ACK while the receiver delays it, causing a stall in write-write-read patterns.

**Fixes:** set `TCP_NODELAY` for latency-sensitive traffic, or combine small writes into one.

**🟠 TL;DR:** Two optimizations can end up waiting for each other.

**🟣 Key mappings:**

- `Nagle` → sender
- `Delayed ACK` → receiver
- `TCP_NODELAY` → disable Nagle

---

### 🔵 Q41: What is head-of-line blocking?

**🟢 Polished answer:**

It occurs when the item at the front of a queue delays everything behind it.

| Level | Cause | Solution |
|---|---|---|
| HTTP/1.1 | Responses in order on a connection | Multiple connections, HTTP/2 |
| TCP (HTTP/2) | A lost segment holds back all later bytes | HTTP/3 (QUIC) |
| Switch input queue | Front packet waits for a busy port | Virtual output queues |

QUIC still has ordering **within** one stream, but not across streams.

**🟠 TL;DR:** One stuck item holds up unrelated items.

**🟣 Key mappings:**

- `HTTP/2` → fixes application level
- `HTTP/3` → fixes cross-stream transport level

---

### 🔵 Q42: What is QUIC and why was it built on UDP?

**🟢 Polished answer:**

QUIC (RFC 9000) is an encrypted, reliable, multiplexed transport protocol.

**Features:** independent streams, built-in TLS 1.3, 1-RTT and 0-RTT setup, connection IDs for migration, and its own loss recovery and congestion control.

**Why UDP?** Operating system TCP stacks and network middleboxes are slow to change. UDP passes through them, and QUIC can evolve in **user space**.

**Trade-offs:** higher CPU use, and some networks block UDP, so clients fall back to TCP.

**🔴 Trap:** 0-RTT data can be **replayed**, so use it only for safe or idempotent requests.

**🟠 TL;DR:** QUIC is TCP-like reliability plus TLS and streams, running over UDP.

**🟣 Key mappings:**

- `Connection ID` → migration
- `Streams` → no cross-stream HOL
- `0-RTT` → replay risk

---

### 🔵 Q43: Explain rate limiting algorithms: token bucket, leaky bucket and window methods.

**🟢 Polished answer:**

| Algorithm | Idea | Behaviour |
|---|---|---|
| Token bucket | Tokens refill at rate r; each request spends one | Allows bursts up to bucket size |
| Leaky bucket | Queue drains at a constant rate | Smooths output |
| Fixed window | Count per time window | Simple; boundary bursts |
| Sliding window log | Store timestamps | Accurate; memory heavy |
| Sliding window counter | Weighted current + previous window | Good approximation |

**Distributed limiting:** keep counters in Redis with atomic operations (Lua script). Reply with **429** and `Retry-After`.

**🟠 TL;DR:** Token bucket permits bursts; leaky bucket smooths them.

**🟣 Key mappings:**

- `Bursty API` → token bucket
- `Constant rate` → leaky bucket
- `429` → limit exceeded

---

### 🔵 Q44: How does email work? Compare SMTP, POP3 and IMAP.

**🟢 Polished answer:**

```text
Sender app → (SMTP) → sender's server → (SMTP) → receiver's server
                                        → (IMAP / POP3) → receiver app
```

The sending server finds the receiving server using **MX records**.

| Protocol | Role | Behaviour |
|---|---|---|
| SMTP | Send / relay | Push protocol |
| POP3 | Retrieve | Usually downloads to one device |
| IMAP | Retrieve | Mail stays on server, synced across devices |

**Anti-spoofing:** **SPF** (allowed senders), **DKIM** (signature), **DMARC** (policy).

**🟠 TL;DR:** SMTP sends; IMAP and POP3 receive.

**🟣 Key mappings:**

- `MX` → mail server
- `587` → submission
- `IMAP` → sync

---

### 🔵 Q45: Compare FTP, FTPS and SFTP.

**🟢 Polished answer:**

| | FTP | FTPS | SFTP |
|---|---|---|---|
| Security | Plaintext | FTP over TLS | Over SSH |
| Port | 21 control, separate data | 21 or 990, plus data | 22 |
| Firewalls | Harder | Harder | Easier |

FTP uses separate **control** and **data** connections.

- **Active mode:** server connects back to the client for data.
- **Passive mode:** client opens the data connection; works better behind NAT.

**🔴 Trap:** SFTP is **not** FTP over SSH. It is a different protocol.

**🟠 TL;DR:** Avoid plain FTP; prefer SFTP or FTPS.

**🟣 Key mappings:**

- `FTPS` → TLS
- `SFTP` → SSH
- `Passive` → NAT friendly

---

### 🔵 Q46: Compare circuit switching and packet switching.

**🟢 Polished answer:**

| | Circuit switching | Packet switching |
|---|---|---|
| Path | Reserved before data | Decided per packet or flow |
| Resources | Dedicated | Shared |
| Delay | Predictable | Variable |
| Efficiency | Wasteful when idle | High for bursty traffic |
| Example | Traditional telephone | Internet |

Packet switching can be **datagram** (independent packets, IP) or **virtual circuit** (pre-set logical path, MPLS).

**🟠 TL;DR:** Circuit reserves; packet shares.

**🟣 Key mappings:**

- `Circuit` → guarantee
- `Packet` → efficiency
- `Store-and-forward` → packet switching

---

### 🔵 Q47: Explain unicast, broadcast, multicast and anycast.

**🟢 Polished answer:**

| Type | Delivery | Example |
|---|---|---|
| Unicast | One to one | Web request |
| Broadcast | One to all on the subnet | ARP, DHCP Discover |
| Multicast | One to a subscribed group | IPTV, routing updates |
| Anycast | One to the nearest of many | DNS root servers, CDNs |

With anycast, multiple locations announce the **same IP**, and routing picks one (nearest in routing terms, not always geographically).

**🟠 TL;DR:** One, all, group, or nearest.

**🟣 Key mappings:**

- `Multicast` → 224.0.0.0/4
- `Anycast` → BGP
- `IPv6` → no broadcast

---

### 🔵 Q48: Explain error detection: parity, checksum and CRC.

**🟢 Polished answer:**

- **Parity:** one extra bit makes the count of 1s even or odd. Detects any odd number of bit errors.
- **Checksum:** sum of words in one's complement; used by IPv4 header, TCP and UDP.
- **CRC:** polynomial division; very good at burst errors; used by Ethernet.

**CRC example** (data `1101`, generator `1011`)

1. Append 3 zeros: `1101000`
2. XOR-divide by `1011` → remainder `001`
3. Transmit `1101001`
4. Receiver divides again; a zero remainder means no error detected.

**🔴 Trap:** These detect accidental errors, not deliberate tampering. Use HMAC or signatures for that.

**🟠 TL;DR:** CRC is the strongest of the three.

**🟣 Key mappings:**

- `Ethernet` → CRC-32
- `TCP / UDP` → checksum
- `Parity` → simplest

---

### 🔵 Q49: Compare Stop-and-Wait, Go-Back-N and Selective Repeat.

**🟢 Polished answer:**

| | Stop-and-Wait | Go-Back-N | Selective Repeat |
|---|---|---|---|
| Sender window | 1 | N | N |
| Receiver window | 1 | 1 | N |
| On loss | Resend one | Resend lost and all after | Resend only lost |
| ACK | Per frame | Cumulative | Individual |
| Max window (m-bit sequence) | 1 | `2^m − 1` | `2^(m−1)` |

**Stop-and-Wait efficiency**

```text
Efficiency = 1 / (1 + 2a),  where a = propagation delay / transmission delay
```

TCP is a **hybrid**: cumulative ACKs like Go-Back-N, plus SACK like Selective Repeat.

**🟠 TL;DR:** More buffering gives fewer retransmissions.

**🟣 Key mappings:**

- `GBN` → simple receiver
- `SR` → efficient on lossy links
- `ARQ` → retransmit on failure

---

### 🔵 Q50: How do you handle timeouts and retries safely in a distributed system?

**🟢 Polished answer:**

The network can fail after a server has done the work but before the reply arrives, so the client cannot know the outcome.

1. **Set timeouts** for connect, read and the overall deadline.
2. **Retry only transient failures** (connection errors, 502, 503, 504, 429).
3. Use **exponential backoff with jitter** to avoid synchronized retry storms.
4. Cap attempts and use a **retry budget**.
5. Make operations **idempotent**, using idempotency keys.
6. Add a **circuit breaker** to stop calling a failing dependency.

```text
delay = random(0, min(cap, base × 2^attempt))
```

**🔴 Trap:** Retrying at every layer multiplies load: 3 attempts at each of 3 layers can become 27 calls.

**🟠 TL;DR:** Timeout, back off with jitter, and retry only what is safe.

**🟣 Key mappings:**

- `Jitter` → spreads load
- `Idempotency key` → safe retry
- `Circuit breaker` → fail fast

---

# 🧩 TOP 100: Depth and Follow-ups (Q51 to Q100)

---

### 🔵 Q51: What is I/O multiplexing? Compare select, poll and epoll.

**🟢 Polished answer:**

It lets one thread watch many sockets and act only on those that are ready.

| | select | poll | epoll (Linux) |
|---|---|---|---|
| Descriptor limit | `FD_SETSIZE`, commonly 1024 | No fixed limit | No fixed limit |
| Cost per wait | Scans all | Scans all | Scales with ready events |
| Interest list | Passed every call | Passed every call | Kept in kernel |

This addresses the **C10K problem**: thread-per-connection wastes memory and context switches. Nginx, Redis and Node.js use event loops. BSD and macOS use `kqueue`.

**Level-triggered** notifies while data remains; **edge-triggered** notifies on changes, so you must drain the socket.

**🟠 TL;DR:** epoll handles many mostly idle connections efficiently.

**🟣 Key mappings:**

- `Event loop` → one thread, many sockets
- `epoll` → Linux
- `kqueue` → BSD / macOS

---

### 🔵 Q52: What happens in the TCP SYN queue and accept queue?

**🟢 Polished answer:**

Linux uses two queues for a listening socket:

1. **SYN queue:** half-open connections that received SYN.
2. **Accept queue:** completed handshakes waiting for `accept()`.

The `backlog` argument of `listen()` limits the accept queue (capped by `somaxconn`). If the application accepts too slowly, the queue overflows and new connections are dropped or delayed.

**🟠 TL;DR:** The kernel completes handshakes before your app calls `accept()`.

**🟣 Key mappings:**

- `SYN_RECV` → SYN queue
- `ESTABLISHED, not accepted` → accept queue
- `backlog` → queue limit

---

### 🔵 Q53: What is the difference between TCP keepalive and HTTP keep-alive?

**🟢 Polished answer:**

- **HTTP keep-alive:** reuse one TCP connection for several requests.
- **TCP keepalive:** the OS sends probes on an idle connection to check the peer is still there (Linux default idle time is 2 hours).

Real applications often add **application heartbeats** (WebSocket ping/pong) because NATs and load balancers drop idle connections.

**🟠 TL;DR:** One is for reuse, the other for liveness.

**🟣 Key mappings:**

- `HTTP` → performance
- `TCP` → dead peer detection
- `Heartbeat` → application health

---

### 🔵 Q54: Compare API gateway, load balancer and reverse proxy.

**🟢 Polished answer:**

| Component | Main job |
|---|---|
| Reverse proxy | Front servers: TLS, caching, forwarding |
| Load balancer | Spread load and route around failures |
| API gateway | Manage APIs: auth, rate limits, routing, versioning, aggregation |

One product may do all three. A **service mesh** (sidecar proxies) handles **service-to-service** traffic, while a gateway handles traffic entering the system.

**🟠 TL;DR:** Overlapping tools with different focus.

**🟣 Key mappings:**

- `North-south` → gateway
- `East-west` → service mesh
- `Service discovery` → find healthy instances

---

### 🔵 Q55: Explain OAuth 2.0 and OpenID Connect.

**🟢 Polished answer:**

**OAuth 2.0** is for **delegated authorization**: an app gets limited access without your password. **OpenID Connect** adds **authentication** on top with an **ID token**.

**Authorization Code flow with PKCE**

1. App redirects the user to the authorization server with a code challenge.
2. User logs in and consents.
3. App receives a short-lived **code**.
4. App exchanges the code and code verifier for tokens.
5. App calls the API with the **access token**.

**🟠 TL;DR:** OAuth says what you may do; OIDC says who you are.

**🟣 Key mappings:**

- `Access token` → API
- `ID token` → identity
- `Refresh token` → renew
- `PKCE` → protects the code

---

### 🔵 Q56: What is mutual TLS (mTLS)?

**🟢 Polished answer:**

In normal TLS only the server presents a certificate. In **mTLS**, the client also presents one and proves it holds the private key. It is common between microservices and in zero-trust networks. The main cost is issuing and rotating certificates, which service meshes often automate.

**🟠 TL;DR:** Both sides authenticate each other.

**🟣 Key mappings:**

- `TLS` → server identity
- `mTLS` → both identities
- `Service mesh` → automatic rotation

---

### 🔵 Q57: What are HSTS and other important security headers?

**🟢 Polished answer:**

| Header | Protects against |
|---|---|
| `Strict-Transport-Security` | Downgrade to HTTP |
| `Content-Security-Policy` | Script injection |
| `X-Content-Type-Options: nosniff` | MIME sniffing |
| `frame-ancestors` (CSP) / `X-Frame-Options` | Clickjacking |
| `Referrer-Policy` | URL leakage |

HSTS only takes effect after it is seen over HTTPS, unless the domain is on the **preload list**.

**🟠 TL;DR:** Security headers tell the browser to be stricter.

**🟣 Key mappings:**

- `HSTS` → HTTPS only
- `CSP` → allowed sources

---

### 🔵 Q58: What are DNS spoofing and cache poisoning? What are DNSSEC, DoH and DoT?

**🟢 Polished answer:**

**Cache poisoning** inserts a false record into a resolver, sending users to the wrong IP. Source port randomization makes it harder.

- **DNSSEC:** signs records, giving authenticity and integrity, **not** privacy.
- **DoT:** DNS over TLS (port 853), encrypted.
- **DoH:** DNS over HTTPS (port 443), encrypted.

**🟠 TL;DR:** DNSSEC proves the answer; DoH and DoT hide the question in transit.

**🟣 Key mappings:**

- `DNSSEC` → integrity
- `DoH / DoT` → privacy to the resolver

---

### 🔵 Q59: What is ARP spoofing?

**🟢 Polished answer:**

ARP has no authentication. An attacker on the LAN sends fake replies mapping the gateway's IP to the attacker's MAC, so victims send traffic through the attacker.

**Defences:** Dynamic ARP Inspection with DHCP snooping, port security, segmentation, and end-to-end encryption such as TLS.

**🟠 TL;DR:** Fake ARP replies create a LAN man-in-the-middle.

**🟣 Key mappings:**

- `ARP` → no authentication
- `DAI` → validates ARP
- `TLS` → protects content

---

### 🔵 Q60: Describe the TCP header and its flags.

**🟢 Polished answer:**

The header is 20 to 60 bytes: source port, destination port, sequence number, ACK number, data offset, flags, window size, checksum, urgent pointer and options.

| Flag | Meaning |
|---|---|
| SYN | Start connection |
| ACK | Acknowledgment field valid |
| FIN | Finished sending |
| RST | Reset |
| PSH | Deliver promptly |
| URG | Urgent data |
| ECE, CWR | Congestion notification |

**Options:** MSS, window scale, SACK permitted, timestamps.

**🟠 TL;DR:** Ports, sequencing, flags and window are the essentials.

**🟣 Key mappings:**

- `Sequence` → byte position
- `Window` → flow control
- `Window scale` → large BDP

---

### 🔵 Q61: Describe the UDP header. How would you build reliability over UDP?

**🟢 Polished answer:**

The header is 8 bytes, four 16-bit fields: source port, destination port, length and checksum. The checksum is optional in IPv4 and generally mandatory in IPv6.

**To add reliability:** sequence numbers, ACKs, retransmission timers, duplicate detection, congestion control, and a payload size below the path MTU. In production, prefer an existing protocol such as QUIC.

**🟠 TL;DR:** UDP gives ports and a checksum; the rest is up to you.

**🟣 Key mappings:**

- `8 bytes` → header
- `Seq + ACK + timer` → reliability

---

### 🔵 Q62: What are the important IPv4 header fields? What is TTL?

**🟢 Polished answer:**

Key fields: version, header length, DSCP/ECN, total length, identification, flags, fragment offset, **TTL**, protocol, header checksum, source and destination IP.

**TTL** is reduced by each router. At zero the packet is dropped and ICMP Time Exceeded is sent, which stops routing loops.

**Protocol numbers:** ICMP = 1, TCP = 6, UDP = 17.

**🟠 TL;DR:** TTL is a hop limit.

**🟣 Key mappings:**

- `TTL` → loop protection
- `Protocol` → upper layer
- `ID + offset` → fragments

---

### 🔵 Q63: What are the four types of network delay? Give an example.

**🟢 Polished answer:**

| Delay | Meaning |
|---|---|
| Transmission | Time to push all bits onto the link: size / bandwidth |
| Propagation | Time to travel: distance / speed |
| Queuing | Waiting in buffers |
| Processing | Header checks and lookup |

**Example:** 1,500-byte packet, 10 Mbps link, 2,000 km, signal speed 200,000,000 m/s.

```text
Transmission = 12,000 bits / 10,000,000 bps = 1.2 ms
Propagation  = 2,000,000 m / 200,000,000 m/s = 10 ms
Total (ignoring queuing and processing) = 11.2 ms
```

**🟠 TL;DR:** Transmission depends on size; propagation on distance.

**🟣 Key mappings:**

- `More bandwidth` → less transmission delay
- `Closer server` → less propagation delay
- `Congestion` → queuing delay

---

### 🔵 Q64: What are the special IP addresses? How is 127.0.0.1 different from 0.0.0.0?

**🟢 Polished answer:**

| Address | Meaning |
|---|---|
| `127.0.0.0/8` | Loopback, stays on the host |
| `0.0.0.0` | As a bind address: all IPv4 interfaces |
| `255.255.255.255` | Limited broadcast |
| `169.254.0.0/16` | Link-local |
| `100.64.0.0/10` | Carrier-grade NAT |
| `224.0.0.0/4` | Multicast |

A server bound to `127.0.0.1` is reachable only locally. Binding to `0.0.0.0` exposes it on every interface. This is a classic Docker port problem.

**🟠 TL;DR:** 127.0.0.1 is "only me"; binding 0.0.0.0 is "every interface".

**🟣 Key mappings:**

- `localhost` → loopback
- `0.0.0.0/0` → default route
- `169.254` → self-assigned

---

### 🔵 Q65: What are VLSM and supernetting?

**🟢 Polished answer:**

**VLSM** uses different prefix lengths inside one network to match each need. Allocate the largest first.

For `192.168.1.0/24` needing 100, 50, 25 and 2 hosts:

| Need | Subnet | Usable |
|---|---|---|
| 100 | 192.168.1.0/25 | 126 |
| 50 | 192.168.1.128/26 | 62 |
| 25 | 192.168.1.192/27 | 30 |
| 2 | 192.168.1.224/30 | 2 |

**Supernetting (aggregation)** combines networks: `192.168.0.0/24` through `192.168.3.0/24` becomes `192.168.0.0/22`, which shrinks routing tables.

**🟠 TL;DR:** VLSM splits efficiently; supernetting summarizes.

**🟣 Key mappings:**

- `Longer prefix` → smaller network
- `Shorter prefix` → larger block

---

### 🔵 Q66: How do IPv4 and IPv6 coexist during transition?

**🟢 Polished answer:**

- **Dual stack:** devices run both.
- **Tunneling:** IPv6 carried inside IPv4, or the reverse.
- **Translation:** NAT64 with DNS64 lets IPv6-only clients reach IPv4 servers.

Clients use **Happy Eyeballs**: try both quickly and use whichever connects first, preferring IPv6.

**🟠 TL;DR:** Dual stack, tunnel or translate.

**🟣 Key mappings:**

- `Dual stack` → both
- `Tunnel` → encapsulate
- `NAT64` → translate

---

### 🔵 Q67: What is a VPC? Compare security groups and network ACLs.

**🟢 Polished answer:**

A **Virtual Private Cloud** is an isolated virtual network with subnets, route tables and gateways. Public subnets route to an internet gateway; private subnets usually reach out through a NAT gateway.

In AWS:

| | Security group | Network ACL |
|---|---|---|
| Level | Instance / interface | Subnet |
| State | Stateful | Stateless |
| Rules | Allow only | Allow and deny |
| Evaluation | All rules | In number order |

**🟠 TL;DR:** Security groups guard instances; NACLs guard subnets.

**🟣 Key mappings:**

- `Public subnet` → internet gateway
- `Private subnet` → NAT gateway
- `Stateful` → replies allowed

---

### 🔵 Q68: What is port forwarding?

**🟢 Polished answer:**

It maps a port on a public-facing device to a host and port inside the network, for example router `:8080` → `192.168.1.20:80`.

**SSH tunneling** is related:

```text
ssh -L 5432:db.internal:5432 user@bastion
```

Connections to local port 5432 now reach the private database through the bastion.

**🟠 TL;DR:** Forward traffic from a reachable port to an otherwise hidden service.

**🟣 Key mappings:**

- `-L` → local forward
- `-R` → remote forward
- `-D` → SOCKS proxy

---

### 🔵 Q69: What is NAT traversal? Explain STUN, TURN, ICE and WebRTC.

**🟢 Polished answer:**

Peers behind NAT cannot easily connect directly.

- **STUN:** tells a peer its public IP and port.
- **TURN:** relays traffic when a direct path fails.
- **ICE:** tries candidate paths and picks a working one.
- **WebRTC:** browser real-time audio, video and data using ICE, with a separate **signaling** channel you provide.

**🟠 TL;DR:** Try direct first, relay if needed.

**🟣 Key mappings:**

- `STUN` → discover
- `TURN` → relay
- `ICE` → choose path
- `Hole punching` → open NAT mappings

---

### 🔵 Q70: Compare client-server and peer-to-peer architectures.

**🟢 Polished answer:**

| | Client-server | Peer-to-peer |
|---|---|---|
| Roles | Fixed | Each node is both |
| Control | Central | Distributed |
| Scaling | Add servers | Capacity grows with peers |
| Challenges | Cost, bottleneck | Discovery, churn, trust |

P2P systems often use a **DHT** (distributed hash table) to find data. BitTorrent is the classic example.

**🟠 TL;DR:** Central control versus shared capacity.

**🟣 Key mappings:**

- `Web` → client-server
- `BitTorrent` → P2P
- `DHT` → decentralized lookup

---

### 🔵 Q71: What is the difference between URI, URL and URN?

**🟢 Polished answer:**

A **URI** identifies a resource. A **URL** is a URI that says how to locate it. A **URN** is a URI that names it persistently, such as `urn:isbn:9780132856201`.

```text
https://user@example.com:443/path?id=5#section
scheme  userinfo  host    port path  query  fragment
```

The **fragment** is not sent to the server.

**🟠 TL;DR:** Every URL and URN is a URI.

**🟣 Key mappings:**

- `URL` → location
- `URN` → name
- `#fragment` → client only

---

### 🔵 Q72: Explain important HTTP headers, compression, chunked transfer and range requests.

**🟢 Polished answer:**

- **Common headers:** `Host`, `Content-Type`, `Content-Length`, `Authorization`, `Accept`, `User-Agent`, `Cookie`.
- **Compression:** client sends `Accept-Encoding`; server replies with `Content-Encoding` (gzip, br, zstd).
- **Chunked transfer (HTTP/1.1):** `Transfer-Encoding: chunked` sends a body of unknown length in pieces.
- **Range requests:** `Range: bytes=1000-` gets **206 Partial Content**, enabling resume and video seeking.

**🔴 Trap:** Disagreement between proxies over `Content-Length` and `Transfer-Encoding` enables **request smuggling**.

**🟠 TL;DR:** Headers describe the message and control how it travels.

**🟣 Key mappings:**

- `206` → partial
- `br / gzip` → smaller body
- `chunked` → streaming

---

### 🔵 Q73: How does video streaming work (HLS / DASH)?

**🟢 Polished answer:**

Video is encoded at several bitrates and cut into short **segments**. A **manifest** lists them. The player downloads segments over HTTP and switches quality based on bandwidth and buffer level (**adaptive bitrate**). CDNs cache the segments.

For sub-second interaction, **WebRTC** is preferred because HTTP streaming buffers several seconds (low-latency variants reduce this).

**🟠 TL;DR:** Small cacheable chunks, quality chosen by the client.

**🟣 Key mappings:**

- `Manifest` → playlist
- `ABR` → quality switching
- `CDN` → scale

---

### 🔵 Q74: Compare SSH and Telnet. How does SSH authentication work?

**🟢 Polished answer:**

**Telnet** (port 23) is plaintext. **SSH** (port 22) is encrypted and authenticated.

**Key-based login:** the public key is stored on the server; the client signs a session-bound challenge with its private key, which never leaves the client. The client also checks the **server's host key** to detect impersonation.

**🟠 TL;DR:** Use SSH with keys; never Telnet for administration.

**🟣 Key mappings:**

- `authorized_keys` → server side
- `known_hosts` → client side

---

### 🔵 Q75: What is a VLAN?

**🟢 Polished answer:**

A **Virtual LAN** splits one physical switched network into several logical broadcast domains, for example HR, engineering and guests.

- **Access port:** belongs to one VLAN.
- **Trunk port:** carries many VLANs, tagged with **IEEE 802.1Q** (12-bit VLAN ID).
- Traffic between VLANs needs a router or Layer 3 switch.

Cloud overlays use **VXLAN** for far more segments (24-bit ID).

**🟠 TL;DR:** Logical segmentation on shared hardware.

**🟣 Key mappings:**

- `802.1Q` → tag
- `Trunk` → many VLANs
- `VLAN` → one broadcast domain

---

### 🔵 Q76: What is the difference between a collision domain and a broadcast domain?

**🟢 Polished answer:**

A **collision domain** is where simultaneous transmissions can collide. A **broadcast domain** is where a broadcast frame reaches everyone.

| Device | Collision domains | Broadcast domains |
|---|---|---|
| Hub | One | One |
| Switch | One per port | One per VLAN |
| Router | One per interface | One per interface |

**🟠 TL;DR:** Switches split collisions; routers and VLANs split broadcasts.

**🟣 Key mappings:**

- `Switch` → collision separation
- `Router / VLAN` → broadcast separation

---

### 🔵 Q77: What is the Spanning Tree Protocol?

**🟢 Polished answer:**

Redundant switch links create loops, and Ethernet frames have no TTL, so broadcasts circulate forever (**broadcast storm**). **STP** elects a **root bridge** and blocks redundant paths, re-enabling them if a link fails. **RSTP** converges much faster.

**🟠 TL;DR:** Redundant cables, loop-free logical tree.

**🟣 Key mappings:**

- `STP` → Layer 2 loops
- `Root bridge` → tree root
- `RSTP` → faster recovery

---

### 🔵 Q78: Compare CSMA/CD and CSMA/CA.

**🟢 Polished answer:**

**CSMA:** listen before transmitting.

- **CD (collision detection):** classic shared Ethernet. Detect a collision, stop, and retry after binary exponential backoff.
- **CA (collision avoidance):** Wi-Fi. Wait a random backoff, optionally use RTS/CTS, and expect an ACK.

Wi-Fi cannot reliably detect collisions while transmitting, and suffers the **hidden node problem**. Modern full-duplex switched Ethernet does not need CSMA/CD.

**🟠 TL;DR:** Wired detects; wireless avoids.

**🟣 Key mappings:**

- `802.3` → CSMA/CD
- `802.11` → CSMA/CA
- `RTS/CTS` → hidden node

---

### 🔵 Q79: Describe the Ethernet frame format.

**🟢 Polished answer:**

| Field | Bytes |
|---|---|
| Preamble + start delimiter | 7 + 1 |
| Destination MAC | 6 |
| Source MAC | 6 |
| EtherType / length | 2 |
| Payload | 46 to 1500 |
| Frame check sequence (CRC) | 4 |

The minimum frame is **64 bytes** (excluding preamble), historically so a sender could detect a collision while still transmitting. A VLAN tag adds 4 bytes.

**🟠 TL;DR:** Addresses, type, data, CRC.

**🟣 Key mappings:**

- `0x0800` → IPv4
- `0x0806` → ARP
- `0x86DD` → IPv6

---

### 🔵 Q80: What is framing? Explain byte stuffing and bit stuffing.

**🟢 Polished answer:**

Framing marks where each frame begins and ends in a bit stream.

- **Byte stuffing:** insert an escape byte before any data byte that looks like a flag or escape.
- **Bit stuffing:** with flag `01111110` (HDLC), insert a `0` after five consecutive `1`s; the receiver removes it.

**🟠 TL;DR:** Stuffing stops data being mistaken for a delimiter.

**🟣 Key mappings:**

- `PPP` → byte stuffing
- `HDLC` → bit stuffing

---

### 🔵 Q81: How does Hamming code detect and correct errors?

**🟢 Polished answer:**

Parity bits sit at positions 1, 2, 4 and so on, each covering a specific set of positions. The number of parity bits r for m data bits must satisfy `2^r >= m + r + 1`.

**Example: Hamming (7,4), data 1011, even parity**

```text
Position:  1  2  3  4  5  6  7
Bit:       0  1  1  0  0  1  1     (positions 1, 2, 4 are parity)
```

If position 5 flips, the recomputed checks give the binary number `101` = 5, which points to the bad bit. Flip it back.

**🟠 TL;DR:** Hamming code corrects any single-bit error.

**🟣 Key mappings:**

- `Syndrome` → error position
- `Distance 3` → correct 1 bit
- `ECC memory` → related idea

---

### 🔵 Q82: Explain pure ALOHA and slotted ALOHA.

**🟢 Polished answer:**

- **Pure ALOHA:** send whenever ready; on collision, wait a random time. Maximum efficiency about **18.4%**.
- **Slotted ALOHA:** send only at slot boundaries, halving the vulnerable period. Maximum about **36.8%**.

**🟠 TL;DR:** Time slots double efficiency.

**🟣 Key mappings:**

- `Pure` → 1 / (2e)
- `Slotted` → 1 / e

---

### 🔵 Q83: What is multiplexing? Compare FDM, TDM, WDM and CDMA.

**🟢 Polished answer:**

Multiplexing shares one medium among several signals.

| Method | Divides by | Example |
|---|---|---|
| FDM | Frequency | Radio, TV |
| TDM | Time slots | Digital telephony |
| WDM | Light wavelength | Optical fiber |
| CDMA | Unique codes | Some cellular systems |

In the transport layer, multiplexing means many applications share one network connection using **ports**.

**🟠 TL;DR:** Share by frequency, time, wavelength or code.

**🟣 Key mappings:**

- `FDM` → frequency
- `TDM` → time
- `WDM` → light

---

### 🔵 Q84: What are the transmission modes and transmission media?

**🟢 Polished answer:**

**Modes**

- **Simplex:** one direction (broadcast radio).
- **Half duplex:** both directions, one at a time (walkie-talkie).
- **Full duplex:** both at once (phone, modern Ethernet).

**Media**

- **Guided:** twisted pair (cheap), coaxial (better shielding), fiber (high bandwidth, long distance, immune to electromagnetic interference).
- **Unguided:** radio, microwave, infrared, satellite.

**🟠 TL;DR:** Fiber for distance and speed; wireless for mobility.

**🟣 Key mappings:**

- `Simplex → Half → Full`
- `Guided` → cable
- `Unguided` → air

---

### 🔵 Q85: Explain common network topologies.

**🟢 Polished answer:**

| Topology | Strength | Weakness |
|---|---|---|
| Bus | Little cabling | Backbone failure stops all |
| Star | Easy to manage | Centre is a single point of failure |
| Ring | Orderly access | One break can disrupt |
| Mesh | Highly redundant | Expensive |
| Tree | Scales hierarchically | Depends on upper nodes |

A full mesh of n nodes needs `n × (n − 1) / 2` links. Data centres often use **spine-leaf** designs.

**🟠 TL;DR:** Star is common; mesh is resilient.

**🟣 Key mappings:**

- `LAN` → star
- `Backbone` → partial mesh

---

### 🔵 Q86: What are PAN, LAN, MAN and WAN?

**🟢 Polished answer:**

- **PAN:** around a person (Bluetooth).
- **LAN:** home, office or building.
- **MAN:** city.
- **WAN:** countries and continents; the internet is the largest.

**🟠 TL;DR:** Classified mainly by geographic reach.

**🟣 Key mappings:**

- `PAN → LAN → MAN → WAN`

---

### 🔵 Q87: How does Wi-Fi work, and how do WPA2 and WPA3 differ?

**🟢 Polished answer:**

Devices associate with an **access point** that advertises an **SSID**, using IEEE 802.11 on the 2.4, 5 or 6 GHz bands. Lower frequencies reach farther; higher ones offer more capacity.

- **WPA2-Personal:** four-way handshake with a pre-shared key; captured handshakes allow offline password guessing.
- **WPA3-Personal:** uses **SAE**, which resists offline guessing and provides forward secrecy.

**🟠 TL;DR:** Prefer WPA3 with a strong password.

**🟣 Key mappings:**

- `SSID` → network name
- `PSK` → WPA2
- `SAE` → WPA3

---

### 🔵 Q88: Explain forwarding vs routing (data plane vs control plane).

**🟢 Polished answer:**

- **Routing (control plane):** builds the routing table using protocols.
- **Forwarding (data plane):** moves each packet to the correct output using that table, usually in hardware (ASIC, TCAM).

**🟠 TL;DR:** Routing decides; forwarding executes.

**🟣 Key mappings:**

- `RIB` → routing information
- `FIB` → forwarding table

---

### 🔵 Q89: What is Software-Defined Networking (SDN)?

**🟢 Polished answer:**

SDN **separates the control plane from the data plane**. A logically centralized controller programs switches through APIs such as OpenFlow or gRPC-based interfaces. It enables automation and is widely used in cloud virtual networks.

**🟠 TL;DR:** Centralized software control of the network.

**🟣 Key mappings:**

- `Controller` → decisions
- `Switches` → forwarding
- `Northbound API` → applications

---

### 🔵 Q90: What is the count-to-infinity problem?

**🟢 Polished answer:**

In distance vector routing, after a link fails, neighbours may keep learning stale routes from each other, increasing the metric step by step.

**Mitigations:** define a maximum (RIP uses 16), **split horizon**, **poison reverse**, hold-down timers and triggered updates.

**🟠 TL;DR:** Stale information loops between neighbours.

**🟣 Key mappings:**

- `Split horizon` → do not advertise back
- `Poison reverse` → advertise back as infinite

---

### 🔵 Q91: What is MPLS?

**🟢 Polished answer:**

**Multiprotocol Label Switching** forwards packets using short labels along pre-established paths instead of a full IP lookup at each hop. Providers use it for traffic engineering and private WAN services. It does **not** encrypt by itself.

**🟠 TL;DR:** Label-based forwarding, often called "layer 2.5".

**🟣 Key mappings:**

- `Label push → swap → pop`
- `LSP` → label path

---

### 🔵 Q92: What is Quality of Service (QoS)?

**🟢 Polished answer:**

QoS manages latency, jitter, loss and bandwidth for different traffic. Steps: **classify and mark** (DSCP), **queue and prioritize**, then **shape** or **police**. Voice gets priority over bulk backups.

**🟠 TL;DR:** Give important traffic better treatment under congestion.

**🟣 Key mappings:**

- `Shaping` → delay excess
- `Policing` → drop or remark excess

---

### 🔵 Q93: What is IGMP and how does multicast work?

**🟢 Polished answer:**

Hosts use **IGMP** to join or leave IPv4 multicast groups. Routers build distribution trees (commonly with **PIM**), and packets are duplicated only where paths branch. IPv6 uses **MLD**.

**🟠 TL;DR:** Send once, deliver to subscribers.

**🟣 Key mappings:**

- `IGMP` → group membership
- `PIM` → multicast routing

---

### 🔵 Q94: What is IPsec? Explain transport and tunnel modes.

**🟢 Polished answer:**

IPsec secures traffic at the network layer.

- **AH:** integrity and authentication, no encryption.
- **ESP:** encryption plus integrity.
- **IKE:** negotiates keys.
- **Transport mode:** protects the payload, keeping the original IP header.
- **Tunnel mode:** protects the whole packet inside a new one; used in VPNs.

**🟠 TL;DR:** ESP in tunnel mode is the typical VPN setup.

**🟣 Key mappings:**

- `ESP` → encrypt
- `IKE` → keys
- `Tunnel` → gateway to gateway

---

### 🔵 Q95: What is the difference between IDS and IPS?

**🟢 Polished answer:**

An **IDS** monitors and alerts. An **IPS** sits **inline** and can block. Detection may be **signature-based** (known attacks) or **anomaly-based** (unusual behaviour, with more false positives).

**🟠 TL;DR:** IDS watches; IPS stops.

**🟣 Key mappings:**

- `IDS` → out of band
- `IPS` → inline

---

### 🔵 Q96: What is Zero Trust networking?

**🟢 Polished answer:**

Never trust a request only because it comes from inside the network. **Verify every request** using identity and device posture, grant **least privilege**, segment finely, encrypt everywhere and monitor continuously.

**🟠 TL;DR:** Never trust, always verify.

**🟣 Key mappings:**

- `Identity` → new perimeter
- `mTLS` → service identity
- `Micro-segmentation` → limit spread

---

### 🔵 Q97: What is NTP and why does time synchronization matter?

**🟢 Polished answer:**

**Network Time Protocol** (UDP 123) synchronizes clocks through a hierarchy of **strata**, estimating network delay to correct offset. Accurate time matters for certificate validation, token expiry, log correlation and distributed systems.

**🔴 Trap:** Do not measure durations with the wall clock; use a **monotonic clock**.

**🟠 TL;DR:** NTP keeps clocks close, not perfect.

**🟣 Key mappings:**

- `Stratum` → distance from reference clock
- `Clock skew` → auth and ordering bugs

---

### 🔵 Q98: What is SNMP?

**🟢 Polished answer:**

**Simple Network Management Protocol** monitors network devices. A **manager** polls **agents** (UDP 161), values are organized in a **MIB**, and agents send **traps** (UDP 162). Use **SNMPv3** for authentication and encryption.

**🟠 TL;DR:** Standard monitoring of network equipment.

**🟣 Key mappings:**

- `MIB` → data catalogue
- `Trap` → agent alert

---

### 🔵 Q99: What is silly window syndrome?

**🟢 Polished answer:**

TCP ends up sending tiny segments, so headers dominate. It happens when the sender writes small pieces or the receiver frees buffer a few bytes at a time.

- **Sender fix:** Nagle's algorithm.
- **Receiver fix:** Clark's solution: do not advertise a small window; wait until space for a full segment or half the buffer is free.

**🟠 TL;DR:** Avoid sending or advertising tiny amounts.

**🟣 Key mappings:**

- `Sender side` → Nagle
- `Receiver side` → Clark

---

### 🔵 Q100: What are modulation and line encoding?

**🟢 Polished answer:**

- **Line encoding:** turns bits into digital signals (NRZ, Manchester). Manchester has a transition in every bit, which helps clock synchronization.
- **Modulation:** places data on an analog carrier by changing amplitude (ASK), frequency (FSK), phase (PSK) or both amplitude and phase (QAM).

**Bit rate vs baud:** bit rate = baud × bits per symbol.

**🟠 TL;DR:** Encoding and modulation turn bits into physical signals.

**🟣 Key mappings:**

- `Manchester` → self-clocking
- `QAM` → more bits per symbol

---

## 📌 Last-Minute Revision Sheet

| Topic | Remember |
|---|---|
| Layers | L2 = MAC, L3 = IP, L4 = port |
| TCP open / close | 3 steps / 4 steps |
| Headers | IPv4 20 to 60 bytes, IPv6 40, TCP 20 to 60, UDP 8 |
| Ethernet | MTU 1500, typical IPv4 MSS 1460 |
| Ports | SSH 22, DNS 53, HTTP 80, HTTPS 443 |
| Subnet hosts | `2^(32 − prefix) − 2` |
| HTTP versions | 1.1 keep-alive, 2 multiplexing, 3 QUIC |

**Good luck with your interviews! 🚀**

# P3-07 — Second Rotating C2

| Field | Value |
|-------|-------|
| Challenge Name | P3-07 - Second Rotating C2 |
| Category | Network Forensics / C2 Detection |
| Difficulty | Medium |
| Points | 993 |
| Solved By | Jan |
| Date and Time | 2026-12-14 |

---

## KNOW — Research

**Objective.** Identify the second distinct rotating C2 (Command and Control) hostname, its destination IPv4 address, and the URI path used for communication. Submit as `CTK{hostname|IPv4|URI}`.

**Background.** A rotating C2 is a technique where malware cycles through multiple hostnames or IP addresses to communicate with its command server. This makes it harder to block — if a defender blacklists one domain, the malware switches to the next. Attackers use DNS rotation, domain generation algorithms (DGAs), or preconfigured hostname lists to keep the C2 channel alive.

In network forensics, rotating C2 traffic stands out because you see HTTP requests to multiple different hostnames that share the same URI path, beaconing interval, or response pattern. The "second" rotating C2 means there are at least two separate C2 channels, each using its own set of hostnames and IPs.

**References.**
- Security Onion Hunt interface (Suricata alerts + Zeek HTTP logs)
- MITRE ATT&CK T1071.001 — Application Layer Protocol: Web Protocols
- MITRE ATT&CK T1568.002 — Dynamic Resolution: Domain Generation Algorithms

**Initial observations.** The challenge tags confirm this is HTTP-based C2 visible in Security Onion. Phase 3 traffic needs to be isolated by date. The challenge says "second distinct," meaning the first rotating C2 was identified in a prior challenge (or is visible in the same data).

---

## DO — Solution

### Step 1 — Set the time range to Phase 3

In Security Onion Hunt, set the time picker to the Phase 3 date window.

### Step 2 — Query Suricata for C2 and trojan alerts

```
event.module: suricata AND alert.category: "A Network Trojan was detected"
```

This surfaces any alerts where Suricata flagged known C2 traffic patterns.

### Step 3 — Query Zeek HTTP logs grouped by domain, IP, and URI

```
event.dataset: zeek.http | groupby url.domain destination.ip url.path
```

Look for:
- Domains with random or DGA-like names
- Multiple hostnames hitting the same destination IP (rotation)
- Repeated URI paths across different hostnames (shared C2 endpoint)

### Step 4 — Identify the two distinct C2 channels

Compare the grouped results. Each C2 channel will have:
- Its own set of rotating hostnames
- A destination IP
- A consistent URI path

The first C2 is the one identified in the prior challenge. The second is a different hostname/IP/URI combination with similar beaconing behavior.

### Step 5 — Extract the second C2's details

> **TODO:** Fill in after running the queries on Security Onion.

| Field | Value |
|-------|-------|
| Hostname | `TODO` |
| Destination IP | `TODO` |
| URI | `TODO` |

**Tools used.**

| Tool | Why you used it |
|------|----------------|
| Security Onion Hunt | Query and filter Suricata alerts and Zeek logs |
| Suricata | Detected known C2 signatures in network traffic |
| Zeek HTTP logs | Recorded full HTTP metadata including hostnames, IPs, and URIs |

**Flag.**

```
CTK{hostname|IPv4|URI}
```

> **TODO:** Replace with the actual flag once the hostname, IP, and URI are confirmed.

---

## LEARN — Defense

**Root cause.** The compromised workstation had malware installed that was configured to beacon out to multiple C2 servers using rotating hostnames. The HTTP protocol was used because it blends in with normal web traffic on port 80/443, making it harder to detect with basic firewall rules.

**Impact.** An active C2 channel gives an attacker full remote control of the compromised host. They can exfiltrate data, move laterally, deploy ransomware, or maintain persistent access. Multiple rotating C2 channels provide redundancy — blocking one does not stop the attacker.

**Recommended fix.**
- Block the identified C2 hostnames and IPs at the firewall and DNS resolver.
- Deploy DNS sinkholing for known malicious domains.
- Use TLS inspection to detect C2 traffic hidden inside HTTPS.
- Isolate the affected workstation and reimage it.

**Prevention.**
- DNS filtering that blocks newly registered domains and suspicious TLDs.
- Network monitoring with Suricata rules tuned for C2 beaconing patterns.
- Outbound proxy that restricts direct HTTP/HTTPS from workstations.
- EDR on endpoints to catch the malware before it phones home.
- Regular threat hunting in Zeek HTTP logs for unusual beaconing intervals and low-entropy URI paths.

**Lessons learned.** Rotating C2 is designed to survive takedowns, so a single block is never enough. The key is to identify the pattern — same URI, same beaconing interval, same User-Agent — across multiple hostnames. Grouping Zeek HTTP logs by URI path and destination IP is the fastest way to spot rotation in Security Onion.

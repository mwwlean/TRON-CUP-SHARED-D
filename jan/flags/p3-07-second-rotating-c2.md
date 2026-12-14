# Flag: P3-07 — Second Rotating C2

**Category:** Network Forensics / C2 Detection
**Points:** 993
**Solved by:** Jan
**Time:** 2026-12-14

## Flag

```
CTK{hostname|IPv4|URI}
```

> **TODO:** Replace with the actual flag once confirmed in Security Onion.

## How we got it

Queried Security Onion Zeek HTTP logs grouped by domain, destination IP, and URI path to identify the second distinct rotating C2 channel. The rotating hostnames shared a common destination IP and URI pattern.

Write-up: `../challenges/p3-07-second-rotating-c2.md`

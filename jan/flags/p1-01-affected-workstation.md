# Flag: P1-01 - Affected Workstation

**Category:** Forensics / Network Forensics
**Points:** 969
**Solved by:** Jan
**Time:** 2026-12-14

## Flag

```
CTK{10.9.11.135}
```

## How we got it

Filtered Suricata alerts in Security Onion Hunt to December 10, 2025. The only internal IP triggering suspicious alerts (DNS queries to `.cfd` TLD) was `10.9.11.135`. Confirmed with Zeek weird logs showing anomalous NetLogon auth from the same host.

Write-up: `../challenges/p1-01-affected-workstation.md`

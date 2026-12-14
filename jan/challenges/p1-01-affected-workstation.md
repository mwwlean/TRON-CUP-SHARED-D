# P1-01 — Affected Workstation

| Field | Value |
|-------|-------|
| Challenge Name | P1-01 - Affected Workstation |
| Category | Forensics / Network Forensics |
| Difficulty | Easy |
| Points | 969 |
| Solved By | Jan |
| Date and Time | 2026-12-14 |

---

## KNOW — Research

**Objective.** Identify the internal IPv4 address of the workstation responsible for the suspicious activity in Phase 1 (December 10, 2025).

**Background.** When investigating a network incident, the first step is identifying which internal host is the source of suspicious activity. In Security Onion, Suricata alerts and Zeek logs record source and destination IPs for every connection. By filtering alerts for the Phase 1 time window, we can find which internal IP triggered the most suspicious alerts.

**References.**
- Security Onion Hunt interface
- Suricata alert logs (`event.module: suricata`)
- Zeek connection logs (`event.dataset: zeek.conn`)

**Initial observations.** The scenario says Phase 1 covers December 10, 2025. We need to filter Security Onion data to that date and find the internal workstation that generated suspicious traffic.

---

## DO — Solution

### Step 1 — Set the date range

In Security Onion Hunt, set the time picker to:
- **Start:** `2025-12-10 00:00:00`
- **End:** `2025-12-11 00:00:00`

This isolates only Phase 1 traffic.

### Step 2 — Query Suricata alerts for Dec 10

In the Hunt query bar, enter:

```
event.module: suricata AND @timestamp: ["2025-12-10" TO "2025-12-11"]
```

**Result:** Two alerts appeared, both from the same source IP `10.9.11.135`:

| Time (UTC) | Source IP | Dest IP | Port | Alert |
|------------|-----------|---------|------|-------|
| 2025-12-10 09:00:00 | 10.9.11.135 | 10.9.11.2 | 53 | ET INFO Observed DNS Query to .cfd TLD |
| 2025-12-10 09:00:00 | 10.9.11.135 | 10.9.11.2 | 53 | ET INFO Observed DNS Query to .cfd TLD |

The `.cfd` TLD is known for hosting malicious domains. Both alerts originate from `10.9.11.135`.

### Step 3 — Confirm with Zeek weird logs

To further confirm, query Zeek weird (anomaly) logs:

```
event.dataset: zeek.weird AND source.ip: 10.9.11.135
```

**Result:** 6 events returned:

| Time | Source | Destination | Weird Type |
|------|--------|-------------|------------|
| 2025-12-10 09:00:45 | 10.9.11.135 | 10.9.11.2:49685 | netlogon_dce_rpc_auth_type |
| 2025-12-10 09:05:45 | 10.9.11.135 | 10.9.11.2:49685 | netlogon_dce_rpc_auth_type |
| 2025-12-10 09:08:56 | 10.9.11.135 | 10.9.11.2:49685 | netlogon_dce_rpc_auth_type |
| 2025-12-10 09:16:12 | 10.9.11.135 | 10.9.11.2:49685 | netlogon_dce_rpc_auth_type |
| 2025-12-10 09:16:14 | 10.9.11.135 | 10.9.11.2:49669 | netlogon_dce_rpc_auth_type |
| 2025-12-10 09:16:21 | 10.9.11.135 | 23.219.89.133:443 | window_recision |

The repeated `netlogon_dce_rpc_auth_type` anomalies show this workstation is making suspicious authentication attempts to the domain controller at `10.9.11.2`.

### Step 4 — Verify with grouped connection view

To see all connections from this host:

```
event.dataset: zeek.conn AND @timestamp: ["2025-12-10" TO "2025-12-11"] | groupby source.ip destination.ip destination.port
```

This confirms `10.9.11.135` is the only internal workstation generating suspicious outbound traffic on this date.

**Tools used.**

| Tool | Why you used it |
|------|----------------|
| Security Onion Hunt | Query Suricata alerts and Zeek logs |
| Suricata | Detected the suspicious .cfd DNS queries |
| Zeek | Logged anomalous NetLogon authentication and connections |

**Flag.**

```
CTK{10.9.11.135}
```

---

## LEARN — Defense

**Root cause.** The workstation at `10.9.11.135` was making DNS queries to domains on the `.cfd` TLD, which is heavily associated with phishing, malware distribution, and C2 infrastructure. It was also making anomalous NetLogon authentication requests to the domain controller.

**Impact.** A compromised workstation on the internal network can be used as a pivot point for lateral movement, data exfiltration, or further exploitation of domain infrastructure.

**Recommended fix.**
- Block DNS queries to known-malicious TLDs (`.cfd`, `.xyz`, `.top`, etc.) at the DNS resolver or firewall level.
- Monitor NetLogon authentication anomalies as potential indicators of credential abuse.
- Isolate the affected workstation for forensic investigation.

**Prevention.**
- DNS filtering and sinkholing of suspicious TLDs.
- Network segmentation to limit lateral movement.
- Endpoint detection and response (EDR) on all workstations.
- Alerting on Zeek weird logs for authentication anomalies.

**Lessons learned.** Sorting alerts by date and filtering to the investigation window quickly narrows down which host is involved. Suricata alerts give you the "what happened" and Zeek logs give you the "how it happened." Always cross-reference both.

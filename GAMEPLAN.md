# TRON CUP 2027 — Master Game Plan

---

## The System: How We Win

This isn't just about capturing flags. The KNOW-DO-LEARN framework means **documentation is part of the score**. A well-documented solve is worth more than a bare flag.

---

## Phase 0: Before Competition Day

### Team Prep (Do This First)

- [ ] **Fill in team rosters** — each team's `README.md`
- [ ] **Assign roles** in every team (Lead, Attacker, Analyst, Documenter)
- [ ] **Set up tools** — everyone installs and tests their toolkit
- [ ] **Practice the template** — do one mock write-up together
- [ ] **Clone this repo** — every team member has access
- [ ] **Test git workflow** — everyone can push/pull without issues
- [ ] **Review common vulnerabilities** — OWASP Top 10, common CTF patterns
- [ ] **Prepare cheatsheets** — save them in `shared/tools/`

### Role Breakdown

| Role | Responsibility | During Competition |
|------|---------------|--------------------|
| **Team Lead** | Strategy, time management, decides what to tackle next | Monitors scoreboard, allocates resources, calls time on stuck challenges |
| **Attacker** | Hands-on exploitation, finding vulnerabilities | Works the challenge, reports findings to documenter |
| **Analyst** | Research, reconnaissance, support | Gathers background info (KNOW), assists attacker, handles OSINT/forensics |
| **Documenter** | Write-ups, screenshots, evidence | Documents in real-time, ensures LEARN section is solid, manages flag log |

> If your team has fewer people, combine roles. Lead + Analyst and Attacker + Documenter works well for 2-person teams.

---

## Phase 1: Competition Start (First 15 Minutes)

**Don't touch any challenges yet.** Spend the first 15 minutes on recon.

1. **Survey all challenges** — read every description, note categories and points
2. **Categorize by difficulty** — which ones look solvable fast?
3. **Assign challenges** — each team member claims their first target
4. **Identify quick wins** — low-point challenges that can be solved in <10 minutes

### Priority Matrix

| Priority | Type | Why |
|----------|------|-----|
| **1st** | Easy challenges (low points) | Build momentum, get on the board fast |
| **2nd** | Medium challenges in your specialty | Play to your strengths |
| **3rd** | Hard challenges | Only after easy/medium are done or stuck |
| **Last** | Challenges nobody knows | Don't burn time guessing |

---

## Phase 2: Solve Loop (The Core Cycle)

For every challenge, run this loop:

```
┌─────────────────────────────────────────────┐
│                                             │
│   1. READ the challenge description         │
│   2. RESEARCH (KNOW) — 5 min max            │
│   3. ATTEMPT (DO) — set a time limit        │
│   4. STUCK? → rotate or ask for help        │
│   5. SOLVED? → document immediately         │
│   6. WRITE defense (LEARN) — 5 min          │
│   7. LOG the flag                           │
│   8. NEXT challenge                         │
│                                             │
└─────────────────────────────────────────────┘
```

### Time Rules

| Situation | Action |
|-----------|--------|
| Stuck for 15 minutes | Ask another team member for a fresh pair of eyes |
| Stuck for 30 minutes | Move on. Come back later if time allows |
| Solved but no write-up | Documenter starts write-up **immediately** |
| 1 hour left | Stop solving new challenges. Finish all write-ups |

---

## Phase 3: Documentation Blitz (Last Hour)

**This is where competitions are won or lost.**

- [ ] Every solved challenge has a complete write-up
- [ ] Every write-up has all three sections: KNOW, DO, LEARN
- [ ] Screenshots are saved and referenced
- [ ] Flags are logged
- [ ] Countermeasures (LEARN) are specific, not generic

### Write-Up Quality Checklist

A scoring-ready write-up has:

- [ ] Clear challenge description and objective
- [ ] Background research with references
- [ ] Step-by-step methodology (someone else could reproduce it)
- [ ] Evidence: screenshots, logs, request/response data
- [ ] The actual flag
- [ ] Root cause analysis (why the vuln exists)
- [ ] Specific fix (not "use better security")
- [ ] Prevention measures (what stops this in prod)
- [ ] Lessons learned

---

## Communication Protocol

### During Competition

- **Git is the source of truth** — commit and push regularly
- **Naming convention:** `team-name/challenges/CHALLENGE-NAME.md`
- **Screenshots:** `team-name/screenshots/CHALLENGE-NAME_description_##.png`
- **Quick notes first, clean write-up after** — use `templates/QUICK-NOTES.md` during, convert to `templates/CHALLENGE-WRITEUP.md` after

### Commit Messages

Use this format:
```
[team-alpha] solve: SQL injection login bypass
[team-bravo] docs: add write-up for XSS challenge  
[team-charlie] flag: captured crypto-rsa flag
[shared] tools: add burp suite cheatsheet
```

---

## Tool Checklist

Make sure every team has access to:

### Web Exploitation
- [ ] Burp Suite / OWASP ZAP
- [ ] Browser DevTools
- [ ] curl / httpie
- [ ] SQLMap (if allowed)
- [ ] Gobuster / dirsearch

### Forensics
- [ ] Wireshark
- [ ] binwalk
- [ ] exiftool
- [ ] strings / xxd / hexdump
- [ ] Autopsy / FTK Imager

### Cryptography
- [ ] CyberChef
- [ ] hashcat / john
- [ ] Python + pycryptodome
- [ ] OpenSSL

### Reverse Engineering
- [ ] Ghidra / IDA Free
- [ ] GDB / radare2
- [ ] Python + pwntools

### OSINT
- [ ] Google Dorking
- [ ] Shodan
- [ ] theHarvester
- [ ] Maltego

### General
- [ ] Python 3
- [ ] Nmap
- [ ] Netcat
- [ ] Git (obviously)

---

## The Winning Formula

```
SCORE = FLAGS + DOCUMENTATION_QUALITY + DEFENSE_KNOWLEDGE

Maximize all three. Not just flags.
```

### What Separates Winners from Everyone Else

1. **Speed on easy challenges** — don't overthink the 50-pointers
2. **Documentation discipline** — write as you go, not at the end
3. **Defense knowledge** — LEARN section is not filler, it's scored
4. **Time management** — know when to move on
5. **Team coordination** — no two people working the same challenge unknowingly
6. **Evidence quality** — screenshots that tell the story

---

## Post-Competition

- [ ] Clean up all write-ups
- [ ] Compile a team report if required
- [ ] Debrief: what worked, what didn't, what to improve
- [ ] Archive this repo for future reference

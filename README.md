# TRON CUP 2027 — Shared Team Directory

## Competition: TRON CUP 2027
## Scoring Framework: KNOW - DO - LEARN
## Teams: 4

---

## Directory Structure

```
TRON-CUP-SHARED-D/
├── README.md                    # You are here
├── GAMEPLAN.md                  # Master strategy and playbook
├── SCOREBOARD.md                # Internal score tracker
│
├── templates/                   # Reusable templates for all teams
│   ├── CHALLENGE-WRITEUP.md     # Per-challenge documentation template
│   ├── SCREENSHOT-LOG.md        # Screenshot evidence log template
│   └── QUICK-NOTES.md           # Quick notes during competition
│
├── shared/                      # Cross-team resources
│   ├── tools/                   # Tool cheatsheets and scripts
│   ├── references/              # Official docs, CVE references
│   └── wordlists/               # Common wordlists, payloads
│
├── team-alpha/                  # Team Alpha workspace
│   ├── README.md                # Team roster and role assignments
│   ├── challenges/              # Challenge write-ups (KNOW/DO/LEARN)
│   ├── screenshots/             # Evidence screenshots
│   ├── flags/                   # Captured flags log
│   └── notes/                   # Scratch notes
│
├── team-bravo/                  # Team Bravo workspace
│   ├── README.md
│   ├── challenges/
│   ├── screenshots/
│   ├── flags/
│   └── notes/
│
├── team-charlie/                # Team Charlie workspace
│   ├── README.md
│   ├── challenges/
│   ├── screenshots/
│   ├── flags/
│   └── notes/
│
└── team-delta/                  # Team Delta workspace
    ├── README.md
    ├── challenges/
    ├── screenshots/
    ├── flags/
    └── notes/
```

---

## How To Use

1. Each team works in their own folder (`team-alpha/`, `team-bravo/`, etc.)
2. Use the templates in `templates/` to document every challenge
3. Upload screenshots to your team's `screenshots/` folder
4. Log every flag in your team's `flags/FLAGS.md`
5. Share useful tools and references in `shared/`

---

## KNOW - DO - LEARN Framework

| Phase | What It Means | What You Submit |
|-------|--------------|-----------------|
| **KNOW** | Research the vulnerability/concept | Background notes, references, tool docs |
| **DO** | Solve the challenge hands-on | Methodology, commands, evidence, flag |
| **LEARN** | Explain defense and remediation | Root cause, fix, prevention, lessons |

> Documentation quality matters. A flag with a solid write-up scores higher than a flag alone.

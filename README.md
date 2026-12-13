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

## Branch Workflow

Each player has their own branch:

| Player | Branch | Command to Switch |
|--------|--------|-------------------|
| **Jan** | `jan-branch` | `git checkout jan-branch` |
| **Tope** | `tope-branch` | `git checkout tope-branch` |
| **Patrick** | `patrick-branch` | `git checkout patrick-branch` |
| **Collins** | `collins-branch` | `git checkout collins-branch` |

### How to Work

```bash
# 1. Clone the repo
git clone https://github.com/mwwlean/TRON-CUP-SHARED-D.git
cd TRON-CUP-SHARED-D

# 2. Switch to YOUR branch
git checkout jan-branch   # (use your name)

# 3. Do your work — write-ups, screenshots, flags

# 4. Save your work
git add -A
git commit -m "[jan] solve: challenge-name"
git push origin jan-branch

# 5. Get latest from main (shared updates)
git pull origin main
```

### Rules
1. **Work on YOUR branch only** — don't push to someone else's branch
2. Use the templates in `templates/` to document every challenge
3. Upload screenshots to your team's `screenshots/` folder
4. Log every flag in your team's `flags/FLAGS.md`
5. Share useful tools and references in `shared/` (commit to main)
6. **Commit often** — don't lose your work

---

## KNOW - DO - LEARN Framework

| Phase | What It Means | What You Submit |
|-------|--------------|-----------------|
| **KNOW** | Research the vulnerability/concept | Background notes, references, tool docs |
| **DO** | Solve the challenge hands-on | Methodology, commands, evidence, flag |
| **LEARN** | Explain defense and remediation | Root cause, fix, prevention, lessons |

> Documentation quality matters. A flag with a solid write-up scores higher than a flag alone.

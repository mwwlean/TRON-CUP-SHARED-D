# TRON CUP 2027 Game Plan

This is not just about capturing flags. The KNOW-DO-LEARN framework means documentation is part of the score. A well-documented solve is worth more than a bare flag.

## Team Roles

Every team needs four roles. If you have fewer people, combine Lead with Analyst and Attacker with Documenter.

| Role | What they do during competition |
|------|-------------------------------|
| Team Lead | Watches the scoreboard, decides what to tackle next, manages time |
| Attacker | Works the challenge hands-on, finds and exploits vulnerabilities |
| Analyst | Researches background info for KNOW section, handles forensics and OSINT |
| Documenter | Takes screenshots, writes the report, fills in the LEARN section |

## Before Competition Day

Install and test your tools. Everyone should be able to run Burp Suite, Nmap, Wireshark, CyberChef, and Python before the contest starts.

Clone this repo and test the git workflow. Every player should be able to push and pull without issues.

Practice one mock write-up together using the template in `templates/CHALLENGE-WRITEUP.md`. This saves time on game day.

Review the OWASP Top 10 and common CTF patterns. Save cheatsheets in `shared/tools/`.

## Competition Start: First 15 Minutes

Do not touch any challenges yet. Spend the first 15 minutes on recon.

Read every challenge description. Note the categories and point values. Identify which ones look solvable fast. Assign each team member their first target.

### Priority Order

| Priority | What to target | Why |
|----------|---------------|-----|
| First | Easy, low-point challenges | Get on the board fast, build momentum |
| Second | Medium challenges in your specialty | Play to your strengths |
| Third | Hard challenges | Only after easy and medium are done |
| Last | Challenges nobody recognizes | Do not burn time guessing |

## The Solve Loop

For every challenge, follow this cycle.

1. Read the challenge description.
2. Research the concept. Five minutes maximum. This is your KNOW section.
3. Attempt the challenge. Set a time limit.
4. Stuck for 15 minutes? Ask a teammate for a fresh pair of eyes.
5. Stuck for 30 minutes? Move on. Come back later if time allows.
6. Solved? Document immediately. The Documenter starts the write-up right away.
7. Write the defense section. Five minutes. This is your LEARN section.
8. Log the flag in your team's `flags/FLAGS.md`.
9. Push your work to GitHub.
10. Move to the next challenge.

## The Last Hour

Stop solving new challenges. This hour is for documentation.

Make sure every solved challenge has a complete write-up with all three sections: KNOW, DO, and LEARN. Check that screenshots are saved and referenced. Verify every flag is logged. Make sure the LEARN sections have specific fixes, not generic advice like "use better security."

## Git Workflow During Competition

After solving a challenge, push your work immediately.

```bash
git add -A
git commit -m "[jan] solve: challenge-name"
git push origin jan-branch
```

After adding shared tools or references, push to main.

```bash
git checkout main
git add -A
git commit -m "[shared] add burp suite cheatsheet"
git push origin main
git checkout jan-branch
```

## What Separates Winners from Everyone Else

Speed on easy challenges. Do not overthink the low-point ones.

Documentation discipline. Write as you go, not at the end.

Defense knowledge. The LEARN section is not filler. It is scored.

Time management. Know when to move on from a stuck challenge.

Team coordination. No two people working the same challenge without knowing it.

Evidence quality. Screenshots that tell the story, not just prove the flag.

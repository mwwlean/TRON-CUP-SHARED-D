# TRON CUP 2027 Game Plan

This is our strategy for the competition. The KNOW-DO-LEARN framework means documentation is part of the score. A well-documented solve is worth more than a bare flag.

## Before Competition Day

Install and test your tools. Everyone should be able to run Burp Suite, Nmap, Wireshark, CyberChef, and Python before the contest starts.

Clone this repo and test the git workflow. Make sure you can push and pull without issues.

Practice one mock write-up together using `templates/CHALLENGE-WRITEUP.md`. This saves time on game day.

Review the OWASP Top 10 and common CTF patterns. Save cheatsheets in `shared/tools/`.

## Competition Start: First 15 Minutes

Do not touch any challenges yet. Spend the first 15 minutes on recon.

Read every challenge description. Note the categories and point values. Identify which ones look solvable fast. Each person claims their first target.

### Priority Order

| Priority | What to target | Why |
|----------|---------------|-----|
| First | Easy, low-point challenges | Get on the board fast |
| Second | Medium challenges in your specialty | Play to your strengths |
| Third | Hard challenges | Only after easy and medium are done |
| Last | Challenges nobody recognizes | Do not burn time guessing |

## The Solve Loop

For every challenge, follow this cycle.

1. Read the challenge description.
2. Research the concept. Five minutes max. This is your KNOW section.
3. Attempt the challenge. Set a time limit.
4. Stuck for 15 minutes? Ask a teammate for fresh eyes.
5. Stuck for 30 minutes? Move on. Come back later.
6. Solved? Write it up immediately.
7. Write the defense section. Five minutes. This is your LEARN section.
8. Log the flag in your `flags/` folder. One file per challenge, named after it. Use `templates/FLAG.md`.
9. Push your work.
10. Next challenge.

## The Last Hour

Stop solving new challenges. This hour is for documentation.

Every solved challenge needs a complete write-up with all three sections: KNOW, DO, and LEARN. Screenshots saved and referenced. Flags logged. LEARN sections with specific fixes, not generic advice.

## Pushing Your Work

After solving a challenge, push immediately.

```bash
git add -A
git commit -m "[jan] solve: challenge-name"
git push origin branch-name
```

## What Wins Competitions

Speed on easy challenges. Do not overthink the low-point ones.

Documentation discipline. Write as you go, not at the end.

Defense knowledge. The LEARN section is scored, not filler.

Time management. Know when to move on.

Coordination. No two people working the same challenge without knowing it.

Evidence quality. Screenshots that tell the story.

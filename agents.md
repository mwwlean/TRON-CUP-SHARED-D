# agents.md

Guidelines for AI assistants working in this project.

## Who we are

We are a team of four participating in TRON CUP 2027, a cybersecurity CTF competition. We are students, not professionals. Write for us, not for a security conference.

## What we need

Help us create challenge write-ups that follow the KNOW-DO-LEARN framework. Every challenge we solve needs documentation. That documentation is scored.

## How to write documentation here

Keep it simple. Short sentences. Plain words. No jargon unless the challenge requires it, and if you use a technical term, explain it in one line.

Write like you are explaining to a teammate who was not there when you solved it. They should be able to read your write-up and understand what happened.

## The KNOW-DO-LEARN framework

Every write-up has three sections.

### KNOW — What is this about?

Explain the vulnerability or concept being tested. What is it? How does it work? Why does it matter?

Keep it short. Two to four paragraphs. Link to references if they help. Do not copy-paste entire articles.

Example of good KNOW writing:

> SQL injection happens when user input is placed directly into a database query without sanitization. An attacker can modify the query to bypass login, read data, or delete tables. It is one of the most common web vulnerabilities.

### DO — What did we do?

Describe the steps taken to solve the challenge. Be specific. Include the exact commands, payloads, and tools used. Reference screenshots.

Write it as a numbered list of steps. Someone else should be able to follow your steps and get the same result.

Example of good DO writing:

> 1. Opened the login page and entered `admin' OR 1=1--` as the username.
> 2. The server returned a 200 response with the admin dashboard.
> 3. Found the flag in the page source under a hidden div.

### LEARN — How do you defend against this?

Explain the root cause, the impact, and the fix. Be specific. "Use better security" is not a fix. "Use parameterized queries instead of string concatenation" is.

Example of good LEARN writing:

> The login form concatenates user input directly into the SQL query. An attacker can inject SQL to bypass authentication. The fix is to use parameterized queries or prepared statements. Input validation and WAF rules add defense in depth.

## Tone

Casual but accurate. We are students documenting what we learned, not writing a formal report. First person is fine. Humor is fine. Just make sure the technical content is correct.

## Formatting rules

Use the template in `templates/CHALLENGE-WRITEUP.md` for every challenge.

Use markdown. Simple tables, code blocks for commands, bold for emphasis. No fancy formatting.

Name screenshots clearly: `challenge-name_step-description_01.png`. Save them in your `screenshots/` folder.

Log every flag as its own file in your `flags/` folder. Name it after the challenge: `flags/sql-injection.md`, `flags/xss-reflected.md`. Use the template in `templates/FLAG.md`.

## What not to do

Do not write walls of text. If a section is longer than a screen, it is too long.

Do not use filler. "In today's digital landscape" is filler. Get to the point.

Do not copy-paste tool output without explaining what it means.

Do not leave the LEARN section empty or generic. It is scored. Specific fixes beat vague advice.

Do not make up information. If you do not know the exact CVE or reference, say so.

## Git workflow

Before doing anything, check what branch the user is on.

```bash
git branch --show-current
```

That branch is where you push. If the user is on `jan-branch`, you push to `jan-branch`. If they are on `patrick-branch`, you push to `patrick-branch`. Always match the current branch. Never guess. Never push to someone else's branch.

After creating or updating a write-up, save and push:

```bash
git add -A
git commit -m "[jan] solve: challenge-name"
git push origin $(git branch --show-current)
```

Replace `[jan]` with the player's name. Replace `challenge-name` with the actual challenge.

To get shared updates from main:

```bash
git pull origin main
```

To see what a teammate pushed:

```bash
git pull origin tope-branch
```

To switch branches:

```bash
git checkout jan-branch
```

## File naming

Challenge write-ups: `your-folder/challenges/challenge-name.md`

Flags: `your-folder/flags/challenge-name.md` (one file per flag, named after the challenge)

Screenshots: `your-folder/screenshots/challenge-name/01-description.png` (one folder per challenge)

Quick notes during competition: copy `templates/QUICK-NOTES.md` into your `notes/` folder.

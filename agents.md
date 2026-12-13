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

Log every flag in your `flags/FLAGS.md` immediately after capture.

## What not to do

Do not write walls of text. If a section is longer than a screen, it is too long.

Do not use filler. "In today's digital landscape" is filler. Get to the point.

Do not copy-paste tool output without explaining what it means.

Do not leave the LEARN section empty or generic. It is scored. Specific fixes beat vague advice.

Do not make up information. If you do not know the exact CVE or reference, say so.

## File naming

Challenge write-ups: `your-folder/challenges/challenge-name.md`

Screenshots: `your-folder/screenshots/challenge-name_description_01.png`

Quick notes during competition: copy `templates/QUICK-NOTES.md` into your `notes/` folder.

# TRON CUP 2027
Shared Team Directory

TRON CUP 2027 is a cybersecurity competition scored with the KNOW-DO-LEARN framework. Four players share this repository. Each player works on their own branch, uploads write-ups and screenshots, and pushes changes to GitHub.

## Players and Branches

| Player | Branch |
|--------|--------|
| Jan | jan-branch |
| Tope | tope-branch |
| Patrick | patrick-branch |
| Collins | collins-branch |

The `main` branch holds the base structure and shared resources. Never work directly on main.

## Getting Started

Clone the repository to your machine.

```bash
git clone https://github.com/mwwlean/TRON-CUP-SHARED-D.git
cd TRON-CUP-SHARED-D
```

Switch to your branch.

```bash
git checkout jan-branch
```

Replace `jan-branch` with your own branch name.

## Saving Your Work

Stage all your changes.

```bash
git add -A
```

Commit with a short message describing what you did.

```bash
git commit -m "[jan] solve: sql injection challenge"
```

Push your branch to GitHub.

```bash
git push origin jan-branch
```

## Getting Updates from Main

If the team adds shared tools or templates to main, pull them into your branch.

```bash
git pull origin main
```

## Pulling Your Teammate's Latest Work

If you need to see what someone else pushed, pull their branch.

```bash
git pull origin tope-branch
```

## Full Example: Start to Finish

```bash
git clone https://github.com/mwwlean/TRON-CUP-SHARED-D.git
cd TRON-CUP-SHARED-D
git checkout jan-branch

# do your work: write-ups, screenshots, flags

git add -A
git commit -m "[jan] solve: xss reflected challenge"
git push origin jan-branch
```

## Folder Structure

```
templates/           Reusable write-up and screenshot templates
shared/tools/        Tool cheatsheets everyone can use
shared/references/   Official docs, CVE references
team-alpha/          Team Alpha challenges, screenshots, flags, notes
team-bravo/          Team Bravo workspace
team-charlie/        Team Charlie workspace
team-delta/          Team Delta workspace
```

Each team folder has four subfolders: `challenges/`, `screenshots/`, `flags/`, and `notes/`.

## KNOW - DO - LEARN

| Phase | What it means | What you submit |
|-------|--------------|-----------------|
| KNOW | Research the vulnerability or concept | Background notes and references |
| DO | Solve the challenge hands-on | Methodology, commands, evidence, flag |
| LEARN | Explain defense and remediation | Root cause, fix, prevention |

Documentation quality matters. A flag with a solid write-up scores higher than a flag with no explanation.

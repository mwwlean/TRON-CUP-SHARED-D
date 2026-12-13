# TRON CUP 2027
Shared Team Directory

We are a team of four competing in TRON CUP 2027. The competition uses the KNOW-DO-LEARN scoring framework. This repo is where we share write-ups, screenshots, and notes.

## The Team

| Player | Branch | Folder |
|--------|--------|--------|
| Jan | jan-branch | `jan/` |
| Tope | tope-branch | `tope/` |
| Patrick | patrick-branch | `patrick/` |
| Collins | collins-branch | `collins/` |

## Getting Started

Clone the repo.

```bash
git clone https://github.com/mwwlean/TRON-CUP-SHARED-D.git
cd TRON-CUP-SHARED-D
```

Switch to your branch.

```bash
git checkout jan-branch
```

Replace `jan-branch` with your own.

## Saving Your Work

Stage your changes.

```bash
git add -A
```

Commit with a message.

```bash
git commit -m "[jan] solve: sql injection challenge"
```

Push to GitHub.

```bash
git push origin jan-branch
```

## Getting Updates

Pull shared updates from main.

```bash
git pull origin main
```

Pull a teammate's latest work.

```bash
git pull origin tope-branch
```

## Folder Structure

```
jan/                 Jan's workspace
  challenges/        Challenge write-ups
  screenshots/       Evidence screenshots
  flags/             One file per captured flag, named after the challenge
  notes/             Scratch notes

tope/                Tope's workspace
patrick/             Patrick's workspace
collins/             Collins' workspace

templates/           Write-up and screenshot templates
shared/tools/        Tool cheatsheets
shared/references/   Docs and CVE references
```

## KNOW - DO - LEARN

| Phase | What it means | What you submit |
|-------|--------------|-----------------|
| KNOW | Research the vulnerability or concept | Background notes and references |
| DO | Solve the challenge hands-on | Methodology, commands, evidence, flag |
| LEARN | Explain defense and remediation | Root cause, fix, prevention |

A flag with a solid write-up scores higher than a flag with no explanation.

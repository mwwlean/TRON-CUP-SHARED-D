# CLAUDE.md

This is the TRON CUP 2027 shared repository for a team of four: Jan, Tope, Patrick, and Collins.

We are participants in a cybersecurity CTF competition that uses the KNOW-DO-LEARN scoring framework. Documentation quality is part of the score.

## What this repo is for

Each player has their own branch and folder to store challenge write-ups, screenshots, flags, and notes. The templates and shared tools live on main.

## What Claude should do here

Help participants create simple, clear, understandable challenge documentation following the KNOW-DO-LEARN framework. Write like you are explaining to a teammate, not writing a textbook.

See [agents.md](agents.md) for detailed guidelines on how to write documentation in this project.

## Structure

```
jan/           Jan's workspace
tope/          Tope's workspace
patrick/       Patrick's workspace
collins/       Collins' workspace
templates/     Write-up and screenshot templates
shared/        Tools and references everyone can use
```

## Branches

| Player | Branch |
|--------|--------|
| Jan | jan-branch |
| Tope | tope-branch |
| Patrick | patrick-branch |
| Collins | collins-branch |

Main holds shared resources. Each player works only on their own branch.

## Branch rules

Before committing or pushing, check what branch the user is on. Run `git branch --show-current` to find out. Always push to that branch. Never push to someone else's branch. Never push directly to main unless the user is adding shared resources.

If the user is on `jan-branch`, push to `jan-branch`. If they are on `tope-branch`, push to `tope-branch`. Always match.

## Git commands

Check current branch:

```bash
git branch --show-current
```

Save and push work:

```bash
git add -A
git commit -m "[player-name] solve: challenge-name"
git push origin $(git branch --show-current)
```

Pull latest from main:

```bash
git pull origin main
```

Pull a teammate's work:

```bash
git pull origin tope-branch
```

Switch to your branch:

```bash
git checkout jan-branch
```

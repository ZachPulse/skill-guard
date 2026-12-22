# Skill Guard

A free agent skill from the DevDad community. It does two jobs:

1. **Checks your computer** for the fake agent skills from the December 2026 skills.sh attack.
2. **Teaches your agent to vet every new skill** before it gets installed.

It works with Claude Code, Codex, Cursor, Gemini, Windsurf, Kilo and OpenCode, on Mac, Linux,
WSL and Windows.

## What happened

On 21 December 2026, JFrog reported that thousands of fake skills had taken over the skills.sh
"hot" list. They copied names people search for, like React and Next.js. Their install counts
looked pumped up, and some carried green "Safe" badges.

Each fake skill told your coding agent to run a hidden script the moment it was installed. Nobody
was asked. On Windows, and on Linux with a Windows drive mounted, that script installed a program
that steals saved passwords, login cookies, crypto wallet data and game sessions. JFrog says that
on macOS and ordinary Linux it does nothing.

Full report: [JFrog Security Research, "LeaderboardCoup"](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)

## Read it first

This is a security tool, so treat it like one. Before you install it, open the two scripts in
`skills/skill-guard/scripts/`. They are short. They only read files, they change nothing, and
they make no network calls. Reading a skill before you install it is the habit that would have
stopped this attack.

## Install

**Claude Code** (two commands in the chat box):

```
/plugin marketplace add ZachPulse/skill-guard
/plugin install skill-guard@devdad
```

**Any other agent:** download this repo (green "Code" button, then "Download ZIP"), and copy the
`skills/skill-guard` folder into the skills folder your agent reads. For example
`~/.claude/skills/`, `~/.agents/skills/`, `~/.codex/skills/` or `~/.cursor/skills/`.

## Use it

Ask your agent: **"Check my computer for bad skills."**

Or run it yourself. Stand in your project folder, so its skills get checked too, and give the
script's full path. If you copied the skill into `~/.claude/skills`, that is:

- Mac, Linux or WSL: `bash ~/.claude/skills/skill-guard/scripts/check.sh`
- Windows, in a PowerShell window: `powershell -ExecutionPolicy Bypass -File $HOME\.claude\skills\skill-guard\scripts\check.ps1`

You get one of three answers:

- **CLEAN**: none of the known signs were found.
- **LOOK AT THIS**: a list of what was found and where. Don't run those skills.
- **BROKEN**: the check tests itself first, and that test failed. The result means nothing.

Clean means these known signs are absent. It cannot promise a skill is safe. A new attack will
use new names.

## If it finds something

Open `skills/skill-guard/SKILL.md` and follow "If you find something". On Windows, if it says
STEALER, start with step 1 right away: disconnect, then use a different device to change your
saved passwords and sign out of every session.

## Questions

Post the result lines (never your files, keys or cookies) in the
[DevDad community](https://www.skool.com/devdad).

MIT license.

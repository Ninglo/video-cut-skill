# video-cut-skill

Standalone skill package for script-aligned rough cuts on talking-head videos.

## What this repo contains

- `video-cut/SKILL.md` — the installable skill definition
- `video-cut/references/setup.md` — setup details for the companion toolkit

The skill is designed to work with the public toolkit repo at `https://github.com/Ninglo/video-cut`.

## Install

### Codex

Copy `video-cut/` into your local skills directory:

```bash
cp -R video-cut ~/.codex/skills/video-cut
```

### Claude Code

Use the Claude-compatible copy that ships in the toolkit repo at `.claude/skills/video-cut/SKILL.md`.

## Use

Invoke the skill with:

```text
/video-cut <raw-video> <script-file>
```

The skill walks the assistant through transcription, editorial review, approval, and final cut execution.

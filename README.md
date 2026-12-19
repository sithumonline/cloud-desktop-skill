# cloud-desktop skill

An [Agent Skill](https://agentskills.io) that teaches Claude Code, Codex and similar assistants how to help someone on a shared Ubuntu cloud desktop. The desktop runs in a browser tab, and the user has no sudo and no GPU. The skill covers installing software without sudo, Windows-to-Linux replacements, Blender, FreeCAD and KiCad on a CPU-only machine, moving files in and out, and what to do when the desktop freezes or disconnects.

## Install

Claude Code:

```bash
git clone https://github.com/sithumonline/cloud-desktop-skill /tmp/cds
mkdir -p ~/.claude/skills && cp -r /tmp/cds/cloud-desktop ~/.claude/skills/
```

Codex:

```bash
mkdir -p ~/.agents/skills && cp -r /tmp/cds/cloud-desktop ~/.agents/skills/
```

ChatGPT or another chat assistant: paste the link to [`cloud-desktop/SKILL.md`](cloud-desktop/SKILL.md) and ask it to follow that guide.

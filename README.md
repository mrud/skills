# Skills

Agent skills for [pi-coding-agent](https://github.com/mariozechner/pi-coding-agent) and Claude Code.

## Installation

Add to `~/.pi/agent/settings.json`:

```json
{
  "skills": {
    "customDirectories": ["~/.local/share/skills"]
  }
}
```

Then clone:

```bash
git clone https://github.com/mrud/skills.git ~/.local/share/skills
```

## Available Skills

| Skill | Description |
|-------|-------------|
| [zrok](zrok/) | Share local services via secure tunnels |
| [oracle](oracle/) | Long-running AI queries (run in tmux) |
| [taskwarrior](taskwarrior/) | Task tracking with UUIDs |

## Usage

Skills are auto-discovered. Just ask the agent to do something related and it will load the relevant skill.

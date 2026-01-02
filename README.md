# Skills

Agent skills for [pi-coding-agent](https://github.com/mariozechner/pi-coding-agent) and Claude Code.

## Installation

Add to `~/.pi/agent/settings.json`:

```json
{
  "skills": {
    "customDirectories": ["~/skills"]
  }
}
```

Then clone:

```bash
cd ~
git clone https://github.com/mrud/skills.git
```

## Available Skills

| Skill | Description |
|-------|-------------|
| [zrok](zrok/) | Share local services via secure tunnels |

## Usage

Skills are auto-discovered. Just ask the agent to do something related and it will load the relevant skill.

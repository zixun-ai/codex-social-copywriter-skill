# Codex Social Copywriter Skill

A Codex skill for writing clear, evidence-based copy for every major social platform.

Give Codex a topic, draft, source, or idea and it turns the material into platform-ready posts, captions, threads, titles, hooks, carousel copy, replies, or short-video scripts without inventing facts or replacing your voice.

## What It Does

- Writes and rewrites social media copy
- Adapts one idea across different platforms
- Supports X, Threads, LinkedIn, Xiaohongshu, WeChat, Instagram, TikTok, and YouTube
- Finds one strong, supportable angle
- Preserves the user's facts, position, and voice
- Removes generic slogans, fake certainty, and unsupported claims
- Delivers finished copy by default

## Installation

Install directly from GitHub:

```bash
npx --yes github:zixun-ai/codex-social-copywriter-skill
```

This installs the skill into:

```text
~/.codex/skills/social-copywriter
```

Restart Codex after installation.

### Claude Code

The skill also works in Claude Code. Install it into your Claude Code skills folder:

```bash
npx --yes github:zixun-ai/codex-social-copywriter-skill --skills-dir ~/.claude/skills
```

Restart Claude Code, then ask for it by name, for example "Use the social-copywriter skill to ...".

## Usage

Write a post from source material:

```text
Use $social-copywriter to turn these notes into a Xiaohongshu post: ...
```

Rewrite an existing draft:

```text
Use $social-copywriter to rewrite this LinkedIn post while preserving my facts and position: ...
```

Adapt one idea across platforms:

```text
Use $social-copywriter to adapt this idea for X, LinkedIn, and Xiaohongshu: ...
```

Create short-video copy:

```text
Use $social-copywriter to write a 45-second TikTok script from this material: ...
```

## Modes

- `write`: create copy from a topic or source
- `rewrite`: improve an existing draft
- `adapt`: rebuild the same idea for another platform
- `variants`: produce different angles or structures
- `audit`: identify weak claims and platform mismatch

## Default Output

The skill returns only the finished copy unless you ask for reasoning, alternatives, or an audit.

It does not add emojis, hashtags, invented stories, or engagement bait by default.

## Manual Installation

```bash
git clone https://github.com/zixun-ai/codex-social-copywriter-skill.git
mkdir -p ~/.codex/skills
cp -R codex-social-copywriter-skill/social-copywriter ~/.codex/skills/social-copywriter
```

Restart Codex.

## Troubleshooting

If Codex does not recognize `$social-copywriter`, restart Codex and confirm this file exists:

```text
~/.codex/skills/social-copywriter/SKILL.md
```

## License

MIT

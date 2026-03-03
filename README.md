# gemini-researcher-skill

A lightweight OpenClaw skill that routes research/search tasks to Gemini CLI in one-shot mode.

## Features

- `deep <topic>`: deep web-backed research
- `summary <url-or-topic>`: concise summary
- `compare <A vs B>`: comparison output
- `list <topic> [N]`: ranked/list output
- `run <prompt>`: raw custom prompt
- `--search <query>`: force search-style response

## Files

- `SKILL.md` — trigger rules + usage
- `bin/gemini-researcher` — executable helper script

## Requirements

- `gemini` CLI installed and authenticated

## Example

```bash
bin/gemini-researcher --search "OpenClaw latest stable version"
```

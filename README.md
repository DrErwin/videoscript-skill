# VideoScript skill

Turn a public media URL into a timestamped transcript from your AI agent, using
your own VideoScript account (YouTube, Apple Podcasts, Xiaoyuzhou, Spotify
public episodes, Bilibili).

## Install

    npx skills add DrErwin/videoscript-skill

Then install the client once per machine and sign in **yourself**:

    npm install -g videoscript
    videoscript auth login --token <your API key>

Create the key at https://videoscript.uk (Account → API) and check it with
`videoscript auth status`. The agent never asks for, stores or echoes your key.

## What this contains

| File | Purpose |
|---|---|
| `SKILL.md` | the instructions an agent reads |
| `reference/cli.md` | command reference and `--json` shapes |
| `reference/errors.md` | error codes, exit codes and what an agent should do |

No HTTP, no authentication logic, no token: the CLI owns the mechanics and the
service enforces scopes, budgets and content rules.

API documentation: https://videoscript.uk/developers/

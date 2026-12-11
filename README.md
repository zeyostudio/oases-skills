# Oases skills

[![skills.sh](https://skills.sh/b/zeyostudio/oases-skills)](https://skills.sh/zeyostudio/oases-skills)

Skills that teach an AI app how to work with [Oases](https://www.oases.so), the place where you keep everything you love: links, photos, videos, notes, places, lists and documents, gathered in collections called Oases.

The skills rely on the Oases connector (`https://api.oases.so/mcp`). Connecting it is explained at [oases.so/ai](https://www.oases.so/ai).

## The skills

| Skill | Use it to |
|---|---|
| `oases-keep` | Keep a link, a note, a place, a list, images or a document in the right Oasis |
| `oases-recall` | Find something again and answer from what you kept |
| `oases-organize` | Tidy an Oasis: group, move, reorder, pin |
| `oases-share` | Invite people, make an Oasis public, publish a page |
| `oases-check-in` | See what changed and what is waiting for you |
| `oases-export` | Download a file, a selection or a whole Oasis as a zip |

## Install

In Claude (web or desktop): Customize > Plugins > Add > Add marketplace, then enter `zeyostudio/oases-skills`.

In Claude Code:

```
/plugin install oases --marketplace zeyostudio/oases-skills
```

In any other agent that reads skills (Cursor, Codex, Gemini CLI and more):

```
npx skills add zeyostudio/oases-skills
```

## How to use them

Ask in plain words: "keep this link in my Lisbon Oasis", "what did I save about kitesurf?", "what's new in my Oases?". Your AI app picks the matching skill.

## Data

The skills contain instructions only: no code and no credentials. Everything they read or change goes through the Oases connector, under the permissions you granted when you connected it (which Oases, and read, write or social access). Nothing is sent anywhere else.

## Status

Version 0.1.0, under test.

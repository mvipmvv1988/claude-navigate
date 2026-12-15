# Claude skill router

A Claude Code skill that tells Claude **which skill to use**, when you have too many of them to fit in a
description match.

Past about twenty installed skills, picking by description stops working: three of them say they design
interfaces, two say they make videos, and Claude loads the wrong one, or loads both. This skill is one page
Claude reads at the start of a job — a map of domains, a lead skill per domain, the order to chain them, and
the rule that decides when two overlap.

It also checks the tools each skill needs (`python`, `node`, `ffmpeg`, …) **on the machine it is running on**,
and marks any skill ⚠ whose tool is broken — so Claude says "ffmpeg is missing" instead of failing halfway
through a render.

## Install

```
git clone https://github.com/<you>/claude-skill-router ~/.claude/skills/skill-router
cd ~/.claude/skills/skill-router
python build.py
```

`map.json` ships with three example domains. Replace them with your own skills, then run `build.py` again.

## How it works

You edit `map.json`. `build.py` does the rest:

- runs every tool's `check` command (or looks for its `path`) and records whether it works;
- rewrites the map section of `SKILL.md` — everything below the `<!-- map: generated -->` marker;
- rewrites `network.html`, a force-directed graph of every domain, skill and chain, with the broken ones in red;
- lists skills installed in `~/.claude/skills` that are **not** in the map, and skills in the map that are not
  installed, then exits `1` if either list is non-empty. Drop that in a hook or CI and the map cannot rot.

Never edit the generated section of `SKILL.md` by hand — `build.py` overwrites it.

## map.json

```json
{
  "tools": {
    "ffmpeg": { "check": ["ffmpeg", "-version"], "fix": "Needed by every video skill." },
    "blender": { "path": "/path/to/blender", "fix": "Shim in ~/.local/bin." }
  },
  "domains": [{
    "id": "video",
    "ar": "optional second label, any language",
    "lead": "cinetic",
    "skills": {
      "cinetic": { "role": "lead: concept, timeline, render", "needs": ["node", "ffmpeg"] }
    },
    "chains": [["cinetic", "verification-before-completion"]],
    "prefer": ["manim-video for equations; cinetic for brand motion"],
    "rules": []
  }]
}
```

| field | what it does |
|---|---|
| `tools.<name>.check` | a command that exits `0` when the tool works |
| `tools.<name>.path` | a file that must exist, instead of a command |
| `tools.<name>.fix` | one line shown with the tool: the workaround on this machine |
| `domains[].lead` | the skill loaded **first** for this domain |
| `skills.<name>.role` | one line: what this skill is for, in your own words |
| `skills.<name>.needs` | the tools it needs; a broken one marks the skill ⚠ |
| `chains` | skills in the order they run, loaded one step at a time |
| `prefer` | the tie-breakers — the lines that do the real work |

The `prefer` lines matter more than everything else. "X leads, Y only reviews what already exists" is what
stops Claude loading two skills that both claim the job.

## Licence

MIT. `map.json` here is an example — yours will look nothing like it, and that is the point.

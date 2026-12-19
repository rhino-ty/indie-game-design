# Indie Game Design

> Game design skill for solo and small indie teams: scope a first game to what can ship, get balancing numbers from exact calculators instead of mental math, and check the dated facts (Steam rules, engine licences, console porting, Korea's gacha law) that a model cannot know from training.

> Formerly `game-architect` (renamed in 3.0.0 so searches for "indie game" and "game design" find it). If you installed the old name, see [CHANGELOG](CHANGELOG.md#300---2026-12-19).

[![Made with](https://img.shields.io/badge/Made%20with-Claude%20Skills-blueviolet)](https://docs.claude.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Presets](https://img.shields.io/badge/Genre%20Presets-10-orange)](#files)

## What it adds

A strong model already knows MDA, three-act structure and how to write a GDD. This skill only carries what it gets wrong or cannot know:

1. **Exact balancing calculators** (`scripts/`, Python standard library, unit-tested)
   - `ttk.py`: time-to-kill across levels when attack and HP grow at different rates, and the growth that keeps or reaches a target TTK
   - `gacha.py`: exact pull distribution with hard and soft pity, 50/50 featured units, cost and "chance within my budget" (mean, median, p90, p99, share of players hitting pity)
   - `enhance.py`: expected tries and cost to +N when failures can drop a level or destroy the item (solved as a Markov chain)
   - `retention.py`: power-law retention curve from two measured days, and LTV
2. **Dated facts with sources** (`ref/facts.md`): Next Fest is once per game and the February 2027 edition was cancelled, Unity and Unreal licence terms, GameMaker's 2027 licence change, Godot's console path after W4's December 2026 donation, Steam's AI disclosure rules, Korea's probability-item law and loot-box rules in app stores and other countries, FMOD/Wwise free tiers. Each row has a last-checked date and where to re-check.
3. **Rules for shipping**: size the plan to real hours and name the cuts; treat a restart or engine switch as the restart loop until a concrete blocker is named; start the Steam page months before release; answer narrow questions narrowly.

Plus a fixed Steam-vs-mobile scoring rubric, ten genre presets with genre-specific edge cases, and a GDD-to-`CLAUDE.md` bridge for Claude Code projects.

It does not write engine code (Unity, Godot, Unreal scripts).

## What runs

- `scripts/*.py` are plain Python 3, standard library only. Each reads its command-line arguments, computes, and prints to stdout. They open no network connections, read or write no files, and start no other processes. `scripts/test_scripts.py` imports them and runs `unittest` the same way.
- When a question needs balancing numbers, the skill tells Claude to run one of these scripts with its shell tool (rule 2 in `SKILL.md`). Without a shell tool, Claude shows the command instead and says it was not run.
- When a dated fact in `ref/facts.md` is old or a decision depends on it, the skill tells Claude to re-check it with its own web search or fetch tool (rule 3). Those requests are Claude's normal tool calls under your permissions. The plugin itself sends nothing.
- Nothing is downloaded or installed. The plugin has no hooks, MCP servers, commands or agents: it is one skill and the files listed below.

## Install

```bash
npx skills add rhino-ty/indie-game-design -g   # all projects (~/.claude/skills)
npx skills add rhino-ty/indie-game-design      # this project only (.claude/skills)
```

Or as a Claude Code plugin, from the [rhino-ty/skills](https://github.com/rhino-ty/skills) marketplace:

```
/plugin marketplace add rhino-ty/skills
/plugin install indie-game-design@rhino-ty
```

The calculators also work on their own:

```bash
python3 scripts/gacha.py --rate 0.006 --hard 90 --featured 0.5 --guarantee --cost 160
python3 scripts/ttk.py --dps 120 --target mob=600 --target boss=24000 --atk-growth 0.08 --hp-growth 0.12 --levels 20
python3 scripts/enhance.py --rates 0.8,0.6,0.4,0.2,0.1 --down 0,0,0,0.5,0.5 --cost 100
python3 -m unittest discover -s scripts
```

## Files

```
SKILL.md                     rules and routing (English)
scripts/                     balancing calculators + tests
ref/facts.md                 dated facts with sources
skills/solo-dev-survival.md  scope, restart loop, burnout, timelines
skills/platform-fit.md       Steam vs mobile scoring rubric
skills/indie-marketing.md    Steam page, wishlists, Next Fest, streamers
skills/claude-code-bridge.md GDD → CLAUDE.md and backlog
presets/                     10 genres: core loop, systems, edge cases
engine/engine-selection.md   Unity / Godot / Unreal for a solo developer
```

Reference files are in Korean; the skill answers in the user's language.

## Version 2

v2.0.0 removed the general game-design material (MDA and other frameworks, narrative, audio, juice, procedural generation, personas, post-launch ops, tool lists) and moved the balancing code from markdown into tested scripts.

Why: on 14 eval cases run with and without the skill (Claude Sonnet 5.5, 2 runs each), v1.1.0 scored about the same as no skill at all (mean gain +0.03). v2 scores 0.96 with the skill (v1.1.0: 0.90) and gains where the model lacks facts or a stance: Next Fest is once per game (and the February 2027 edition is cancelled), naming the restart loop, cutting scope by name. With Haiku neither version is loaded often enough to measure. The v1 material is still in the [v1.1.0 release](https://github.com/rhino-ty/indie-game-design/tree/v1.1.0).

## License

MIT

# Changelog

All notable changes to this skill are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the version in `SKILL.md` (`metadata.version`) follows [Semantic Versioning](https://semver.org/).

## [3.0.0] - 2026-12-19

### Changed

- **Renamed from `game-architect` to `indie-game-design`** (skill name, plugin name, repository). "Architect" read as code architecture and four other skills already used the name; the new name holds the words people search for ("indie game", "game design"). The content is the same as 2.1.0.

### Migration

- Claude Code plugin: `/plugin marketplace update rhino-ty`. The marketplace's `renames` map moves an installed `game-architect` to the new name and rewrites `enabledPlugins` (run `/reload-plugins` if Claude Code reports the plugin as not cached). The manual route also works: `/plugin uninstall game-architect@rhino-ty`, then `/plugin install indie-game-design@rhino-ty`.
- skills CLI: `npx skills remove game-architect`, then `npx skills add rhino-ty/indie-game-design`.
- The slash command is now `/indie-game-design`. GitHub redirects the old repository URL.

## [2.1.0] - 2026-12-18

Review before submitting to the Claude plugin directory: every reference file read, eight beginner and engine scenarios run with the skill, and the game-design and psychology claims checked against primary sources.

### Added

- README "What runs": the scripts only compute and print (no network, no files, no subprocesses); the skill asks Claude to run them and to re-check dated facts with its own web tools.
- `ref/facts.md` rows: Unreal royalty, GameMaker's 2027-01-01 licence change, Steam AI content disclosure (January 2026 rules), loot-box rules outside Korea (App Store, Google Play, Belgium, PEGI/ESRB, EU CPC 2025 principles).
- A short harm and regulation note next to the mobile business models, and source tags (author, year) on the psychology claims that have evidence.

### Changed

- `engine/engine-selection.md`: an existing project keeps its engine (rule 6); a firm console target outranks the 2D/3D question; licence numbers point to `ref/facts.md`.
- `skills/claude-code-bridge.md`: three small files (CLAUDE.md, docs/GAME.md, tasks/BACKLOG.md) instead of a five-document Unity template; naming rules per engine (GDScript snake_case, C# PascalCase).
- `skills/indie-marketing.md`: only the order and constraints of the Steam page, Next Fest, wishlists and key distribution remain (335 to about 60 lines).
- `skills/platform-fit.md`: the FOMO question became a neutral one about seasonal content; "recommended BM" became "common BM".
- `presets/idle-rpg.md`: offline efficiency and cap are the same for every player; time-skip next to deliberate walls is flagged as the "Pay to Skip" dark pattern; prestige loop added.
- `presets/metroidvania.md`: the true ending is tied to items, not completion percent.
- Psychology wording in `skills/solo-dev-survival.md` and the presets now separates findings from rules of thumb (work hours, holidays, public announcements, choice overload, moral choices).
- SKILL.md rule 1 quotes Derek Yu's tips 11 to 13 instead of claiming what ends most solo projects; rule 4 covers `skills/` and `engine/` numbers too.

### Removed

- `eval()` in the visual-novel flag example (replaced by a small AND/NOT parser).
- Unsourced claims: Steam's "first 72 hours", a five-factor Steam algorithm, a 2024-2025 Steam statistics block, POI "every 2 to 3 minutes", a God of War silent-choice reference, a Witcher 3 "discovery" quote.
- v1 leftovers: `S-06`/`S-07`/`S-10`/`S-13` labels and the `DATA_FRESHNESS` banners.

### Fixed

- Wrong genre references (Dave the Diver as a narrative RPG, Rise of Kingdoms as an idle RPG), the Disco Elysium skill list (24 skills, 6-6 and 1-1 rules), deck sizes, the simulation tier check (now subtracts input value), stale W4 and Unity price rows, typos.

## [2.0.0] - 2026-12-07

Measured, not guessed: 14 eval cases (10 realistic requests, 4 held out from the redesign), each run with and without the skill. With Claude Sonnet 5.5, v1.1.0 scored 0.90 with the skill and gained +0.03 over no skill; v2.0.0 scores 0.96 and gains +0.09. Haiku rarely loads either version, so its runs say little.

### Added

- `scripts/`: exact, standard-library balancing calculators with unit tests (`python3 -m unittest discover -s scripts`). `ttk.py` (TTK across levels with compound or linear growth, the growth that keeps or reaches a target TTK), `gacha.py` (exact pull distribution with hard/soft pity, 50/50 featured with guarantee, cost, chance within a budget), `enhance.py` (expected tries and cost with level drops and item destruction, solved as a Markov chain), `retention.py` (power-law retention from two days, LTV).
- `ref/facts.md`: one table of dated facts with source and last-checked date: Next Fest once per game and the cancelled February 2027 edition, Steam revenue share, Unity Personal US$200K cap, Godot console porting after W4's 2026-12-04 donation, Korea's probability-item disclosure law (since 2024-03-22), FMOD/Wwise free tiers.
- `SKILL.md` rules the evals showed the model needs: size the plan to real hours and name the cuts; never do balancing arithmetic by hand; check that an event the user implies exists on that date; treat a restart or engine switch as the restart loop until a concrete blocker is named.

### Changed

- `SKILL.md` is rules plus a short file table (5.8 KB → 5.2 KB); the description now names balancing terms (gacha, pity, 천장, 강화 확률), so numeric questions load the skill.
- Reference material shrank from about 190 KB to about 90 KB.

### Removed

- General design knowledge a current model already has, which did not change answers in the evals: `ref/design-frameworks.md`, `skills/system-mechanics.md`, `skills/gdd-structure.md`, `skills/persona-test.md`, `skills/narrative-design.md`, `skills/audio-design.md`, `skills/game-juice-launch.md`, `skills/procedural-generation.md`, `skills/post-launch-ops.md`, `ref/dev-tools.md`, `ref/market-analysis.md`, `ref/steam-market.md`.
- `skills/numeric-simulation.md` and `ref/game-formulas.md` (replaced by `scripts/`; the old text stated "expected pulls = 1/p", which is wrong once a pity exists).
- `ref/data-freshness.md` (replaced by `ref/facts.md`), `engine/unity-skill-stub.md`, `engine/godot-skill-stub.md` (specs for engine skills that do not exist; engine code is out of scope).

### Known

- A Godot code question still loads the skill, although the description excludes engine code. Answers stayed on task in the evals.

## [1.1.0] - 2026-12-07

### Added

- Plugin icon (`.claude-plugin/icon.png`, 1024×1024) for the Claude plugin directory listing.
- `SKILL.md` rule: most numbers in `skills/` and `presets/` are unsourced starting points; only sourced or `Last verified` figures are facts.

### Changed

- `SKILL.md` body is a router (11.3 KB → 5.8 KB): a "which file to load" table replaces the body trigger table, persona bio, target-market list and duplicated freshness cadences. The 5-step workflow applies to new game concepts only.
- Engine routing points to the `engine/*-skill-stub.md` quick starts. No `unity.skill` / `godot.skill` / `unreal.skill` exists, so the skill no longer tells users to install them.

### Fixed

- Simulation code: open-world `enemy_scaling` divided by zero at a 10-level gap and returned negative HP below it; card-pack pity counted cards instead of packs and never reset; the exponential retention model gave D30 0.4% from D1 40% (now a power-law fit); the gacha block needed an unimported numpy (now standard library); breakeven used list price × 70%.
- Platform-fit scoring claimed 100 points; the tables sum to 70 (Steam) and 69 (mobile). Thresholds rescaled.
- Wishlist conversion had four different values across files; all point to GameDiscoverCo's 0.15x first-week median (25k+ wishlists).
- Fabricated Derek Yu quote and "loop of restarting" attribution, nonexistent villain references, Hollow Knight described as a solo-scope example, non-VN titles in VN references, Godot 4 `.gitignore` (`.godot/`, not `.import/`), stub files naming the skill `game-designer`.

## [1.0.0] - 2026-12-07

First versioned release. Earlier history is in the git log.

### Added

- `.claude-plugin/plugin.json`, so the skill installs as a Claude Code plugin from the `rhino-ty/skills` marketplace.
- `metadata.version` and `license` in the `SKILL.md` frontmatter.
- "When to use" section in `SKILL.md` with the full 8-language trigger list.
- Partial review record (2026-12) in `ref/data-freshness.md`, listing which facts were re-checked and which were not.

### Changed
- Shortened the frontmatter `description` to 865 characters (agentskills.io limit: 1,024).
- Web search references are runtime-neutral (`웹 검색("...")` query examples; Claude Code uses `WebSearch` / `WebFetch`).
- Search query examples use `[현재 연도]` instead of a hardcoded 2024/2025.
- README install section shows both global (`-g`) and project scopes.

### Fixed
- Unity: Personal cap is $200K revenue + funding, Plus is retired, the runtime fee is cancelled, and there is no royalty.
- Godot: no official Switch export; console ports go through third parties such as W4 Games (`ref/steam-market.md` no longer contradicts `engine/engine-selection.md`).
- Steam Next Fest runs about three times a year (February / June / October); the February 2027 edition was cancelled.
- FMOD and Wwise free-tier conditions, Affinity (now free), GitHub Git LFS free quota, and the App Annie query (now Sensor Tower).

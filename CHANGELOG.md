## [1.4.0] - 2026-12-15

### Added
- Regional (`1,200`) and global (`6,000`) carrying-capacity birth damping in `_resolve_mating` (`engine.py`) with linear conception scaling above 70% regional and 75% global capacity, a `6`-child per-agent cap, randomized candidate selection, and a `240`-hour mating cooldown.
- Agent `renown`, `relics`, and `children_count` tracking alongside 15-day shrine integrity streaks, relic forging/looting, and chronicle automation (`chronicler.py`).

### Fixed
- Defaulted `chronicler.py` `--day` fallback to the latest completed solar day (`max(1, current_day - 1)`) so daily chronicles generate cleanly without manual day arguments.

## [1.3.0] - 2026-12-01
### Added
- Immutable `agent_id` generation on `Agent` (`models.py`) with SQLite schema auto-migration, upsert persistence, and loading (`database.py`).
- Launch-forward `[Given Name] [Father's Paternal Surname] [Mother's Paternal Surname]` naming convention without numeric suffixes for newly spawned children (`models.py`).
- Periodic contagion outbreaks (*Mire Fever*, *Rust Blight*) in provinces above 80 population, 30% caravan transmission risk, -15 max energy cap and higher hourly hunger burn while infected, and `medicinal_herbs` cures (`engine.py`).
- Leader-initiated border quarantines using sorted corridor keys with supply-line preference and automatic expiration/lift guardrails (`engine.py`).

# Changelog

All notable changes to Morgul Engine and Morgul Engine Pro will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-10

### Added
- Headless deterministic circadian tick engine (foraging, rest cycles, spoilage).
- SQLite WAL mode for high-concurrency read/write separation via FastAPI.
- Open-core AGPL-3.0 engine with decoupled local LLM daily chronicle generation.
- Pro Edition: React Atlas dashboard, divine intervention endpoints, and containerized Docker orchestration.
- Pro Edition: Regional Orphan Emancipation (age >= 7.0 early coming-of-age in leaderless provinces).
- Pro Edition: Communal foster care allowing self-sustaining apprentices to nourish dependent infants.

### Fixed
- Toddler role boundary: enforced `age < 7.0` strictly as Child to prevent premature apprentice starvation.
- Safe dictionary lookups on raid resolutions preventing KeyError server crashes.
- Bounded memory log cap (2,000 entries) preventing unbounded RAM growth.
- Hardened CORS origins with explicit whitelist enforcement.

## [1.1.1] - 2026-11-12

### Fixed
- Resolved `UnboundLocalError` in `_resolve_raid_clash()` caused by referencing `conquering_guild` prior to dictionary lookup, which silently aborted raid resolution on impact.
- Prevented occupied native citizens from being conscripted into defending `Wasteland Raiders` garrisons or recruited into marauder warbands.

## [1.1.0] - 2026-11-11
### Added
- **Wasteland Raider Combat Asymmetry:** Scaled combat power by 0.70x to reflect malnutrition and lack of militia discipline.
- **Pyrrhic Attrition Mechanics:** Added 15 HP combat wear on successful sacks and increased repelled assault damage from 30 to 45 HP.
- **Sterility Mating Block:** Enforced bidirectional reproduction guards in `_resolve_mating` preventing sterile agents from initiating or receiving mating proposals.

### Changed
- **Database Loader Persistence:** Explicitly reconstructed `agent.is_sterile` from SQLite rows in `database.py`.
- **API Serializer Fix:** Fixed variable generator binding for `is_sterile` attribute in `/api/sim/state`.

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.8] - 2026-12-01

### Added

- An "AI use" section in the README describing how AI is used in development.

### Changed

- Bumped development dependencies and `uv.lock`: `ruff` 0.17.4 → 0.17.6, `ty` 0.0.99 → 0.0.112 and
  `josepy` 2.2.0 → 2.3.0. The minimum versions of `ruff` and `ty` in `pyproject.toml` were raised to
  match. Supersedes Dependabot PRs #142, #143, #144, #147 and #148.
- Renamed the ty rule `invalid-property-type-override` to its new name,
  `incompatible-property-override`, in `pyproject.toml` (still set to `ignore`; see #126).
- Bumped GitHub Action pins: `astral-sh/setup-uv` v10.3.3 → v10.4.0 and the
  `home-assistant/actions/hassfest` master HEAD. Supersedes #145 and #146.

---

## [1.0.7] - 2026-11-19

### Changed

- Refreshed development dependencies and `uv.lock`: `ruff` 0.17.1 → 0.17.4, `ty` 0.0.89 → 0.0.99,
  `pytest-homeassistant-custom-component` 0.13.373 → 0.13.375 (with the `homeassistant` 2026.10.4 it
  pins), plus transitive updates (`uv` 0.13.5, `soupsieve` 4.0, `certifi` 2026.10.19). The minimum
  versions of `ruff`, `ty` and `pytest-homeassistant-custom-component` in `pyproject.toml` were raised
  to match. Supersedes Dependabot PRs #129, #132, #133, #134, #136, #137, #139 and #140.
- Bumped GitHub Action pins: `astral-sh/setup-uv` v10.3.3, `softprops/action-gh-release` v3.0.4 and the
  `home-assistant/actions/hassfest` master HEAD. Supersedes #130, #131, #135 and #138.

---

## [1.0.6] - 2026-10-19

### Changed

- `config_flow.py` now imports `probatio` for its form schemas, falling back to `voluptuous` on Home
  Assistant releases older than 2026.9 (the supported floor stays 2026.3.0). Home Assistant 2026.9+
  replaced `voluptuous` with `probatio` and aliases the old name at runtime, so forms already worked;
  the change makes the schemas type-check against `async_show_form` on 2026.10+. Resolves #125.
- Refreshed development dependencies and `uv.lock`: `ruff` 0.16.4 → 0.17.1, `ty` 0.0.74 → 0.0.89,
  `lxml` 6.1.2 → 6.1.3, `pytest-homeassistant-custom-component` 0.13.355 → 0.13.373 (with the
  `homeassistant` 2026.10.2 it pins), plus transitive updates (`urllib3` 2.8.0, `pip` 26.2.1, ...).
  Supersedes Dependabot PRs #82, #105, #118, #122 and #123.
- Disabled ty's `invalid-property-type-override` rule, which newer ty versions raise against the
  standard Home Assistant `@property` entity overrides (see #126).
- Bumped GitHub Action pins: `astral-sh/setup-uv` v10.3.0, `softprops/action-gh-release` v3.0.3 and the
  `home-assistant/actions/hassfest` master HEAD. Supersedes #102, #120 and #121.

### Added

- Config flow tests that submit invalid input through the flow manager and fetch the user form through
  Home Assistant's REST API, covering schema validation and frontend serialisation on the `probatio` engine.

---

## [1.0.5] - 2026-09-03

### Fixed

- Coordinator no longer discards the real `feed_title`/`feed_updated` feed metadata parsed by
  `api.py`. Both fetch paths (`_fetch_consolidated` and `_fetch_per_platform`) previously threw
  away the second element of `fetch_feed_data`'s return tuple and substituted hardcoded
  constants (`"LootScraper"` / `""`), so those two of the three documented `active_free_games`
  sensor attributes were permanently inert. The consolidated single-feed path now passes its
  real metadata straight through; the per-platform path (multiple independent feeds, no single
  feed-level title/timestamp) takes the latest `feed_updated` across successful fetches and the
  first non-empty `feed_title`, falling back to `"LootScraper"`/`""` only when no fetch returned
  metadata. Resolves #92, from the HACS review at
  https://github.com/hacs/default/pull/9444#pullrequestreview-5058711984 (tracked under #91).
- The Reconfigure flow (`config_flow.py`'s `async_step_reconfigure`) rendered untranslated —
  `strings.json` and `translations/en.json` only defined `config.step.user`, so the reconfigure
  form showed no title, no description, and raw field keys instead of labels. Added a
  `config.step.reconfigure` block to both files, reusing the `user` step's field
  labels/descriptions. Also added a dedicated README "Reconfiguration" section documenting
  both the Options and Reconfigure paths (previously undocumented entirely), matching the
  section structure used in this author's other HACS integrations. Resolves #94, from the
  same HACS review (tracked under #91).

### Removed

- Removed `dark_icon.png` and `dark_logo.png` from `custom_components/free_games/brand/`.
  Both were byte-identical copies of `icon.png`/`logo.png` respectively. Home Assistant's
  local brand image support (the Brands Proxy API, available since HA 2026.3.0 — this
  integration's own minimum version as of this release) does read this `brand/` directory,
  and `dark_icon.png`/
  `dark_logo.png` are legitimate dark-theme filenames it recognizes — but it also falls back
  `dark_icon.png` → `icon.png` and `dark_logo.png` → `dark_icon.png` → `logo.png` → `icon.png`
  when a dark-prefixed file is absent. Since the removed files were pixel-for-pixel identical
  to their light counterparts, this fallback renders the exact same image dark theme would
  have shown anyway — no visible change, just a smaller install payload. `icon.png`/
  `logo.png` remain bundled and continue to serve both themes via that fallback.
  Resolves #96, from the HACS review at
  https://github.com/hacs/default/pull/9444#pullrequestreview-5058711984 (tracked under #91).

### Added

- Added a `pytest` job to `.github/workflows/lint.yml`, alongside the existing `ruff` and `ty`
  jobs. Previously none of the three workflows ran the test suite before a release, so the
  coverage cited in release notes was a local property rather than a CI gate. The job also
  enforces both coverage thresholds documented in `CONTRIBUTING.md`: the 95% overall floor via
  `--cov-fail-under` (`[tool.coverage.report] fail_under` in `pyproject.toml`), and the
  ~90% per-module floor via a new `scripts/check_coverage_floor.py`, since coverage.py has no
  built-in way to gate an individual file's percentage. Resolves #97, from the HACS review at
  https://github.com/hacs/default/pull/9444#pullrequestreview-5058711984 (tracked under #91).

### Performance

- `fetch_feed_data` (`api.py`) now runs the Atom feed's BeautifulSoup/lxml parse via
  `asyncio.to_thread` instead of calling `parse_feed` directly, so it no longer blocks the
  event loop. Timed at ~20ms on the live consolidated feed with the default hourly poll — not
  significant on its own, but the per-platform fallback path gathers up to fifteen of these
  and previously ran them back to back on the loop. `parse_feed` itself stays synchronous so
  unit tests can keep calling it directly. Resolves #98, from the HACS review at
  https://github.com/hacs/default/pull/9444#pullrequestreview-5058711984 (tracked under #91).

### Changed

- Lowered the minimum supported Home Assistant version declared in `hacs.json` and the
  README's Requirements section from `2026.7.2` to `2026.3.0` — the first HA release built on
  Python 3.14, matching this integration's own Python floor (`requires-python = ">=3.14.2"`).
  Confirmed against `home-assistant/architecture` and HA's own 2026.3 release notes that
  2026.3.0 is where that Python 3.14 requirement began. Unlike the previous floor (raised in
  v1.0.2 to exactly match the dev/test harness), this one is deliberately set to the Python
  compatibility boundary rather than the actively-tested version: everything below it is
  untested, not known-broken, and only the latest HA release is verified against in CI/local
  dev. Resolves #100, from the HACS review at
  https://github.com/hacs/default/pull/9444#pullrequestreview-5058711984 (tracked under #91),
  after confirming the pending Dependabot dependency bumps resolve cleanly against a stable
  `homeassistant` core (`2026.8.1`) with no forced beta version.

---

## [1.0.4] - 2026-07-22

### Changed

- SHA-pinned every GitHub Action reference across all three workflow files (`validate.yml`,
  `lint.yml`, `release.yml`), including `home-assistant/actions/hassfest@master` and
  `hacs/action@main`, which were floating branch refs that Dependabot's `github-actions`
  ecosystem could never version-bump at all. Both actions' release tags are years stale
  (hassfest: `1.0.0` from 2020; hacs/action: `22.5.0` from 2022), so both are pinned to their
  current default-branch HEAD commit instead, with an inline comment documenting the pin date
  and reason. Also bumped `astral-sh/ruff-action` (v3 → v4.1.0) and `astral-sh/setup-uv`
  (already SHA-pinned, but to a stale v8.3.2 → v9.0.0) to their current major releases, and
  SHA-pinned `actions/checkout` and `softprops/action-gh-release` to their current tags.
  Resolves #72.
- Removed the `requires-python = "...,<3.15"` and `josepy<3.0.0` upper-bound constraints from
  `pyproject.toml`. Verified empirically that removing the Python ceiling doesn't reintroduce
  the resolution forking this project has fought before — no package in the dependency tree
  publishes anything Python-3.15-specific yet, so `uv lock` still resolves to a single,
  unforked graph. The `josepy` ceiling was already redundant: `hass-nabucasa` (pulled in by
  `homeassistant`) declares its own `josepy<3,>=2` constraint, so removing our copy avoids
  needing to remember to raise it later.
- Moved the devcontainer's `.venv` off the bind-mounted workspace folder (which is bridged from
  the Windows host via 9p, a filesystem protocol poorly suited to many-small-file workloads)
  onto the container's own native filesystem (`/home/dev/.venv`), matching the pattern in
  `home-assistant/core`'s own `Dockerfile.dev`. A `uv sync` that previously took over 22 minutes
  now completes in seconds.

---

## [1.0.3] - 2026-07-22

### Added

- Diagnostics now include a capped sample of actual offer data alongside the existing
  `offer_counts_by_platform`: `sample_offers` (flat, first 10 across all platforms) and
  `sample_offers_by_platform` (first 3 per platform, guarding against the flat list starving out
  a platform whose feed happens to iterate after others with more offers). Every `GameOffer`
  field is public promotional metadata from the feed — reviewed field-by-field, nothing
  personally identifiable, so no redaction was needed (documented inline in `diagnostics.py`).
  Added a `json.dumps(result)` regression test to catch a non-serialisable value before it could
  reach a user's downloaded diagnostics file. Resolves #71.

---

## [1.0.2] - 2026-07-21

### Changed

- Bumped the devcontainer's base image from `mcr.microsoft.com/devcontainers/python:3.13` to `:3.14`, and
  `requires-python` from `>=3.13.2,<3.14` to `>=3.14.2,<3.15` (`.python-version` from `3.13` to `3.14`),
  to track current `homeassistant` (`2026.7.2`, up from `2026.2.3`) and
  `pytest-homeassistant-custom-component` (`0.13.346`). Verified with a real `uv lock`/`uv sync`/`pytest`
  run (single resolution, no `pymicro-vad`/`pyspeex-noise`, 148 passed, 100% coverage) plus `ty check` and
  `ruff` — no breakage from the version jump.
- Raised the minimum supported Home Assistant version declared in `hacs.json` and the README's Requirements
  section from `2024.6.0` to `2026.7.2`, matching what the dev/test harness now actually verifies — the old
  floor was carried forward from before this project had any test coverage against it, and there's no
  ongoing verification that anything between `2024.6.0` and `2026.7.2` still works.
- Removed test-only workarounds that existed solely for running `pytest` on native Windows, now that dev/test
  runs exclusively inside the devcontainer (#67): the `HassEventLoopPolicy._loop_factory`/`SelectorEventLoop`
  patch and the `socket.socketpair()` TCP-emulation shim in `tests/conftest.py` (both gated behind
  `sys.platform == "win32"`, so pure dead code once tests never run on Windows), and the
  `mock_client_session` fixture in `tests/test_config_flow.py` (verified empirically that all 19
  `test_config_flow.py` tests still pass without it — the real network-call protection it was layered on top
  of is already handled by the separate per-test `fetch_feed_data` mock). `homeassistant` itself is moving
  the same direction (`homeassistant.runner` now imports POSIX-only stdlib modules unconditionally — see the
  entry above), so maintaining Windows-specific test scaffolding no longer serves any purpose.

## [1.0.1] - 2026-07-21

### Changed

- Upgraded the dev/test dependency chain off the old `homeassistant==2024.11.0b7` beta pin
  to `homeassistant==2025.2.5` / `pytest-homeassistant-custom-component==0.13.215` /
  `aiohttp==3.11.12` — the latest stable pairing available before `homeassistant` started
  unconditionally depending on `pymicro-vad`/`pyspeex-noise`, which have no published Windows
  wheels. Raised `requires-python` to `>=3.13,<3.14` to match the new test harness's floor. No
  runtime/functional change to the integration itself.
- Worked around an upstream Windows incompatibility in
  `pytest-homeassistant-custom-component`'s `mock_zeroconf_resolver` fixture (present in every
  release from 0.13.181 through the latest 0.13.346): it eagerly constructs a real
  `aiodns.DNSResolver`, which requires a `SelectorEventLoop` on Windows, but the harness also
  installs `homeassistant.runner.HassEventLoopPolicy` and neuters
  `asyncio.set_event_loop_policy`, so the usual pytest-asyncio override has no effect. Patched
  `HassEventLoopPolicy._loop_factory` directly in `tests/conftest.py` instead.
- Grouped `homeassistant`, `pytest-homeassistant-custom-component`, `aiohttp`,
  `pytest-asyncio`, `pytest`, and `josepy` in `.github/dependabot.yml` so future Dependabot
  updates propose one resolvable bump instead of several that each fail independently (#58,
  #55) — `pytest-homeassistant-custom-component` pins exact versions of the first four, and
  `homeassistant` transitively requires `josepy>=1.13.0,<2` via `hass-nabucasa`/`acme`, so
  isolated single-package bumps are structurally unsatisfiable.
- Capped `requires-python` to `<3.14` after a Dependabot run failed resolving a
  `python_full_version >= '3.14.2'` split: an open-ended floor forces `uv lock` to also find a
  resolution valid for hypothetical future Python versions, and for 3.14+ that meant jumping to
  `homeassistant==2026.2.3` (which reintroduces the `pymicro-vad` Windows problem and pulls in
  `hass-nabucasa==1.12.0`'s `josepy>=2,<3`, conflicting with our `josepy<2.0.0` pin). Capping
  the floor to the Python version we actually pin (`.python-version` = `3.13`) removes the
  multi-version fork at the root instead of chasing each conflict it produces.
- Added `constraint-dependencies = ["homeassistant<2025.4.0"]` under `[tool.uv]` after a
  Dependabot "uv group" bump (#62) crossed the `pymicro-vad`/`pyspeex-noise` boundary anyway,
  breaking `uv sync` on Windows on `main` — the Dependabot grouping only bundles PRs together,
  it doesn't constrain what the resolver picks. A follow-up single-package security PR (#65,
  targeting a `zeroconf` mDNS cache-poisoning fix, GHSA-qc2x-6f54-m6h9) then swung the other
  way, resolving an older `pytest-homeassistant-custom-component==0.13.195` than our intended
  pin and silently dropping `zeroconf` from the graph entirely rather than patching it — because
  `homeassistant==2025.2.5` pins `zeroconf==0.144.1` exactly, that CVE can't be fixed
  independently while under the Windows ceiling; it's dev/test-only exposure, since `zeroconf`
  isn't a runtime dependency of the shipped integration (`manifest.json` only requires
  `beautifulsoup4`/`lxml`). The explicit ceiling makes future resolutions land back on the
  known-good pin (`pytest-homeassistant-custom-component==0.13.215` /
  `homeassistant==2025.2.5`) deterministically instead of wherever an unconstrained resolver
  happens to swing. Revisit alongside #64.
- Moved local dev/test onto a devcontainer (`.devcontainer/`) and dropped the `homeassistant<2025.4.0`
  constraint and `requires-python` upper-bound history above — both turned out to be about native Windows
  being unable to import `homeassistant.runner`'s unconditional, unguarded `fcntl`/`resource` stdlib usage
  (no Windows equivalent, present in every current release), not about the pinned dependency versions
  themselves. `pyproject.toml` now only pins `requires-python` to the Python line the devcontainer's base
  image actually provides (`>=3.13.2,<3.14`) for resolution stability, with no Windows-specific constraint at
  all. Dev/test now tracks current `homeassistant` (`2026.2.3` as of this change) again. Native Windows
  `uv sync`/`pytest` is no longer a supported path — see `CONTRIBUTING.md`.

---

## [1.0.0] - 2026-07-15

First stable release — semver guarantees begin here. Highlights since 0.1.0: Ubisoft/Fab/Steam
Points platform support, a configurable feed base URL and scan interval, automatic entry
reload on options changes, diagnostics, repair issues, config-flow translations and icon
translations, a reconfigure flow, a Platinum-targeted Home Assistant Quality Scale pass
(including an adversarial re-review that fixed a per-platform availability gap and log spam),
and two new optional entity platforms — a calendar showing offer expiry windows and per-platform
event entities for reliable new-offer notifications. See the entries below for full detail on
every 0.x release. The one breaking change across the 0.x series was in 0.6.0 (the `platform`
attribute's meaning changed from store name to device platform, with the store name moving to
a new `store` field).

### Added

- A **Requirements** section in the README documenting the minimum supported Home Assistant
  version (2024.6.0), and documentation for the calendar and new-offer event entities
  (previously undocumented after #27/#28 landed).

### Changed

- Replaced the placeholder brand icon/logo assets with real "Free Games - LootScraper"
  branding (light and dark variants).

---

## [0.9.10] - 2026-07-15

### Added

- A new `event.free_games_<platform>_new_offer` entity is now available per selected
  platform (e.g. `event.free_games_steam_games_new_offer`), firing a `new_offer` event
  exactly once per newly-seen offer, with the full offer as event attributes. This replaces
  the fragile `offers[0]`-templated notification pattern in the README's automation example,
  which could miss offers arriving in the same poll or misfire when the feed reordered
  existing offers without any new one appearing.

---

## [0.9.9] - 2026-07-15

### Added

- A `calendar.free_games` entity now surfaces offer expiry windows (`offer_from`/`offer_to`)
  across all selected platforms, enabling the calendar dashboard card and calendar
  event-start/event-end automation triggers. Offers missing an end date are omitted from the
  calendar (they still appear normally in the existing `offers` attribute); offers missing a
  start date fall back to the date this integration first saw them.

---

## [0.9.8] - 2026-07-15

### Fixed

- A per-platform sensor now correctly goes unavailable when only that platform's own feed
  fetch fails during per-platform fallback, instead of silently reporting a count of 0
  (indistinguishable from "no free games today"). Found by #23's adversarial re-review of
  the `entity-unavailable` quality-scale rule.
- The integration no longer logs a full traceback and a fallback warning on every failed
  poll on top of Home Assistant's own once-per-outage/once-on-recovery coordinator logging —
  both are now debug-level, eliminating redundant log spam during a sustained outage. Found
  by #23's adversarial re-review of the `log-when-unavailable` quality-scale rule.

---

## [0.9.7] - 2026-07-15

### Added

- A dedicated "Reconfigure" flow is now available (alongside the existing "Configure"
  options flow), satisfying Home Assistant's `reconfiguration-flow` quality-scale rule.
  Both flows edit the same settings (stores to track, feed base URL, scan interval) since
  this integration stores all of its configuration in options rather than splitting
  required connection data from optional settings.

---

## [0.9.6] - 2026-07-14

### Added

- A repair issue is now created when the Free Games feed fails to fetch for 3 consecutive
  polls, appearing in Home Assistant's Settings > System > Repairs. The message differs
  depending on whether `base_url` is the public default (suggesting a possible temporary
  outage or local network issue) or a custom self-hosted value (suggesting the self-hosted
  instance or the configured URL should be checked). The issue clears automatically on the
  next successful fetch.

---

## [0.9.5] - 2026-07-14

### Added

- A diagnostics platform (`diagnostics.py`) is now implemented, letting users download
  structured debugging state from Home Assistant's UI: configured options, coordinator
  health (`last_update_success`, `last_exception`), and per-platform offer counts (not full
  offer payloads). A custom (self-hosted) `base_url` is redacted, since it could reveal a
  private network address or hostname; the public default URL is shown in full.

---

## [0.9.4] - 2026-07-14

### Added

- Test coverage raised from 93% to 95%+ overall: added tests for the options flow's
  reachability-failure path, sensor behavior before the coordinator's first refresh,
  several genuine `api.py` parsing edge cases (titles without a separator, categories
  without a platform tag, unparseable titles, category-tag-derived genres, bytes input to
  `parse_feed`), and both of `api.py`'s defensive exception-handling branches (verified
  unreachable via real input; tested via forced failures instead). Replaced the one test
  that had been silently skipped on Windows (this project's only dev platform) since it
  relied on `aioresponses`, which is incompatible with Windows' `ProactorEventLoop` — direct
  `session.get()` mocking now covers the same paths cross-platform, and the now-unused
  `aioresponses` dev dependency is removed.

---

## [0.9.3] - 2026-07-14

### Fixed

- `strings.json`/`translations/en.json` now translate the `base_url` and
  `scan_interval_minutes` config/options flow fields (previously only `platforms` was
  translated, so these two fields showed their raw key in the UI), and add an
  `error.cannot_connect` message for the feed-reachability check.
- Sensor icons are now provided via `icons.json` instead of hardcoded `_attr_icon` values in
  `sensor.py`, per Home Assistant's icon-translations convention. Icon values are unchanged.

---

## [0.9.2] - 2026-07-14

### Added

- `ty` strict type checking is now enforced in CI (`.github/workflows/lint.yml`), alongside
  the existing `ruff` job. `ty` is configured in `pyproject.toml` (`python-version = "3.12"`,
  `blanket-ignore-comment` promoted to error) and added as a pinned dev dependency, closing
  the gap where type-checking diagnostics were previously visible only via ad-hoc IDE
  integration and not actually enforced on pushes or pull requests.

### Fixed

- The Windows-only `socketpair` test shim in `tests/conftest.py` is now fully typed to
  match `socket.socketpair`'s real signature, resolving the one finding `ty` surfaced
  against the existing codebase. No behavior change — the shim still forwards to the real
  `socketpair`.

---

## [0.9.1] - 2026-07-14

### Fixed

- The `offers` attribute is now excluded from Home Assistant's recorder history
  (`_unrecorded_attributes`). Recorder enforces a 16,384-byte cap on serialized state
  attributes; `sensor.active_free_games` and the `amazon_game` per-platform sensor already
  exceed it at ordinary offer volumes, which silently dropped all attribute history for
  those sensors and logged recorder warnings on every recorded state change. The live
  `offers` attribute (dashboard cards, `state_attr()` templates, automations) is
  unaffected — only recorder-side history persistence changes.

---

## [0.9.0] - 2026-07-14

### Added

- Three new tracked platforms upstream LootScraper already scrapes but this integration never
  registered: `ubisoft_game` (Ubisoft Games), `fab_asset` (Fab Assets), and `steam_points`
  (Steam Points Shop). Their offers were previously silently dropped, including via the
  consolidated feed.

---

## [0.8.0] - 2026-07-13

### Changed

- Default polling interval raised from 15 minutes to 1 hour — proportional to how often
  upstream LootScraper data actually changes (Steam, the fastest-moving source, re-scrapes
  every 30 minutes). The interval is now configurable (config flow + options flow, 30–1440
  minutes).
- Config entry now reloads automatically when options change (platforms, base URL, or scan
  interval), instead of requiring a manual Home Assistant restart.

---

## [0.7.0] - 2026-07-13

### Added

- Configurable feed base URL (config flow + options flow) for self-hosted LootScraper
  instances, defaulting to `https://feed.eikowagenknecht.com` so existing installs are
  unaffected. The URL is validated for reachability before being saved.

---

## [0.6.0] - 2026-07-13

### Changed

- Reduced network calls: when 2 or more platforms are selected, the integration now fetches
  the LootScraper consolidated feed once instead of one feed per platform, using the
  `<category>` metadata added upstream to split entries back into per-platform groups
  locally. Falls back to per-platform fetches if the consolidated feed fetch fails.
- **Breaking:** the `platform` field on each offer now means the device platform (`PC`,
  `Android`, `iOS`) instead of the store name. The store name (e.g. `Steam`, `Epic Games`)
  is now under a new `store` field.

### Fixed

- Offer parsing now reads `source`/`platform`/`type` from the feed's `<category>` metadata
  tags instead of guessing from the entry title, which was fragile and (for `platform`) was
  actually returning the store name rather than a device platform.

---

## [0.5.0] - 2026-06-27

### Added

- Test suite with 21 tests covering the API parser, coordinator, config/options flow, and
  sensors. Uses `pytest-homeassistant-custom-component` with phase markers so Phase 1 and
  Phase 2 gates are independently verifiable.
- `pyproject.toml` as the single source of dev dependencies; `uv` manages the environment.

### Changed

- Coordinator now fetches only the platform feeds the user selected, instead of fetching
  all 12 feeds plus the merged feed on every poll cycle.
- When every selected platform feed fails to fetch, the coordinator now raises `UpdateFailed`
  so sensors correctly go unavailable rather than reporting 0 with stale data.
- Sensor attribute renamed: `unique_offer_count` → `total_offer_count` (the value was never
  deduplicated — the old name was misleading).

### Fixed

- `manifest.json` logger key corrected to `custom_components.free_games` (was `free_games`).
- `PLATFORMS` list updated to use `Platform.SENSOR` enum instead of the raw string `"sensor"`.
- Both sensors now declare `SensorStateClass.MEASUREMENT` and `native_unit_of_measurement = None`,
  making them eligible for long-term statistics in Home Assistant.
- `OptionsFlow.__init__` removed; the flow no longer stores a stale config-entry reference.
  `async_step_init` now retrieves the entry via `self.hass.config_entries.async_get_entry(self.handler)`.

### Removed

- Unused constants `CONF_SHOW_EXPIRED`, `OPTION_FEED_URL`, and `FEED_URL_MERGED` from `const.py`.

---

## [0.4.0] - 2026-06-24

### Changed

- Config flow now includes a multi-select list of stores during initial setup,
  so users pick which platforms to track before the integration is created.
- Options flow updated to use the same multi-select (replaces individual toggles).
- `config_flow.py` refactored to share a single `_platforms_schema()` helper
  between both flows.

---

## [0.3.0] - 2026-06-24

### Fixed

- Per-platform sensors now correctly show offer counts and game details. The coordinator
  now fetches each platform feed individually and tags offers with a `platform_key`, so
  matching is exact rather than relying on string mangling of the platform name.
- Fixed typo in `itch_game` feed URL (`loot_scraper_itch_game.xml` -> `lootscraper_itch_game.xml`).
- `Active Free Games` sensor now includes the `offers` list in its attributes.

---

## [0.2.0] - 2026-06-24

### Fixed

- Removed duplicate `hacs.json` from `custom_components/free_games/` - HACS only reads
  from the repository root.

### Changed

- `hacs.json` now declares `zip_release: true` and `filename: free_games.zip` so HACS
  installs from the release asset rather than the source tree.
- Lint workflow replaced `pip install homeassistant` with `astral-sh/ruff-action`,
  reducing CI run time from ~90s to ~5s.

---

## [0.1.0] - 2026-06-23

### Added

- Initial release of the Free Games - LootScraper integration.
- Polls the [LootScraper](https://feed.eikowagenknecht.com/) Atom XML feed every 15 minutes.
- `sensor.active_free_games` - total count of free game offers across all platforms.
- Per-platform sensors for 12 platforms: Steam Games, Epic Games, GOG Games, Humble Games,
  Itch.io Games, Amazon Games, Amazon In-Game Loot, Steam In-Game Loot, Epic (Android),
  Epic (iOS), Apple App Store, Google Play.
- Full offer details as sensor attributes: title, claim URL, image, description, genres,
  recommended price, and validity dates.
- Config flow setup - no YAML required.
- Options flow to enable or disable per-platform sensors individually.
- GitHub Actions workflows: HACS validation, hassfest, Ruff lint, and release packaging.

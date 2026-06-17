# Changelog

All notable changes to EasementEdict will be documented here.
Format loosely based on Keep a Changelog — loosely because I keep forgetting.

---

## [1.4.2] - 2026-06-17

### Fixed
- encroachment detection was silently swallowing errors when parcel geometry was null — no exception, just... nothing. spent 4 hours on this. FOUR. (#EE-1183)
- cure notice PDF renderer was duplicating the respondent address block when county name contained an ampersand. classic. shoutout to Renata for finding this in staging at 11pm
- setback violation threshold was using feet when it should have been using meters for metric-locale jurisdictions. I know. I know. don't @ me
- fixed a race condition in the notice queue processor that would occasionally fire duplicate mailings — this was CR-2291, blocked since March 14, finally reproducible thanks to load test Dmitri ran last week

### Improved
- encroachment polygon overlap calculation now uses a proper Sutherland-Hodgman clip instead of the bounding-box approximation we've been shipping since 1.2.0 (TODO: ask Priya if county assessor feeds already clip to parcel bounds or if we double-clip now)
- cure notice generation now correctly pulls the statutory cure window from jurisdiction config instead of hardcoding 30 days everywhere — sorry Nevada, sorry Louisiana, you were both wrong for a long time
- added retry logic to the GIS tile fetch with exponential backoff; the old version just died on 429s and left notices in a perpetual pending state
- notice template resolver now falls through a proper priority chain: jurisdiction override → state default → federal baseline. était pas du tout le cas avant

### Added
- new `encroachment_severity` field on detection results: `minor`, `moderate`, `material`, `egregious` — thresholds configurable per jurisdiction
- dry-run mode for cure notice batch jobs (`--dry-run` flag), outputs a CSV preview instead of queuing actual mailings. should have existed in v1.0, honestly

### Notes
- bumped minimum postgres to 14.2 because we use `json_table` now. update your infra. yes this is a patch release, I didn't want to bump minor just for this
- <!-- JIRA-8827: geo_utils refactor still pending, don't ship 1.5 until that's done -->

---

## [1.4.1] - 2026-05-02

### Fixed
- parcel ID normalization was stripping leading zeros in some FIPS county codes, causing lookup misses against state GIS APIs
- cure notice date formatting was broken for locales using DD/MM/YYYY — only caught because a tester in the UK trial noticed
- `EncroachmentRecord.serialize()` was not including the `detected_at` timestamp in the output dict. no idea how this passed review

### Changed
- default notice delivery method changed from `postal_only` to `postal_and_email` where email is on file
- logging level for geometry engine dropped from DEBUG to INFO — the old setting was generating ~800MB/day of logs in prod. oops

---

## [1.4.0] - 2026-03-28

### Added
- initial cure notice generation pipeline (EE-1001 through EE-1047, it was a whole sprint)
- multi-jurisdiction ruleset loader — JSON configs under `/rulesets/` per state, falls back to federal defaults
- encroachment detection v2: polygon-aware, handles irregular parcel shapes, roads, and utility corridors
- batch processing mode for county-wide encroachment sweeps

### Fixed
- GIS coordinate reference system handling — was assuming EPSG:4326 everywhere, broke on a few midwest counties that deliver in state plane coordinates
- notice template engine now handles missing optional fields gracefully instead of throwing KeyError

### Known Issues
- metric locale support incomplete (see 1.4.2 fix above, finally got to it)
- cure window still hardcoded in some edge paths — triage ongoing

---

## [1.3.x] - 2026-01-09

Basic encroachment flagging, no polygon support. Honestly don't look at this code.
Manual notice generation only. Pre-pipeline.

---

## [1.0.0] - 2025-09-14

Initial internal release. Just us. Just vibes.
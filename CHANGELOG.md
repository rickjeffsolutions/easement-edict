# Changelog

All notable changes to EasementEdict are noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-05-22

- Hotfix for cure notice generation blowing up when the grantor name contained a comma (#1337) — embarrassing bug, sorry about that
- Fixed encroachment damage calculator not applying the correct per-diem rate for states with statutory interest caps
- Minor fixes

---

## [2.4.0] - 2026-04-03

- Added support for ingesting ESRI Shapefile exports alongside the existing GeoJSON pipeline so municipal engineers don't have to convert everything by hand (#892)
- Overhauled the conflict surface logic to catch overlapping access corridors that share a recorded easement centerline — was missing a whole class of these before
- Parcel boundary reconciliation now handles metes-and-bounds descriptions with non-closure errors under 0.05 feet instead of rejecting the record outright (#1021)
- Performance improvements

---

## [2.3.0] - 2026-01-18

- Document parser now correctly extracts dominant and servient tenement references from older recorded easement language (pre-1980 county formats were a nightmare, finally dealt with it)
- Pending encroachment dispute tracker got a proper status workflow — open, noticed, cured, litigated — instead of the single boolean flag that was there before (#441)
- Utility as-built ingestion handles missing datum references more gracefully instead of silently geocoding everything to the wrong coordinate system

---

## [2.2.3] - 2025-09-09

- Patched the deed chain traversal that was occasionally returning duplicate grantor-grantee links when a property had been through a tax sale (#788)
- Cure notice templates updated for new statutory language requirements in TX and FL — other states are probably fine but I haven't checked all of them
- Minor fixes
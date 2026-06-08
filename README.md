# EasementEdict
> Finally, a way to know who owns the 6 feet of dirt under your parking lot before the city caves it in

EasementEdict ingests county parcel records, utility as-builts, and recorded easement documents to automatically surface conflicts, encroachments, and undisclosed access rights on any property. It flags pending encroachment disputes, calculates encroachment damages, and generates cure notices without a title attorney. Municipal engineers and real estate closers are about to have their minds absolutely destroyed by how fast this is.

## Features
- Automated conflict detection across overlapping easement geometries and parcel boundaries
- Parses and indexes over 340 distinct county recorder document formats with zero manual configuration
- Native integration with ESRI ArcGIS Online for live spatial overlay rendering
- Cure notice generation with jurisdiction-specific statutory language pulled from a maintained legal reference database. Lawyer not included.
- Encroachment damage calculation engine with configurable per-diem and fair-market valuation models

## Supported Integrations
Simplifile, ESRI ArcGIS, Tyler Technologies EnerGov, ParcelQuest, GrantorBase, Regrid, Accela Civic Platform, DataTrace DTID, SpatialSync, RealForge API, CivicDraw, FEMA Flood Map Service

## Architecture
EasementEdict is built as a set of loosely coupled microservices behind a single API gateway, with each ingestion pipeline running independently so a bad county feed doesn't take down the whole stack. Spatial geometry processing runs on a PostGIS backend, conflict detection logic lives in a stateless Node service, and all document parsing state is persisted in MongoDB because I needed fast document storage and I make no apologies for it. The frontend is a lean React app that talks directly to the gateway — no BFF layer, no nonsense.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.
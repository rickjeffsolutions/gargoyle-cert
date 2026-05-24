# CHANGELOG

All notable changes to GargoyleCert will be documented in this file.

---

## [2.4.1] - 2026-04-30

- Fixed a regression where cornice inspection intervals were being calculated against the wrong municipal code baseline after the jurisdiction lookup refactor — this was only affecting properties in multi-district zones but it was bad (#1337)
- Contractor certification expiry warnings now fire at 60 days out instead of 30, because apparently 30 days is not enough time for anyone to renew anything ever
- Minor fixes

---

## [2.4.0] - 2026-03-11

- Added support for the new ASTM C1364 condition scoring rubric alongside the legacy 5-point scale; buildings already in the system keep their existing scores, new inspections default to the updated rubric (#892)
- Insurance disclosure report generator now includes grotesque and finial elements separately in the appendix rather than lumping them under "miscellaneous ornamental" — several insurers were kicking these back and it was getting annoying
- Bulk re-inspection scheduling finally works correctly when an element has been flagged for remediation mid-cycle (#441)
- Performance improvements

---

## [2.3.2] - 2026-01-08

- Patched the element condition history view — scroll position was resetting every time you expanded a detail panel, which made reviewing long inspection records genuinely miserable
- Fixed an edge case where a gargoyle marked "remediated" by one contractor would still show as overdue if a second contractor had an open work order against the same element
- Minor fixes

---

## [2.2.0] - 2025-07-19

- Major overhaul of the inspection interval engine to properly handle jurisdictions that mandate different cycles for structural vs. decorative elements — this was long overdue and the old approach was held together with string (#774)
- Added a building owner portal view that surfaces only the insurance disclosure items they actually need to sign off on, without exposing the full inspection workflow; feedback was that the previous UI was overwhelming non-technical users
- Started tracking contractor insurance certificates directly in GargoyleCert rather than just a yes/no checkbox — you can now attach the PDF and set an expiry reminder
- Improved database query performance on the element registry for properties with more than ~200 catalogued items
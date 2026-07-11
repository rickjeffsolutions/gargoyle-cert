# CHANGELOG

All notable changes to GargoyleCert are documented here.
Format loosely based on keepachangelog.com — loosely because I keep forgetting.

<!-- last touched 2026-07-11, v2.7.1 pushed after Renata finally reproduced the expiry bug on her staging box, see GC-1094 -->

---

## [2.7.1] - 2026-07-11

### Fixed

- **Inspection scoring:** weighted sub-category scores were being floored to int before aggregation, which caused borderline PASS/FAIL flips on partial-credit items. Off by one in `score_engine/aggregator.py` line ~340ish. Drove me insane for two days. (#GC-1094)
- **Compliance validation:** the NFPA 72 rule set was pulling the wrong revision year from the lookup table — it was using 2016 rules when 2019 was loaded. Silent failure. No error, just wrong results. Still not 100% sure how it got that way, ask Tomasz when he's back from leave.
- **Contractor cert expiry:** certs expiring exactly ON the inspection date were being rejected as expired. Off-by-one on the date comparison (exclusive vs inclusive bound). Changed `< today` to `<= today` in `cert_validator.validate_active()`. Simple fix, embarrassingly long to find.
- Removed a stray `print()` left in `scoring/rubric_loader.py` that was dumping the entire rubric dict to stdout on every import. Sorry about that, that was definitely from a debugging session I forgot to clean up.
- Fixed crash when contractor has no `license_region` set — was throwing `KeyError` instead of falling back to federal baseline rules.

### Changed

- Inspection score report now includes a breakdown per sub-category instead of just the composite. Requested in GC-1041 like six months ago, finally got to it.
- `cert_expiry_warning_days` default bumped from 14 to 30. Too many contractors were getting caught off guard. Renata's idea, she was right.
- Log level for validation pass events downgraded from INFO to DEBUG — logs were getting too noisy in prod, Lars complained.

### Deprecated

- `ContractorRecord.license_expiry_raw` — use `license_expiry` (datetime) instead. The raw string field will be removed in 3.0. There's a shim in place for now but please update if you're using it directly.

---

## [2.7.0] - 2026-05-28

### Added

- Multi-jurisdiction compliance support (finally). GC-889 has been open since January.
- Contractor certificate bulk import via CSV — `gargoyle-cert import-certs --file certs.csv`
- Inspection scoring rubric versioning — rubrics now carry a schema version field so old reports stay reproducible

### Fixed

- JWT expiry was not being refreshed on long inspection sessions (>1hr). Users were getting silently logged out mid-form. GC-991.
- `InspectionReport.to_pdf()` was ignoring the `locale` param and always rendering dates in MM/DD/YYYY. Fixed for real this time, unlike the fake fix in 2.6.3.

### Changed

- Upgraded `cryptography` to 42.0.8 because of the CVE. Should be transparent.

---

## [2.6.3] - 2026-03-03

### Fixed

- Date locale bug in PDF export — partial fix, see 2.7.0 for the real one
- Null pointer in regional rule resolver when jurisdiction code has a trailing space (why would anyone do this)
- Cert upload was silently accepting files >10MB and then dying at processing time. Now rejects at upload with a real error. GC-944.

---

## [2.6.2] - 2026-01-19

### Fixed

- Migration `0041_add_cert_region` was failing on postgres 14 due to a column default using `now()` without casting. Changed to `CURRENT_TIMESTAMP`.
- Score aggregator div/zero when inspection has zero scored items (empty rubric edge case). Returns `None` now instead of exploding.

---

## [2.6.1] - 2025-12-30

### Fixed

- Hotfix: contractor search was returning deactivated records in autocomplete. Filter was missing from the ORM query. GC-921, reported by Fatima literally on December 29th.
- Pin `reportlab==4.1.0` — 4.2.0 broke our PDF table rendering

---

## [2.6.0] - 2025-12-01

### Added

- Contractor deactivation workflow with audit trail
- Configurable score thresholds per inspection type (GC-803)
- REST endpoint `GET /api/v2/inspections/{id}/score-breakdown`

### Changed

- Auth tokens now 90-day expiry (was 30). Enterprise request.
- Inspector notes field max length raised from 500 to 2000 chars. GC-856.

---

## [2.5.x and earlier]

voir les git tags / смотри теги — не буду сюда всё переписывать
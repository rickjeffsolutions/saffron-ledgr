# CHANGELOG

All notable changes to SaffronLedgr will be documented here.

---

## [2.4.1] - 2026-05-19

- Hotfix for origin certification validator incorrectly rejecting valid Khorasan-Razavi batch numbers with the new 2026 cooperative registry format (#1337)
- Fixed a race condition in the futures contract reconciliation flow that would occasionally double-post settlement entries — only showed up under specific timezone conditions, took me forever to track down
- Minor fixes

---

## [2.4.0] - 2026-04-03

- Added support for the updated CITES Appendix II documentation schema; old PDF templates still parse but you'll get a deprecation warning now (#892)
- Moisture content tolerance thresholds are now configurable per-importer profile instead of the hardcoded 12% ceiling I put in back in 2023 — overdue
- Reworked the shipment rejection audit log so it actually tells you *which* field failed instead of just "certification mismatch"
- Performance improvements

---

## [2.3.2] - 2025-12-11

- Batch traceability graph now correctly handles cooperative mergers — if two harvest coops consolidated mid-season the provenance chain no longer breaks (#441)
- Commodity futures contract UI shows settlement dates in the importer's local timezone instead of UTC, which was causing embarrassing discrepancies on contract review screens
- Minor fixes

---

## [2.3.0] - 2025-09-29

- Major overhaul of the Iranian province metadata layer — added district-level harvest zone granularity for Qaen, Gonabad, and Birjand; certificate matching is significantly more accurate now
- CITES documentation checklist is now tied directly to the shipment intake form so you can't accidentally skip it (#558)
- Laid groundwork for multi-currency futures support, not wired up to anything yet but the data model is there
- Improved handling of edge cases where stigma-to-dry-weight conversion ratios fell outside expected ranges for late-harvest batches
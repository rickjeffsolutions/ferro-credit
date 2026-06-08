# CHANGELOG

All notable changes to FerroCredit Exchange are documented here.

---

## [2.4.1] - 2026-05-30

- Hotfix for ton-mile calculation drift when locomotive telemetry reports split consist configurations — was undercounting reductions by up to 4% in certain cases (#1337)
- Fixed an edge case where credit minting would stall if the AAR equipment registry lookup timed out mid-batch
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Overhauled the truck baseline model to pull from updated FHWA corridor data; short-line operators on the Gulf Coast were seeing inflated baselines which, while flattering, is not something that survives a third-party audit (#892)
- Added support for Wabtec CLTX telemetry feeds in addition to the existing Railcomm and RCO integrations — this was the most-requested feature by a wide margin
- ESG audit export now includes the full verification chain as a single PDF with embedded checksums; auditors kept asking for this and honestly fair enough
- Performance improvements

---

## [2.3.2] - 2026-02-02

- Patched the credit registry sync that was causing duplicate serial numbers when two operators submitted overlapping route segments within the same 15-minute window (#441)
- Tightened the Scope 3 attribution logic for interchange traffic — if a car touches your trackage, we now correctly prorate the emissions reduction rather than assigning it wholesale to whichever railroad reported first

---

## [2.2.0] - 2025-08-19

- First stable release of the real-time minting pipeline; previously credits were batched nightly which made the exchange feel like it was running on railroad time (ironic but not ideal)
- Added the buyer-side dashboard with portfolio breakdown by corridor, commodity class, and verification vintage — the old table view was embarrassing in retrospect
- Baseline calculation engine now handles Class III operators with mixed motive power fleets; the old assumption of a uniform fleet was fine for a prototype but was never going to hold up in the field
- Minor fixes
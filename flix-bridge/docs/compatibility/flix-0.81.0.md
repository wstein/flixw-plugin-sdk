# Flix 0.81.0 compatibility investigation

## Artifact and scope

- Stock compiler: `flix/flix` release `v0.81.0`, `flix.jar`.
- SHA-256: `8adc20d60e2a6227aa167782448032eb17a87b5591af7a40c18f3289732c9b74`.
- Java 21; existing `flix0800` adapter compiled against the unchanged 0.80.0 floor.
- Fixture: `semantic`; expected measurement digest: `0d5322308d140a9b`.

## Runtime gate

The artifact contains `dev.flix.runtime.Host` (class-file version 65), replacing
`dev.flix.runtime.Global`. The gate accepts either loadable runtime class without
initializing it. Missing runtime classes still fail; the 0.66.0 artifact remains
rejected for its Java 24 `Global` class. No adapter implementation changed.

## Evidence

The `flix0800` family conformance suite checks the artifact digest, the bytecode-derived
adapter contract, capability detection, family selection, cache fields and the per-definition
measurement digest on both 0.80.0 and 0.81.0. The adapter regression suite also runs against
its existing 0.80.0 test release. Runtime fixture regressions cover both class names without
initialization and the missing-runtime case.

Local results: linkage 12 assertions passed; each release fixture 7 assertions passed,
6 definitions and measurement `0d5322308d140a9b`. Runtime capability unit tests: 65 passed;
rejected-release conformance: 5 passed.

The full local source check and package check were not run; the PR requires CI package evidence.
Plugin calibration and the metrics packaged checkpoint are not run in this repository;
the metrics pin PR supplies those results. No threshold, wire-format or cache-key schema changes.

# Verification and reproducibility

This is QOOM's quietest superpower. Most movement-analysis pipelines cannot tell you their output is reproducible. QOOM can — at the level of byte-identical artifacts from identical inputs.

## Three forms of verification

QOOM verifies its own output at three levels.

### A · Per-trial QA verdict

Every analysis result carries a `qa.verdict ∈ {pass, partial, fail}` plus a structured warnings array. The verdict is computed from accumulated severity across the pipeline.

```mermaid
flowchart TD
  In[Trial features + metrics] --> C1{Core signals<br/>present?}
  C1 -- No --> F[FAIL<br/>report renders with red badge<br/>+ explicit reasons]
  C1 -- Yes --> C2{Per-exercise<br/>QA checks?}
  C2 -- All pass --> P[PASS]
  C2 -- Non-critical fail --> Pa[PARTIAL<br/>full report, yellow badge,<br/>warnings section]
  C2 -- Critical fail --> F
```

Per-exercise checks include rep-count thresholds, bilateral symmetry bounds, peak-magnitude plausibility, signal completeness, and minimum frame coverage for each computed metric. Each check emits a labelled reason on failure.

### B · Reference-data parity

For exercise types where a public reference exists, QOOM runs a parity harness against it. The squat analyzer is re-run against published reference data and its scalar metrics are compared to the reference values within calibrated tolerances. The comparison is automated and the deltas are committed alongside the code.

This is the strongest scientific-credibility signal in the system. When a reviewer asks "how do we know the squat depth is right?", the answer is "here is the same depth, computed by our pipeline from a public reference dataset, within a published tolerance."

### C · Architectural invariants enforced in CI

Two boundaries are protected by tests that fail the build:

1. **The viewer cannot import from the analyzer.** Keeps the viewer functional when an analyzer is in flux.
2. **The biomechanics analyzer cannot import from intake data.** Keeps the analysis data-driven and not subject-reported.

These tests are the cheapest way to keep architectural conventions from drifting.

## Reproducibility primitives

Four primitives compose into "byte-identical output from identical input":

### Deterministic identifiers

Trial identifiers are derived from their semantic key, not minted at runtime. The same trial (same subject, same session, same source clip) always gets the same UUID. Re-running the demo installer produces the same identifiers as last time; replays are safe.

### Atomic writes

Every artifact write goes through atomic rename. A consumer never sees a half-written file. Concurrent writes to the same artifact are serialized at the storage layer.

### Content-addressable artifacts

Each artifact records its SHA-256 in the manifest. A reader can detect drift, corruption, or out-of-band edits. Reports carry a content hash printed on their last page.

### Versioned schemas everywhere

Every artifact uses a versioned analysis schema. Consumers read the version and either handle it or refuse it. Migrations happen by adding a new version. No artifact ever changes shape silently.

## What this gives us, operationally

- **Demos are reproducible.** The squat and drop-jump reports in this repository can be regenerated from public input data in two commands. The output is byte-identical to a hash check.
- **Replays are safe.** Re-running the pipeline on the same trial produces the same artifacts, with the same hashes.
- **Backups are simple.** A trial is a directory of typed artifacts; a backup is a file copy.
- **Drift is detectable.** Any artifact whose content hash diverges from its manifest is flagged.

## Testing surface

QOOM has comprehensive automated tests across the pipeline and the product surface — unit and integration tests for the analyzer layer, contract tests for the artifact schemas, visual-regression snapshots for the 3D viewer, and end-to-end pipeline harnesses that exercise the full stage chain on a fixed sample input. Tests run on every change.

The architectural invariants above are enforced as ordinary tests in the same suite. There is no separate "lint config" or "review checklist" required to keep them honest.

## What "scientifically defensible" means in practice

A scientifically defensible metric is one where, given the input video and the calibration, a reviewer can reconstruct the chain of computation from raw pixels to the reported number. QOOM ships this. Every stage's output is inspectable. Every intermediate is preserved. Every error is measured. The report's final number is not the output of an opaque model — it is the output of a pipeline whose links are all auditable.

This is what lets a clinician quote a QOOM report. And it is what lets a technical reviewer evaluate the system in depth, instead of taking it on faith.

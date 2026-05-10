# Design principles

These are the small number of decisions that shape every other decision in QOOM. They are not slogans — each one shows up in code, in tests, and in operational behavior.

## 1 · Every output carries a schema version

Every artifact — viewer bundle, analysis result, capture metadata, artifact manifest — has an explicit `schemaVersion` field. Consumers read the version and either handle it or refuse it. Migrations happen by adding a new version, not by mutating an old one.

This matters because the company will outlive any single representation of a trial. Versioned contracts let us evolve the pipeline without breaking the products built on top of it.

## 2 · The viewer is independent of the analyzer

The 3D viewer reads only pose frames, segment frames, and a frame-to-time mapping. It does not read the analysis result. It cannot fail because biomechanics analysis is in flux, and it works for a trial whose analyzer hasn't even been written yet.

The price is one extra contract to maintain. The benefit is that the viewer is the one surface the user always sees — even on a partial or failed trial.

## 3 · Idempotency by default

Pipeline stages, demo installers, and downstream materializers are idempotent. Running them again with the same inputs produces the same outputs, with the same content hashes. Trial identifiers are derived deterministically from their semantic key, not minted at runtime.

This is what makes a demo reproducible from a public dataset in two commands, and it's what makes operational replays safe.

## 4 · QA is part of the artifact, not the API

Every analysis result carries a `qa.verdict ∈ {pass, partial, fail}` and a structured warnings array. Downstream consumers — the PDF renderer, the comparison view, the program engine — read the verdict and render gracefully.

The product never throws an "analysis failed" page. A failed trial still produces a report; the report just states what failed and why.

## 5 · No synthetic fill

When a value can't be computed, it is `null`. Tools downstream are required to handle `null`. We do not fill missing data with averages, defaults, or interpolations to make a report look complete.

This rule is unglamorous and makes some pages look sparse on hard trials. It also makes our reports something a clinician can actually defend.

## 6 · Atomic writes, content-hashed reads

Every artifact write goes through an atomic rename. Concurrent mutations are serialized at the storage layer. Each artifact's content hash is recorded in the manifest so a reader can detect drift, corruption, or out-of-band edits.

## 7 · Per-exercise renderers over one generic renderer

The clinical presentation of a squat is not the clinical presentation of a drop jump. They share gauges and tables, but the structure of the report — what's on the cover, what's on the kinematics page, what the per-rep table looks like — is exercise-specific.

QOOM ships a separate renderer per exercise type, dispatched from a single composer that owns the shared primitives. Adding a new exercise costs roughly one renderer file plus a metric specification. Visual consistency is enforced by shared primitives.

## 8 · Multi-tenant by construction

Every entity in the product carries an `orgId`. Every API call resolves to an authenticated context that includes one. Cross-org reads are not "filtered out" at query time; they are not addressable. This makes the data model safe to scale to operators with isolation requirements without retroactive plumbing.

## 9 · Audit everything that crosses a boundary

Authentications, role changes, share-link generations, report exports, admin actions — all are recorded. The audit log is queryable and exportable. We chose this early because reconstructing intent after the fact is much more expensive than recording it as it happens.

---

These nine principles are not aspirational. They were each chosen at a specific moment to solve a specific problem. The cost of each one shows up in development velocity. The benefit shows up in the products built on top — most visibly, in the fact that a clinician can take a QOOM report seriously.

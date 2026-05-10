# Tradeoffs and decisions

Every system is the sum of its tradeoffs. These are the ones that shaped QOOM the most.

## Two cameras, not one — and not eight

| Option | Pros | Cons |
|---|---|---|
| One camera (monocular) | Lowest setup friction | Cannot quantify 3D error; depth ambiguous |
| **Two cameras** | **Measurable error budget; setup ≈ 2 phones on tripods** | **Calibration step required** |
| Multi-view rig (4+) | Mocap-lab fidelity | Capital cost; setup time; not portable |

We chose two. The error budget is sufficient for the metrics we ship, and the setup is reproducible in a clinic, a home gym, or a pop-up booth. A clinician's bag of two tripods + two phones is a viable production environment.

## Validated open-weight pose detector, not a custom one

We use a well-validated open-weight detector at the 2D stage. We could train a custom detector and possibly squeeze a few percent on a benchmark — but we'd inherit the entire MLOps surface: data labelling, training infrastructure, drift monitoring, evaluation harnesses.

The marginal accuracy is not worth that surface, and the pose detector is not the bottleneck for any metric we ship today. The 3D reconstruction, IK fitting, and per-exercise analyzer are where our engineering effort produces leverage.

This is reversible. If a future metric demands a custom detector, the 2D stage is a clean swap behind the same output contract.

## Third-party scientific solver for inverse kinematics

The IK solver is a third-party scientific tool with decades of biomechanics literature behind it. We could build our own; we'd be re-deriving anatomical joint constraints that are already published.

The cost of using a third-party tool is operational: we have to wrap it, monitor its residuals, and pin its version. The benefit is scientific credibility. When a clinician asks where the joint angles come from, the answer references peer-reviewed work, not "we trained it on our data."

## Per-exercise renderers, not one generic renderer

A generic report renderer was technically simpler. It would have given us one renderer instead of nine.

It would also have shipped a worse product. A squat report should foreground per-rep depth and bilateral symmetry; a drop-jump report should foreground flight-phase percentile gauges; a gait report should foreground stride-by-stride spatial parameters. A generic renderer either omits these distinctions or buries them in conditional logic.

We chose per-exercise renderers over shared primitives. The shared primitives keep the visual consistency. The per-exercise renderers keep the clinical fidelity. Adding a new exercise follows a repeatable module pattern.

## Versioned file artifacts, not a database

Trials are stored as a versioned tree of typed JSON and binary artifacts, with atomic writes and a content-addressable manifest. We could have shipped a relational schema instead.

Pros of artifacts: each trial is a portable bundle; backups are file copies; the demo runs from a public dataset; the schema versioning is per-file and per-stage; idempotency is trivial; replays are safe.

Cons: querying across trials requires a separate indexing layer; concurrent write throughput is bounded by storage latency, not query planner intelligence.

This is the right choice for the current phase. The contracts are clean enough that a future relational layer can sit alongside — not replace — the artifact tree.

## QA verdict as artifact, not as exception

Most analytics pipelines throw on bad data. QOOM emits a structured verdict. Three states (`pass`, `partial`, `fail`), each with reasons and warnings.

The product cost of this is that every consumer must handle three states gracefully. The benefit is that the product never breaks on a hard trial. A clinician using QOOM on a difficult subject still gets a report; the report says what could be computed, what couldn't, and why.

## Architectural test for the intake boundary

QOOM has a test that fails the build if intake data ever shows up in an analyzer's call graph. We could have written a code-review checklist instead.

The boundary is too important to enforce by convention. Subject-reported context (pain, goals, training history) influences program recommendations. It must not influence biomechanics analysis — otherwise the analysis is no longer data-driven. A test that runs in CI is cheap; reconstructing how a metric drifted is not.

## Multi-tenant from day one

We could have shipped a single-tenant MVP and refactored later. We didn't. Every entity carries an organization-scoped identifier, every API resolves to an authenticated context, and cross-organization reads are not addressable.

The cost was upfront: every read path checks scope; every write path stamps it. The benefit shows up when the product talks to its first clinic-level operator — there is no retroactive plumbing.

## What we explicitly haven't done yet

These are not "missing features." They are decisions about sequencing.

- **No custom-trained pose model.** The open-weight detector is not the bottleneck.
- **No real-time analysis.** The product is offline-batch by design — fast enough to feel synchronous (minutes), trustworthy enough to be clinical.
- **No mobile-native viewer.** The 3D viewer is browser-based. Native would be faster but is a separate engineering surface; the browser viewer is good enough today.
- **No external dataset training.** All scientific anchors are public, peer-reviewed, and citable.

Each of these is reversible behind the existing contracts.

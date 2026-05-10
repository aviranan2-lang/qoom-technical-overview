# Pipeline stages

Each stage has a typed input, a typed output, and a measured failure mode. Failure at any stage produces structured warnings rather than an exception; the QA verdict at the end reflects accumulated severity.

## 1 · Multi-device capture

Two consumer phones record the movement from offset angles. A short calibration sequence — a printed checkered board moved through the capture volume — supplies the geometric information needed to reconstruct camera intrinsics and the relative pose between cameras.

**Why two cameras and not one**
Monocular 3D pose is plausible but not metrologically reliable. Two cameras with a known relative pose let us triangulate and produce a measurable error budget per joint, per frame.

**Why not eight cameras**
At eight cameras we'd be a mocap lab. At two we're a clinic that fits in a kit bag. The error budget at two is sufficient for the metrics we ship; it's a deliberate tradeoff between rigor and accessibility.

**Output**
A pair of synchronized videos plus capture metadata. Frame alignment is reconstructed post-hoc from the calibration board and per-frame timestamps; the cameras don't need to be hardware-locked.

## 2 · Camera calibration

A checkered board is detected in both video streams. Intrinsic parameters (focal length, principal point, distortion) are estimated per camera; extrinsic parameters (rotation, translation between cameras) are estimated from board observations visible to both.

**Quality gates**
- Minimum number of board observations per camera
- Coverage of the image plane (the board must be observed across the frame, not just one corner)
- Reprojection error must fall below a calibrated threshold

If the gates fail, the capture is rejected before any pose work happens — failing fast here saves compute downstream.

## 3 · 2D pose estimation

A well-validated open-weight pose detector runs per frame on each camera independently. The detector emits a fixed set of body landmarks with per-landmark confidence scores.

**Robustness considerations**
- Confidence-weighted use downstream (low-confidence landmarks are excluded from triangulation, not silently averaged)
- Frame-level rejection when fewer than a minimum number of joints are detected with sufficient confidence
- Per-rep counts of usable frames are surfaced to the QA verdict

## 4 · 3D reconstruction

For each frame, 2D keypoints from the two cameras are triangulated using the calibration. The output is per-frame 3D coordinates in a single world frame, plus a **per-joint reprojection error** and a **per-frame mean error**.

**Why this matters**
Most consumer 3D pose tooling does not quantify its own error. We do. Every trial carries its reprojection statistics, and they propagate to the QA verdict. If a clinician asks "how do I know these numbers are real?" we can answer concretely.

## 5 · Inverse kinematics with a scaled musculoskeletal model

3D keypoints are converted to anatomically constrained joint angles by fitting a scaled body model to the observed marker trajectories. The model encodes joint axes, range-of-motion limits, and segment-length relationships.

The IK solver itself is a third-party scientific tool. QOOM owns the adapter that turns its output into a versioned, typed feature set — converting field names, computing derivatives, and rejecting frames where the solver's residual is too high.

## 6 · Feature extraction

The trial-level feature set is the unit of consumption for downstream code. It is a typed structure containing:

- Time base (per-frame timestamps, sampling rate)
- Joint angles for hip, knee, ankle, shoulder, elbow — bilateral
- Trunk and pelvis angles (flexion, lean, rotation)
- Center-of-mass trajectory and its derivatives
- Foot-contact intervals
- Detected events (rep boundaries, takeoff, landing, ground contact)

Fields that the upstream stage couldn't produce are explicitly `null`. Nothing is filled with a default or fabricated.

## 7 · Per-exercise biomechanics analyzer

Each exercise has its own analyzer. The analyzer is a function from the versioned feature set to a versioned analysis result. Inside it:

1. Detect rep windows or movement phases
2. Compute metrics over those windows
3. Compute bilateral asymmetry
4. Compare against a normative reference
5. Emit per-metric confidence and warnings

QOOM ships analyzers for twelve exercise types today: squat, countermovement jump, drop vertical jump, single/triple hop, 505 agility, lateral cut, treadmill walking, treadmill running, overground walking, overground running, sit-to-stand, and range-of-motion.

See [`biomechanics/exercise-catalog.md`](../biomechanics/exercise-catalog.md) for the reader's tour.

## 8 · QA verdict

The verdict is computed from:

- Capture-side gates (calibration error, frame counts, detection rate)
- Pipeline-side gates (reprojection error, signal completeness)
- Exercise-side gates (rep count, asymmetry bounds, key metric presence)

Three possible outcomes:

- **pass** — all gates clear; full report renders with normal styling
- **partial** — non-critical gates failed; report renders with a yellow badge and an explicit warnings section
- **fail** — critical gates failed; report renders with a red badge and names exactly what was missing

This is the single most important design choice in the pipeline. The product never silently degrades.

## 9 · Report generation

The clinical PDF is rendered server-side from the analysis result. Each exercise dispatches to its own renderer; renderers share chart, table, gauge, and typography primitives. The PDF is 4–5 pages per exercise: cover with percentile gauges, kinematics page with mean-±-SD curves, descriptions page, and (for some exercises) phase-specific pages.

The PDF is a derivative of the analysis result, not a primary artifact. It can be re-rendered at any time without re-uploading video.

## 10 · Persistence

All artifacts land in a versioned, content-addressable tree:

```mermaid
flowchart LR
  Trial[Trial] --> M[Artifact manifest<br/>versioned schema]
  Trial --> V[Viewer bundle]
  Trial --> A[Analysis result]
  Trial --> P[Report PDF]
  M --> H[SHA-256 of each artifact]
```

Writes are atomic. Schemas are versioned. Identifiers are deterministic. See [`technical-notes/verification-and-reproducibility.md`](../technical-notes/verification-and-reproducibility.md).

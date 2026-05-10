# Where the engineering is hard

A few areas of QOOM are not obvious from the outside. They are also the areas where most attempts at "video → biomechanics" stall.

## 1 · Multi-camera synchronization without hardware sync

We don't ship sync cables. We don't ask the user to clap. The two cameras start independently and produce two video streams whose frame timing has no shared clock. Yet for triangulation to work, we need to know which frame in camera A corresponds to which frame in camera B, with sub-frame precision in the working segment.

The solution combines three signals: the calibration board observation timestamps (board frames are detected with high reliability in both streams), the device-side capture metadata, and a residual minimization over candidate offsets. The end-state is a frame-to-time mapping that the rest of the pipeline trusts.

This is the unglamorous engineering that makes the consumer-device story work at all. Hardware sync would be easier. We don't get to use it.

## 2 · A calibration that a non-expert can complete in under a minute

Stereo calibration is a well-studied problem in computer vision. Most published recipes assume a research user who can re-shoot, evaluate residuals, and iterate. We need a user who is standing in their gym and has never read a vision paper.

The calibration flow is constrained on both ends. It must succeed quickly enough to not lose the user, and it must produce intrinsics + extrinsics with measurable reprojection error below a threshold. We surface that residual to a calibration-quality gate; if the gate fails, the user is asked to redo a specific part of the sequence (more board coverage, less motion blur, better lighting), not the whole thing.

## 3 · An error budget that survives a clinical conversation

Most consumer movement apps cannot answer "how accurate is this number?" QOOM can. Every stage emits a measurable error contribution:

- Calibration: reprojection error per camera
- 2D pose: per-landmark confidence
- 3D triangulation: per-joint and per-frame reprojection residual
- IK: solver residual per frame
- Metrics: confidence per metric, derived from upstream coverage and bilateral symmetry

These propagate into the QA verdict and the report. A clinician reading a QOOM report can ask "is this the asymmetry or is this measurement noise?" and get a defensible answer.

## 4 · Per-exercise event detection from generic pose data

A squat is a different problem from a drop jump is a different problem from a 505 agility test. The pose data is the same shape; the interpretation is not. Detecting rep boundaries in a squat is a state machine over vertical center-of-mass velocity. Detecting takeoff/flight/landing in a drop jump is a different state machine over vertical acceleration plus contact detection. Detecting cut events in 505 is a horizontal-velocity sign change combined with foot-contact detection.

QOOM has twelve of these detectors today. Each one is tuned, tested against reference data, and gated by its own QA checks. Adding a new exercise is roughly: write the detector, write the metrics, write the renderer. The shared infrastructure makes the per-exercise work fast; the per-exercise work is where the domain expertise lives.

## 5 · A musculoskeletal model that doesn't lie about who's standing in front of it

A scaled body model is only meaningful if the scaling is accurate. We use anthropometric inputs — height, mass, and a small number of measured segment lengths — to scale a generic model to each subject. The IK solver then has a body that fits.

The non-obvious part: the body profile and the intake data are kept on opposite sides of a wall. Intake (goals, training history, pain) influences program recommendations. It must not influence the biomechanics analysis. That separation is enforced by a test that fails the build if intake data ever shows up in an analyzer's call graph.

## 6 · A clinical-grade PDF, fully automated

The benchmark in this category is the clinical reference reports produced by established sports-medicine and biomechanics labs. They are typeset, clinical, and visually calm. They look like something a sports-medicine practice would put on its letterhead.

Matching that quality from a fully automated pipeline — across twelve exercise types, with content that varies in length and density — is a real piece of work. Per-exercise renderers, shared typographic primitives, Times-family headings, sans-serif body, horizontal-rules-only tables, italic figure captions, soft chart axes, mean-±-SD shaded bands — each element is a small decision. They compound.

The current report polish is documented in [`biomechanics/report-anatomy.md`](../biomechanics/report-anatomy.md).

## 7 · A 3D viewer that renders an anatomical mesh in real time

The viewer is not a stick figure. It drives a skinned anatomical mesh from the IK output, in the browser, at interactive frame rates. The skeleton-to-mesh adapter does the coordinate-system conversion, the body-scale uniformization, and the keyframe interpolation. The rendering loop is wired so that pose updates happen before the render pass each frame — no inter-frame lag between data and visual.

The viewer is a separate read path from the analysis result. It works on a trial whose analysis is still running, and it keeps working when an analyzer changes.

## 8 · Reproducibility as a product feature

A demo can be regenerated from a public dataset in two commands. The output is byte-identical to a hash check. This is not normal for ML pipelines. It is what makes the demo trustworthy and what makes operational replays safe.

The mechanism is documented in [`verification-and-reproducibility.md`](verification-and-reproducibility.md).

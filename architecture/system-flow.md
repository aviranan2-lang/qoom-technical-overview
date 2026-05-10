# System flow

QOOM is a stage-based pipeline. Each stage has a defined input contract, a defined output contract, and a measured error budget. The final product is two artifacts: a clinical PDF report and a 3D viewer bundle, both derived from the same underlying analysis.

## End-to-end

```mermaid
flowchart LR
  A[Two phones<br/>video capture] --> B[Camera calibration<br/>+ frame sync]
  B --> C[Per-camera<br/>2D pose estimation]
  C --> D[Stereo triangulation<br/>→ 3D keypoints]
  D --> E[Scaled musculoskeletal model<br/>+ inverse kinematics]
  E --> F[Per-trial feature set<br/>joint angles · COM · events]
  F --> G[Per-exercise<br/>biomechanics analyzer]
  G --> H{QA verdict<br/>pass · partial · fail}
  H --> R1[Clinical PDF report]
  H --> R2[3D viewer bundle]
  H --> R3[Adaptive program input]
```

## Stage summary

| Stage | Input | Output | Failure mode |
|---|---|---|---|
| Capture | Two device videos of a movement | Synchronized video pair + capture metadata | Camera drift, dropped frames |
| Calibration | A few seconds of a checkered board visible to both cameras | Intrinsics + extrinsics | Insufficient board coverage |
| 2D pose | Per-frame video | Per-frame keypoints with confidence | Occlusion, motion blur |
| 3D reconstruction | 2D keypoint pairs + calibration | Per-frame 3D keypoints with reprojection error | High residual, missing joints |
| Inverse kinematics | 3D keypoints + scaled body model | Joint angles, segment frames, COM trajectory | Anthropometric mismatch |
| Feature extraction | IK output | Versioned `TrialFeatureSet` | Missing required channels |
| Biomechanics analyzer | `TrialFeatureSet` | Per-exercise events + metrics | Wrong exercise type, no reps detected |
| QA | Metrics + warnings | `verdict ∈ {pass, partial, fail}` + reasons | n/a — this stage is the verdict |
| Reporting | Analysis result | Clinical PDF + viewer bundle | n/a — degrades gracefully on partial |

## Two artifacts, one analysis

The **viewer bundle** is independent of the **analysis result**. Either can be rebuilt without the other. This separation is deliberate:

- The viewer is read-only and depends only on pose frames, segment frames, and a frame-to-time mapping. It works even when biomechanics analysis fails or hasn't run yet.
- The analysis result is what the PDF, the comparison views, and the program engine consume. It is versioned (`schemaVersion = 2.0`) and carries its own QA verdict.

This means the 3D viewer keeps working when an experimental analyzer is being developed, and a clinician can re-render a report against an updated analyzer without re-uploading anything.

## Where the report comes from

```mermaid
flowchart LR
  AR[Analysis result<br/>schemaVersion 2.0] --> Disp{Per-exercise<br/>renderer}
  Disp --> Sq[Squat renderer]
  Disp --> CMJ[CMJ renderer]
  Disp --> DVJ[DVJ renderer]
  Disp --> STS[Sit-to-stand renderer]
  Disp --> Phasic[Phasic renderer<br/>hop · cut · 505]
  Disp --> Generic[Generic renderer<br/>gait · ROM]
  Sq --> Primitives[Shared chart + table<br/>primitives]
  CMJ --> Primitives
  DVJ --> Primitives
  STS --> Primitives
  Phasic --> Primitives
  Generic --> Primitives
  Primitives --> PDF[Clinical PDF<br/>4–5 pages per exercise]
```

Each exercise gets a bespoke renderer because the clinically meaningful presentation differs (a squat report wants per-rep depth tables; a drop-jump report wants flight-phase percentile gauges). All renderers share the same low-level chart and table primitives, so visual consistency is enforced by construction.

## The QA verdict is part of the artifact

A `qa.verdict` field travels with every analysis result. Downstream consumers — the PDF renderer, the comparison view, the program engine — read it and degrade gracefully. A `partial` trial still produces a full report (with a yellow badge and a warnings section); a `fail` trial still produces a report that names exactly what was missing. This is what lets the product remain trustworthy under noisy real-world capture conditions.

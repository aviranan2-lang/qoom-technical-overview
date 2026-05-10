# Module map

QOOM is organized into four loosely-coupled domains. Each domain owns its own contracts, has its own tests, and can be developed independently of the others.

```mermaid
flowchart TD
  subgraph Capture[Capture · client + cloud handshake]
    Cam1[Camera 1]
    Cam2[Camera 2]
    Board[Calibration board]
    Sync[Frame sync + handshake]
  end

  subgraph Pipeline[Pipeline · server-side]
    Pose[2D pose estimation]
    Recon[3D reconstruction]
    IK[Inverse kinematics]
    Features[Feature extraction]
    Metrics[Per-exercise metrics]
    QA[QA verdict]
  end

  subgraph Outputs[Outputs · versioned artifacts]
    Bundle[Viewer bundle]
    Result[Analysis result]
    PDF[PDF report]
    Manifest[Artifact manifest<br/>+ content hash]
  end

  subgraph Product[Product · web app]
    Athlete[Athlete view]
    Coach[Coach console]
    Programs[Adaptive programs]
    Profile[Body profile]
    Share[Shareable reports]
  end

  Cam1 --> Sync
  Cam2 --> Sync
  Board --> Sync
  Sync --> Pose --> Recon --> IK --> Features --> Metrics --> QA

  QA --> Bundle
  QA --> Result
  Result --> PDF
  PDF --> Manifest
  Bundle --> Manifest
  Result --> Manifest

  Manifest --> Athlete
  Manifest --> Coach
  Result --> Programs
  Profile --> Programs
  Programs --> Athlete
  Programs --> Coach
  Athlete -.- Share
  Coach -.- Share
```

## The four domains

### Capture
Runs partly on the device and partly in the cloud. The device handles board detection, capture quality gates, and bitrate adaptation; the cloud handles handshake, frame upload, and finalize. The two cameras don't need to be wired together — alignment is reconstructed from the calibration board and the upload metadata.

### Pipeline
Pure server-side. Stateless given inputs. Every stage emits its output as a typed contract and records its own warnings. The QA verdict at the end is computed from accumulated warnings plus exercise-specific gates (rep count thresholds, asymmetry bounds, signal completeness).

### Outputs
Two read-only artifacts (viewer bundle, analysis result) plus a derived one (PDF). Each artifact carries an explicit `schemaVersion`. The viewer bundle and the analysis result are intentionally independent — clients can consume one without the other.

### Product
A Next.js web application with role-aware views. Athletes see their own sessions, reports, and programs. Coaches see assigned athletes plus their own profile. Admins see the operational surface. Every API call carries an org context and writes to an audit log.

## What lives in which domain

| Capability | Domain | Notes |
|---|---|---|
| Camera calibration | Capture | Checkered-board intrinsics + extrinsics |
| Frame sync | Capture | Reconstructed post-hoc from board + metadata |
| Pose model | Pipeline | Well-validated open-weight detector |
| 3D triangulation | Pipeline | With measured reprojection error per joint |
| Musculoskeletal IK | Pipeline | Third-party solver wrapped in a typed adapter |
| Per-exercise analyzers | Pipeline | Twelve exercise types today |
| Versioned artifact tree | Outputs | `schemaVersion` on every artifact |
| Clinical PDF | Outputs | Per-exercise renderer over shared primitives |
| 3D viewer | Outputs | Three.js + anatomical mesh model |
| Athlete app | Product | Sessions, reports, programs, body profile |
| Coach console | Product | Assigned athletes, shared reports |
| Adaptive programs | Product | Driven by analysis result + body profile |
| Roles & audit | Product | Multi-tenant org scope, per-action audit log |

## Boundaries that are enforced in CI

Two boundaries are not just convention — they are checked by automated tests:

1. **Viewer ⊥ analysis.** The viewer bundle cannot import from analysis result. This keeps the viewer working when an analyzer is in flux.
2. **Intake is context-only.** Subject-reported intake data (goals, history, pain) flows into program recommendations but cannot reach the motion analysis pipeline. The analyzer must be data-driven, not influenced by what the subject said.

Both invariants are protected by tests that fail the build if violated.

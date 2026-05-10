# Exercise catalog

QOOM ships per-exercise analyzers — each with its own event detector, metric set, normative comparison, and report layout. The catalog is grouped by clinical intent.

## Strength & control

### Squat
A bilateral compound movement of the lower body. QOOM detects rep boundaries, the descent and ascent phases, and the bottom position. Reports per-rep squat depth, feet-to-shoulder width ratio, peak knee flexion (bilateral), peak hip flexion (bilateral), peak trunk flexion, peak trunk lean, peak ankle dorsiflexion (bilateral), and peak dynamic knee valgus (bilateral). Asymmetry is surfaced where relevant. Used to assess lower-body control, descent strategy, and side-to-side imbalance.

### Sit-to-stand
A repeated transition between seated and standing positions, commonly used in functional assessments. QOOM detects each transition, the rising strategy (forward lean vs. vertical drive), and the per-rep duration. Reports peak COM forward and vertical velocity, peak trunk flexion, and foot placement relative to the center of mass.

### Range of motion (ROM)
An active or passive movement through the joint's available range. Reports left-right symmetric ROM for hip, knee, ankle, and trunk in the relevant plane(s).

## Power & landing

### Countermovement jump (CMJ)
A vertical jump with a preparatory downward movement. QOOM detects the countermovement start, the eccentric and concentric phases, takeoff, peak, and landing. Reports jump height, contraction time, eccentric/concentric time ratio, modified reactive strength index, peak COM vertical velocity (eccentric and concentric), peak knee and hip extension speed, and landing kinematics — knee flexion, dynamic knee valgus, hip flexion, trunk flexion, trunk lean.

### Drop vertical jump (DVJ)
A jump landing from a fixed elevation, followed by an immediate maximal vertical jump. QOOM detects initial contact, eccentric and concentric phases on the rebound, takeoff, and the final landing. Reports jump height, reactive strength index, contact time, eccentric and concentric phase durations, and landing kinematics on both the rebound contact and the final landing.

### Single, double, and triple hop
A bilateral or unilateral hopping pattern with takeoff and landing events. QOOM detects per-hop boundaries, contact times, flight times, and reactive-strength metrics. Reports total hop distance, contact-time consistency, and bilateral asymmetry across hops.

## Agility & change-of-direction

### Lateral cut (45° / 90°)
A linear sprint into a planted cutting step at a fixed angle. QOOM detects the approach, the plant phase, and the cut. Reports approach velocity, plant-foot mechanics (knee flexion, knee valgus, trunk position), and frontal-plane control during the cut.

### 505 agility
A timed shuttle with a single 180° change of direction at 5 m. QOOM detects the change-of-direction event and the approach and exit phases. Reports total time, change-of-direction time, plant-side leg mechanics, and bilateral comparison when both leading legs are tested.

## Gait

### Treadmill walking · Treadmill running · Overground walking · Overground running
Cyclic locomotion. QOOM detects per-step heel-strike and toe-off events from foot kinematics, separates left and right strides, and aggregates over the available window. Reports cadence, step length, step width, step symmetry, vertical center-of-mass excursion, hip extension at toe-off, peak knee flexion in stance, knee flexion at initial contact, and foot progression angle.

Pelvis translations (vertical, lateral, anterior-posterior) and arm-swing kinematics are surfaced as secondary context.

---

## What every report contains

For every exercise above, the QOOM report follows a consistent structure:

- **Cover page** — subject + session metadata, the headline metric panel with percentile-colored gauges, and a figure caption explaining the zoning logic.
- **Description of metrics** — plain-English explanation of each metric and its clinical interpretation.
- **Kinematics page** — joint-angle traces over the movement cycle, with bilateral overlay where appropriate, mean-±-SD bands across repetitions, and event markers.
- **Per-rep / per-trial table** — every repetition, side-by-side, for the variables the clinician will compare.
- **(For phasic exercises) Phases-and-events page** — annotated COM trajectory showing the detected event timing.

A representative report is included in [`../demo-report/squat-report-demo.pdf`](../demo-report/squat-report-demo.pdf). See [`report-anatomy.md`](report-anatomy.md) for an annotated walkthrough.

## What every analyzer surfaces

- A computed value, or `null` if it couldn't be computed
- A confidence score in [0, 1]
- A normative comparison where one is available
- A bilateral comparison where one is meaningful
- A structured warnings array

The exercise-specific QA checks roll these up into the trial's overall `qa.verdict`. See [`../technical-notes/verification-and-reproducibility.md`](../technical-notes/verification-and-reproducibility.md).

# Anatomy of a QOOM report

A guided tour of a real QOOM PDF, using the squat demo report rendered from public reference data.

> **Reference report:** [`../demo-report/squat-report-demo.pdf`](../demo-report/squat-report-demo.pdf)
> Source data: OpenCap LabValidation dataset (Stanford Neuromuscular Biomechanics Lab), public-domain motion capture of an anonymous adult subject performing bodyweight squats.

## Page 1 — Cover

![Squat report cover](../screenshots/pdf-squat-cover.png)

What this page is doing:

**Brand header (top-left).** A small mark. The page is designed around the data, not around the logo.

**Title.** Serif headline, centered. The report's exercise type is the first thing the reader sees.

**Subject metadata table.** Subject identifier, session identifier, trial label, date, type. Sans-serif, thin border, horizontal-rules-only treatment. Information density is deliberate — five fields, clean dividers, generous vertical breathing room.

**Metric gauges.** Each metric is presented as a horizontal bar with a percentile-colored gradient (red → yellow → green → yellow → red, or a directional variant where higher or lower is universally better). The subject's value is marked with a diamond. Axis ticks below the bar give the numeric anchor. The numeric value appears top-right. Bilateral metrics show both left and right diamonds with `L` and `R` sub-labels.

This is the most information-dense page of the report. The reader can scan it in five seconds and know whether the trial flagged anything.

**Figure caption.** Italic serif, gray, sub-headline scale. Explains the zoning convention. Same caption discipline used throughout the report.

**Per-repetition metrics table.** The same metrics, but expanded per rep. Horizontal rules only — no vertical gridlines. Light row dividers between rows for legibility. Bilateral metrics split into `L` and `R` sub-columns under each rep heading.

## Page 2 — Description of metrics

Plain-English explanation of every metric on the cover. Bold metric name, italicized continuation, neutral-gray body text. The clinical interpretation is one to three sentences per metric. A clinician glances at this page when explaining a result to an athlete; a non-clinician reads it to understand what they're looking at.

## Page 3 — Joint kinematics

![Squat kinematics](../screenshots/pdf-squat-kinematics.png)

A 4×3 grid of joint-angle traces. Each panel shows mean and ±1 standard deviation across all repetitions in the trial, normalized to one squat cycle on the horizontal axis. Bilateral joints are overlaid with the side legend; midline joints (lumbar, pelvis) show a single trace.

What to notice:

- **Soft chart axes.** Thin, low-contrast — the data is the foreground; the chart frame is the background.
- **±1 SD bands.** Shaded around the mean curve. Lets the reader see between-rep consistency at a glance.
- **Color discipline.** Blue is always left, red is always right. Black is always midline. Consistent across every chart in the report.
- **Caption.** Italic serif. Explains what the page shows and how to read it.
- **Sign-convention bullets.** Below the caption. Spells out what "positive" means for each angle.

## Page 4 — Pelvis translation

For exercises where it's clinically relevant, a fourth page shows the pelvis displacement (vertical for squat; vertical/lateral/forward for jumps and gait). Same chart treatment as page 3.

## Phase-specific pages (exercise-dependent)

For exercises with discrete phases (CMJ, DVJ, hop, cut, 505, STS), a phases-and-events page shows the primary signal trajectory with event lines overlaid:

- Solid line for the first key event (start of countermovement, initial contact)
- Dashed line for the transition (takeoff, change of direction)
- Dotted line for the final event (landing)

The event-detail table sits below, with the precise frame and time of each detected event, the detector's confidence, and a notes column for any qualifying context.

---

## Drop-jump kinematics — for contrast

![Drop jump kinematics](../screenshots/pdf-dvj-kinematics.png)

A drop-jump report uses the same primitives but presents a different story. The kinematics page is time-based (not cycle-normalized), because a drop jump is a single discrete movement rather than a cyclic one. Event lines (initial contact, takeoff, landing) appear behind the data as soft dashed verticals. The reader can trace the entire movement from drop through rebound to final landing in one figure.

Two exercises, two different clinical presentations, one shared visual language.

---

## What's deliberately consistent across reports

- Times-family serif for titles, section headings, and captions
- Helvetica-family sans-serif for tables, metric values, and chart text
- Horizontal-rules-only tables — no vertical gridlines
- Soft chart axes (lighter weight than the data)
- Left = blue, Right = red, Midline = black
- Italic gray captions below figures
- Sign-convention bullets below kinematics pages

## What's deliberately exercise-specific

- The metric set on the cover
- The kinematics page layout (cycle-normalized vs. time-based)
- The structure of the per-rep table (per-rep vs. per-trial; bilateral split vs. flat)
- The phases-and-events page (only for phasic exercises)

The shared primitives keep the report visually calm and consistent. The exercise-specific structure keeps the report clinically meaningful.

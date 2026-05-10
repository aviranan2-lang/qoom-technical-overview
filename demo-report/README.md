# Demo reports

End-to-end QOOM reports rendered by the production pipeline from public reference data.

## What's here

| File | Exercise | Source |
|---|---|---|
| [`squat-report-demo.pdf`](squat-report-demo.pdf) | Bodyweight squat × 5 reps | OpenCap LabValidation dataset (Stanford) |

The squat report is a full 4-page QOOM PDF: cover with percentile gauges and per-rep table, description page, kinematics page with mean-±-SD joint-angle traces, and a pelvis-translation page.

## How this report was produced

The input data is from the **OpenCap LabValidation dataset**, a publicly released motion-capture corpus from the Stanford Neuromuscular Biomechanics Laboratory. The dataset includes synchronized video and marker-based reference trajectories for a small cohort of anonymous adult subjects performing standardized movements (squat, drop jump, sit-to-stand, and others).

QOOM's pipeline consumed the marker-based trajectories from the dataset, ran them through the same analyzer chain that processes a real capture, and rendered the resulting PDF using the same renderer that is shipped to production.

The output is byte-identical across runs (same content hash on every regeneration). See [`../technical-notes/verification-and-reproducibility.md`](../technical-notes/verification-and-reproducibility.md).

## What to look at

A reading tour for the PDF is in [`../biomechanics/report-anatomy.md`](../biomechanics/report-anatomy.md). It walks through the cover, kinematics page, and per-rep table, calling out the design choices.

If you want the short version:

- **The cover** packs subject metadata + nine metric gauges + a figure caption + a per-rep table on a single page. Five seconds of scanning tells a clinician whether anything flagged.
- **The kinematics page** is a 4×3 grid of joint angles, normalized to one squat cycle, with mean-±-SD bands across reps. The visual language (blue=left, red=right, soft axes, italic captions) is consistent with the rest of the report.
- **The per-rep table** follows the clinical-reference convention: horizontal rules only, no vertical gridlines, light row dividers. Five reps × thirteen metrics in a calm, scannable layout.

## What's not here

- No reports rendered from customer data.
- No reports for exercises whose demo path was not yet fully verified for public-safe metadata.
- No internal artifacts (analysis result JSON, viewer bundle, calibration outputs) — only the final PDF.

The pipeline that produced this PDF is proprietary. The input data is public. The output is reproducible.

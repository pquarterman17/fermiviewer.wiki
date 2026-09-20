# Measurements

The measurement tools live in the **float toolbar** at the top of the
stage (and under the **Measure** card in the inspector). Pick a tool, then
draw on the image; results are calibrated in the image's real units.

![A height line profile across an AFM scan](https://raw.githubusercontent.com/pquarterman17/fermiviewer/main/docs/images/line-profile.png)

## Tools

| Tool | Shortcut | What it does |
|---|---|---|
| **Line profile** | `L` | Click two points; plots intensity (or height) vs distance |
| **Box profile** | `B` | A width-averaged profile along a rectangle |
| **Polyline** | `P` | A profile along a multi-segment path |
| **Distance** | `D` | Calibrated point-to-point distance |
| **Angle** | `G` | Three-point angle |
| **ROI stats** | `R` | Rectangle/ellipse with live mean / std / min / max / area |

## Line & box profiles

A profile opens a **dock plot** at the bottom of the stage with a properly
calibrated x-axis (distance in nm/µm/Å, not pixels) and the title showing
the line length and direction. Use the **⊥ width** control to average across
the line, and the **mean / sum** toggle to choose the reduction. For a box
profile, drag either endpoint to rotate it and drag either long edge to
change the averaging width; the box stays centered on its integration line.
Width edits are undoable and the profile is recalculated on release.

Turn on **↔ Measure** in the dock plot and drag across a feature to read its
span and intensity step. **Fit edge** fits an error-function transition to
the selected samples and reports the centre, 10–90% width, 1σ uncertainty,
and fit quality. This makes the selected fit interval explicit instead of
letting unrelated parts of the profile influence the width.

The **⤓** button exports the profile to CSV with its calibrated x-axis and
measurement provenance.

> Tip — the profile respects **tilt correction** (set in the *Tilt
> Correction* card), so cross-section vs plan-view geometries report the
> right lengths.

> For a rough interface, the width of the averaged curve mixes chemical
> grading with geometric waviness. Cross-section analysis and the
> `profile_roughness` scripting operation can trace the individual columns
> across a box to separate σ_erf, σ_w, and σ_chem; see
> **[Structure & Grains](Structure-and-Grains#interface-detail)**.

## ROIs and annotations

- **ROI stats** report mean, standard deviation, min, max, and area over a
  rectangle or ellipse, updating as you drag.
- **Annotations** — text, arrow, box, and circle — are placed from the same
  toolbar and are baked into exports.

Selected measurements can be restyled (the *Overlay Style* card) and are
listed for selection; everything is drawn as a crisp overlay over the
image and exported with it.

Next: **[Analysis Workshops](Analysis-Workshops)**.

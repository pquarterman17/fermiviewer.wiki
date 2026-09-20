# Analysis Workshops

The inspector's **Image · Elemental · Diff** tabs (and the **Analysis** /
**Window** menus) open focused analysis workshops for spectroscopy,
diffraction, and 4D-STEM data. Each works on the active image; spectrum-image
cubes (e.g. an EELS SI) are navigated frame-by-frame on the stage while the
workshop shows the spectrum.

![EELS analysis workshop](https://raw.githubusercontent.com/pquarterman17/fermiviewer/main/docs/images/eels-workshop.png)

## Elemental Analysis (EELS + EDS)

EDS and EELS share one workspace — the inspector's **Elemental** tab (also
**Analysis ▸ Spectroscopy ▸ Elemental Analysis**). The modality (EELS vs
EDS) is decided from the cube itself — metadata, then filename, then format,
then energy range — and shown as a badge that can re-route an ambiguous
dataset by hand. **Maps** and **Explore** work the same way regardless of
modality; **Quantify** and **Model fit** swap their internals for the
technique:

- **Background fit** (EELS) — power-law (and other models) over a chosen
  pre-edge window, with a live signal/background split.
- **Maps** — integrate an edge window (EELS) or an element's characteristic
  line (EDS) to map elemental signal across a spectrum-image, with
  per-element colours that carry through to the composite overlay, the
  spectrum's line markers, and the composition profile.
- **Quantify** — EELS relative composition from edge integrals; EDS
  Cliff–Lorimer / ZAF / ζ-factor composition, with mass-thickness and
  uncertainty for ζ-factor. Quantitative EDS results also report counting,
  interference, residual, absorption, factor-voltage, and fallback-
  calibration findings beside the numbers rather than hiding them.
- **EELS-only**: thickness (t/λ) via the log-ratio / Fourier-log methods,
  plus **Kramers–Kronig** and **SVD** denoising utilities.
- **EDS-only**: spectrum zoom (drag to zoom the energy axis, wheel to zoom
  about the cursor), a live integration readout (gross/background/net ± 1σ
  under the same background model as the element map), and pinned energy
  windows with CSV export.

Pick the **Edge** vs **Region** mode (EELS) or shift+drag the energy window
(EDS), and read the result; for a spectrum-image, choose a region on the
stage to get its summed spectrum.

For instrument-specific quantification, FermiViewer can measure a known
standard over the whole cube or a named reference region and derive EDS
Cliff–Lorimer k factors, Watanabe ζ factors, or EELS partial cross-sections.
The composition basis (wt% or at%), acquisition conditions, integration
windows, standard version, region, uncertainty, and model comparison are
stored with the immutable factor set. See
**[Calibration & Standards](Calibration-and-Standards)**.

## Diffraction

The **Diff** tab indexes diffraction patterns:

- **Spot detection** with sub-pixel centroids.
- **d-spacings** and **phase indexing** against candidate structures.

## 4D-STEM

**Analysis ▸ 4D-STEM ▸ Nav / Pattern Viewer…** opens the **4D-STEM Viewer**
for pixelated-detector datasets (Merlin `.mib`, 4D HyperSpy cubes): probe a
scan position on the navigation minimap to see its diffraction pattern, then
build BF/ABF/ADF or custom virtual-detector images from any reciprocal-space
aperture. See **[4D-STEM](4D-STEM)** for the full walkthrough.

## Automating analysis

Every op above — element maps, quantification, thickness, diffraction
indexing — is also a batch recipe step, so a workflow you've dialed in on
one image can run unattended over a folder (**Image ▸ Batch & Macro**),
watch a directory for new files, or replay headlessly with `fv --script`.
See **[Scripting & Automation](Scripting-and-Automation)**.

## More tools

The **Analysis** and **Window** menus also expose GPA strain mapping, CTF
estimation, atom-column finding, particle detection, FFT masking and
filtering, drift alignment, and a surface/3-D plot — each in its own
window. Grain segmentation and cross-section layer analysis have their own
page: **[Structure & Grains](Structure-and-Grains)**.

Next: **[Structure & Grains](Structure-and-Grains)**.

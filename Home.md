# FermiViewer

**Electron-microscopy image analysis in the browser** — TEM/STEM image
viewing, EELS / EDS / diffraction analysis, a full measurement suite, and
image processing. Python (FastAPI) backend + React frontend + an optional
Tauri desktop shell. A ground-up port of the MATLAB
[fermi-viewer](https://github.com/pquarterman17/fermi-viewer), verified
against frozen MATLAB reference outputs and cross-validated against
[rosettasciio](https://github.com/hyperspy/rosettasciio).

![FermiViewer overview](https://raw.githubusercontent.com/pquarterman17/fermiviewer/main/docs/images/overview.png)

## What it does

- **Open many formats** — DM3/DM4/DM5 (Gatan), BCF (Bruker), SER (TIA), MRC,
  TIFF, PNG/JPEG, headerless RAW, Bruker Nanoscope **AFM** maps, and
  pixelated-detector **4D-STEM** acquisitions (Merlin `.mib`, 4D HyperSpy).
- **View** — GPU window/level/gamma with real-value contrast, a library of
  colormaps, a calibrated **color scale bar**, and a calibrated lateral
  **scale bar**.
- **Measure** — line/box profiles, distances, angles, ROIs (rect/ellipse)
  with live statistics, plus text/arrow/box annotations. Profile boxes can
  be rotated and resized on the stage; the dock plot measures spans and fits
  interface widths with uncertainty.
- **Analyze** — EELS + EDS in one **Elemental Analysis** workspace
  (background, maps, Cliff–Lorimer / ZAF / ζ-factor and edge-integral
  quantification, thickness, Kramers–Kronig), diffraction (spot detection,
  phase indexing, d-spacings), **4D-STEM** virtual-detector imaging
  (BF/ABF/ADF/custom apertures), GPA strain, CTF, atom columns, particles,
  **grains** (with a paint-to-train classifier), **cross-section layers and
  interface roughness**, FFT filtering, drift alignment.
- **Calibrate and quantify honestly** — independent row/column pixel scales,
  versioned microscope/detector/acquisition profiles, known-composition
  standards, experimentally derived EDS k/ζ and EELS cross-section factors,
  and quality findings that stay with the result.
- **Automate** — every analysis op is also a batch recipe: run one over a
  folder, watch a directory for new files, record a GUI macro, or script it
  headlessly with the `fermiviewer.api` Python surface or `fv --script`.
- **Work without a mouse** — the menu bar, image library, dialogs, and
  context menus are fully keyboard-operable, with screen-reader roles
  throughout and dark/light themes.
- **Export** — publication figures with baked-in scale and color bars.
- **Install anywhere** — Windows installer, standalone server, from
  source, or an offline `fv-offline-*.zip` bundle for air-gapped lab
  machines (needs only a 64-bit Python, no internet or admin rights).

## Documentation

| Page | What's inside |
|---|---|
| **[Getting Started](Getting-Started)** | Install options and opening your first image |
| **[Viewing & Display](Viewing-and-Display)** | Contrast, colormaps, the calibrated color scale, scale bar |
| **[Measurements](Measurements)** | Profiles, distances, ROIs, annotations |
| **[Analysis Workshops](Analysis-Workshops)** | Elemental Analysis (EELS+EDS), diffraction, 4D-STEM, and more |
| **[Calibration & Standards](Calibration-and-Standards)** | Spatial calibration, instrument profiles, known standards, measured factors, and quantitative QC |
| **[Structure & Grains](Structure-and-Grains)** | Grain segmentation (incl. paint-to-train) + cross-section layers |
| **[4D-STEM](4D-STEM)** | Pixelated-detector datasets, probing, virtual-detector imaging |
| **[Scripting & Automation](Scripting-and-Automation)** | Python API, headless `fv --script`, batch/watch/macro |
| **[AFM Support](AFM-Support)** | Bruker Nanoscope height maps + the Z-scale color bar |
| **[Keyboard & Accessibility](Keyboard-and-Accessibility)** | Working without a mouse, screen-reader support, themes and density |
| **[Supported Formats](Supported-Formats)** | The full import table |

> Screenshots throughout this wiki are captured from real datasets — a
> STEM HAADF image, a Bruker AFM scan, and an EELS spectrum-image.
